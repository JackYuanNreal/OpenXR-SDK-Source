# hello_xr 每帧 Head Pose 获取与左右眼相机更新流程

## 1. 前置准备

### 1.1 创建参考空间 `m_appSpace`

在 `InitializeSession()` 中（`openxr_program.cpp:635-638`）：

```cpp
XrReferenceSpaceCreateInfo referenceSpaceCreateInfo = GetXrReferenceSpaceCreateInfo(appSpace);
CHECK_XRCMD(xrCreateReferenceSpace(m_session, &referenceSpaceCreateInfo, &m_appSpace));
```

- 默认 `appSpace = "Local"` → `XR_REFERENCE_SPACE_TYPE_LOCAL`（6DOF）
- 可用 `-s View` 切换为 `XR_REFERENCE_SPACE_TYPE_VIEW`（3DOF）

### 1.2 缓存 View 配置

在 `CreateSwapchains()` 中（`openxr_program.cpp:662-670`）：

```cpp
// 查询运行时支持的 view 个数和推荐分辨率
xrEnumerateViewConfigurationViews(..., m_configViews.data());

// 预分配 m_views 数组（立体模式下 size=2：左眼+右眼）
m_views.resize(viewCount, {XR_TYPE_VIEW});
```

---

## 2. 每帧渲染主流程

入口函数 `RenderFrame()` (`openxr_program.cpp:1076`)：

```
RenderFrame()
  ├─ xrWaitFrame()          → 获取 frameState（含 predictedDisplayTime）
  ├─ xrBeginFrame()          → 通知 runtime 帧开始
  ├─ RenderLayer(predictedDisplayTime)  → ★ 核心：获取 pose + 渲染
  └─ xrEndFrame()            → 提交所有 layer 给 compositor
```

### 2.1 xrWaitFrame — 等待帧时机

```cpp
XrFrameWaitInfo frameWaitInfo{XR_TYPE_FRAME_WAIT_INFO};
XrFrameState frameState{XR_TYPE_FRAME_STATE};
CHECK_XRCMD(xrWaitFrame(m_session, &frameWaitInfo, &frameState));
```

- `frameState.shouldRender` — 是否应该渲染本帧
- `frameState.predictedDisplayTime` — runtime 预测的本帧画面被显示的时间戳

### 2.2 xrBeginFrame — 开始帧

```cpp
XrFrameBeginInfo frameBeginInfo{XR_TYPE_FRAME_BEGIN_INFO};
CHECK_XRCMD(xrBeginFrame(m_session, &frameBeginInfo));
```

通知 runtime 应用开始为当前帧生成内容。

---

## 3. RenderLayer — 核心：获取 Pose 并渲染

函数签名：`openxr_program.cpp:1122`

```cpp
bool RenderLayer(
    XrTime predictedDisplayTime,
    std::vector<XrCompositionLayerProjectionView>& projectionLayerViews,
    std::vector<XrCompositionLayerDepthInfoKHR>& depthInfos,
    XrCompositionLayerProjection& layer);
```

### 3.1 xrLocateViews — 获取双眼的 Pose 和 FOV

```cpp
XrViewLocateInfo viewLocateInfo{XR_TYPE_VIEW_LOCATE_INFO};
viewLocateInfo.viewConfigurationType = m_viewConfigType;  // PRIMARY_STEREO
viewLocateInfo.displayTime = predictedDisplayTime;         // 预测的显示时间
viewLocateInfo.space = m_appSpace;                         // 参考空间（Local/Stage/View）

res = xrLocateViews(m_session, &viewLocateInfo, &viewState,
                    viewCapacityInput, &viewCountOutput, m_views.data());
```

**xrLocateViews 内部做的事：**

Runtime 查询追踪系统，根据 HMD 在 `m_appSpace` 中的实时位姿，计算每个 view（左眼/右眼）的：

| 输出字段 | 类型 | 含义 |
|---------|------|------|
| `m_views[i].pose` | `XrPosef` | 该眼相机在 appSpace 中的位置 + 朝向 |
| `m_views[i].fov` | `XrFovf` | 该眼的视场角（4个角度：left/right/up/down） |

- `m_views[0]` = 左眼
- `m_views[1]` = 右眼

**立体视觉的来源：**
- 左右眼 `pose` 不同 → 双眼在空间中横向偏移（IPD 瞳距），产生视差
- 左右眼 `fov` 不同 → 每只眼的视锥体略有不对称偏移

### 3.2 追踪有效性检查

```cpp
if ((viewState.viewStateFlags & XR_VIEW_STATE_POSITION_VALID_BIT) == 0 ||
    (viewState.viewStateFlags & XR_VIEW_STATE_ORIENTATION_VALID_BIT) == 0) {
    return false;  // 追踪丢失，本帧不渲染
}
```

runtime 可能因遮挡、初始化中等原因暂时无法提供有效的追踪数据。

### 3.3 构建 Composition Layer 提交数据

```cpp
for (uint32_t i = 0; i < viewCountOutput; i++) {
    projectionLayerViews[i] = {XR_TYPE_COMPOSITION_LAYER_PROJECTION_VIEW};
    projectionLayerViews[i].pose = m_views[i].pose;   // ← compositor 用
    projectionLayerViews[i].fov  = m_views[i].fov;    // ← compositor 用
    projectionLayerViews[i].subImage.swapchain = viewSwapchain.handle;
    projectionLayerViews[i].subImage.imageRect = viewSwapchainData.colorImageRect;
    // 可选的 depth layer 信息 ...
}
```

### 3.4 调用 Graphics Plugin 渲染每个 View

```cpp
m_graphicsPlugin->RenderView(projectionLayerViews[i], swapchainImage,
                             m_colorSwapchainFormat, cubes);
```

### 3.5 设置 Composition Layer 并返回

```cpp
layer.space = m_appSpace;
layer.viewCount = (uint32_t)projectionLayerViews.size();
layer.views = projectionLayerViews.data();
return true;
```

---

## 4. Graphics Plugin 中构建 View/Projection 矩阵

以 D3D11 为例（`graphicsplugin_d3d11.cpp:280`）：

### 4.1 View 矩阵 = Inverse(eyePose)

```cpp
const XMMATRIX spaceToView = XMMatrixInverse(nullptr, LoadXrPose(layerView.pose));
```

- `layerView.pose` 表示 "该眼相机在 appSpace 中的位姿"（appSpace → eye 的变换）
- 渲染需要 "eye → world" 的 view 矩阵，所以取逆

**`LoadXrPose` 实现**（`d3d_common.cpp:19`）：

```cpp
XMMATRIX XM_CALLCONV LoadXrPose(const XrPosef& pose) {
    return XMMatrixAffineTransformation(
        DirectX::g_XMOne, DirectX::g_XMZero,    // scale=1, rotation_origin=(0,0,0)
        XMLoadFloat4(&pose.orientation),         // 四元数 → 旋转矩阵
        XMLoadFloat3(&pose.position));           // 平移向量
}
```

### 4.2 Projection 矩阵 = f(eyeFov, near, far)

```cpp
XrMatrix4x4f projectionMatrix;
XrMatrix4x4f_CreateProjectionFov(&projectionMatrix, GRAPHICS_D3D,
                                  layerView.fov, 0.05f, 100.0f);
```

根据该眼的四个 FOV 角度（`angleLeft`, `angleRight`, `angleUp`, `angleDown`）构建非对称透视投影矩阵。左右眼的 FOV 不同，产生正确的立体视差。

### 4.3 ViewProjection = View × Projection → GPU

```cpp
ViewProjectionConstantBuffer viewProjection;
XMStoreFloat4x4(&viewProjection.ViewProjection,
    XMMatrixTranspose(spaceToView * LoadXrMatrix(projectionMatrix)));
m_deviceContext->UpdateSubresource(m_viewProjectionCBuffer.Get(), ...);
```

D3D11 使用 row-major 存储，所以需要 transpose。

### 4.4 渲染场景物体（Cube）

```cpp
for (const Cube& cube : cubes) {
    ModelConstantBuffer model;
    XMStoreFloat4x4(&model.Model,
        XMMatrixTranspose(
            XMMatrixScaling(cube.Scale.x, cube.Scale.y, cube.Scale.z)  // S
          * LoadXrPose(cube.Pose)                                       // R·T
        ));
    m_deviceContext->DrawIndexed(...);
}
```

GPU 中的完整变换链：

```
ClipPos = Proj × View × World × LocalPos
        = Proj(fov) × Inverse(eyePose) × (Scaling(scale) × R(pose.orientation) × T(pose.position)) × vertex
```

---

## 5. xrEndFrame — 提交帧给 Compositor

```cpp
XrFrameEndInfo frameEndInfo{XR_TYPE_FRAME_END_INFO};
frameEndInfo.displayTime = frameState.predictedDisplayTime;
frameEndInfo.environmentBlendMode = m_blendMode;
frameEndInfo.layerCount = (uint32_t)layers.size();
frameEndInfo.layers = layers.data();
CHECK_XRCMD(xrEndFrame(m_session, &frameEndInfo));
```

Compositor 拿到 `projectionLayerViews[i].pose` 和 `projectionLayerViews[i].fov`，对渲染好的 swapchain 图像做最终的时间扭曲（TimeWarp/ATW）和畸变校正，然后输出到 HMD 显示屏。

---

## 6. 完整流程图

```
每帧 RenderFrame()
│
├─ xrWaitFrame(session, &frameState)
│    └─ 返回 predictedDisplayTime, shouldRender
│
├─ xrBeginFrame(session)
│
├─ RenderLayer(predictedDisplayTime)
│    │
│    ├─ xrLocateViews(session, m_appSpace, predictedDisplayTime)
│    │    │
│    │    └─ Runtime 追踪系统
│    │         ├─ HMD 6DOF 位姿查询（SLAM/inside-out tracking）
│    │         ├─ 根据 HMD 位姿 + IPD 计算每眼相机位姿
│    │         ├─ m_views[0].pose/fov  ← 左眼在 appSpace 中的位姿 + FOV
│    │         └─ m_views[1].pose/fov  ← 右眼在 appSpace 中的位姿 + FOV
│    │
│    ├─ 检查 POSITION_VALID & ORIENTATION_VALID
│    │    └─ 无效 → return false（跳过本帧渲染）
│    │
│    ├─ 构建 projectionLayerViews[]
│    │    └─ .pose = m_views[i].pose, .fov = m_views[i].fov
│    │
│    ├─ 对每个 view (i = 0, 1):
│    │    ├─ xrAcquireSwapchainImage → xrWaitSwapchainImage
│    │    └─ GraphicsPlugin::RenderView(layerView, ...)
│    │         ├─ viewMatrix = Inverse(LoadXrPose(layerView.pose))
│    │         ├─ projMatrix = CreateProjectionFov(layerView.fov)
│    │         ├─ ViewProj = viewMatrix × projMatrix → GPU CB
│    │         └─ 对每个 Cube:
│    │              ├─ WorldMatrix = Scaling(scale) × LoadXrPose(cube.Pose)
│    │              └─ DrawIndexed(cube)
│    │
│    └─ layer.space = m_appSpace, layer.views = projectionLayerViews
│
└─ xrEndFrame(session, layers)
     └─ Compositor: TimeWarp + 畸变校正 → HMD 显示
```

---

## 7. 关键数据结构

### XrPosef — 位姿

```cpp
typedef struct XrPosef {
    XrQuaternionf orientation;  // 朝向（四元数: x, y, z, w）
    XrVector3f    position;     // 位置（米: x, y, z）
} XrPosef;
```

### XrFovf — 视场角

```cpp
typedef struct XrFovf {
    float angleLeft;   // 左边界角度（弧度，通常为负）
    float angleRight;  // 右边界角度（弧度，通常为正）
    float angleUp;     // 上边界角度（弧度，通常为正）
    float angleDown;   // 下边界角度（弧度，通常为负）
} XrFovf;
```

四个角度构成一个非对称的视锥体——这对 VR 很重要，因为每只眼看到的画面相对于正前方是不对称的（向内偏移以匹配人眼的自然视角）。

### XrView — 单个 View 的完整信息

```cpp
typedef struct XrView {
    XrStructureType type;
    void*           next;
    XrPosef         pose;  // 该 view 在参考空间中的位姿
    XrFovf          fov;   // 该 view 的视场角
} XrView;
```

---

## 8. 相关文件索引

| 文件 | 关键函数/位置 |
|------|-------------|
| `src/tests/hello_xr/openxr_program.cpp` | `RenderFrame()` (L1076), `RenderLayer()` (L1122) |
| `src/tests/hello_xr/graphicsplugin_d3d11.cpp` | `RenderView()` (L280) |
| `src/tests/hello_xr/graphicsplugin_d3d12.cpp` | `RenderView()` |
| `src/tests/hello_xr/graphicsplugin_vulkan.cpp` | `RenderView()` |
| `src/tests/hello_xr/graphicsplugin_opengl.cpp` | `RenderView()` |
| `src/common/xr_linear.h` | `XrMatrix4x4f_CreateProjectionFov()` (L623), `LoadXrPose()` |
| `src/tests/hello_xr/d3d_common.cpp` | `LoadXrPose()` D3D 实现 (L19) |
| `src/tests/hello_xr/options.h` | `Options::AppSpace` 默认值 (L51) |
| `src/tests/hello_xr/main.cpp` | 命令行参数解析, `--space` (L100) |
