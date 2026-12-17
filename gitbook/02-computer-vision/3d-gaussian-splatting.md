# 3D Gaussian Splatting

**3D Gaussian Splatting（3DGS）** 是一种显式辐射场表示方法，用一组可优化的三维高斯椭球表示场景，并通过可微光栅化实现实时新视角合成。

- **事实源**：Kerbl et al., *3D Gaussian Splatting for Real-Time Radiance Field Rendering*, ACM TOG 42(4), 2023, arXiv:2308.04079；官方实现 `graphdeco-inria/gaussian-splatting`
- **可信度**：高。公式和关键数值以原论文与官方实现交叉核对
- **状态**：教材正文条目
- **最近更新**：2026-12-17

## 一句话结论

3DGS 不直接学习神经辐射场网络，而是把场景表示为大量可学习的各向异性三维高斯；渲染时将这些高斯投影成二维椭圆，再按深度顺序做 alpha 合成。

它优化的是“从各视角看应该是什么颜色”，不是传统意义上的 mesh 表面。

## 1. 论文的三项核心贡献

论文 §1 将方法概括为三点：

1. **各向异性 3D Gaussians**：用非结构化的三维高斯椭球作为辐射场表示；
2. **属性优化 + 自适应密度控制**：优化位置、协方差、不透明度和 SH 颜色，并动态执行 clone / split / prune；
3. **快速可微 GPU 光栅化**：visibility-aware、支持各向异性 splatting，并支持快速反向传播。

论文目标不是生成更精确的 mesh，而是以更快的训练与渲染速度实现高质量 novel view synthesis（新视角合成）。

## 2. 一个高斯基元存储什么

论文 §4 将 3D 高斯定义在世界坐标中，中心为 $\mu$，协方差为 $\Sigma$：

$$
G(p)=\exp\left[-\frac{1}{2}(p-\mu)^T\Sigma^{-1}(p-\mu)\right]
$$

这是未归一化的高斯形状；混合时再乘上学习到的不透明度 $\alpha$。

论文不直接优化 $\Sigma$，因为梯度更新很容易破坏协方差的半正定性。协方差被参数化为尺度矩阵 $S$ 与旋转矩阵 $R$：

$$
\Sigma=RSS^TR^T
$$

实际存储的是三维尺度向量 $s$ 和四元数 $q$；$q$ 归一化后得到合法旋转矩阵 $R$。

官方实现 `scene/gaussian_model.py` 中：

- `get_scaling = exp(_scaling)`，即优化 log-scale；
- `get_rotation = normalize(_rotation)`；
- `get_opacity = sigmoid(_opacity)`，即优化不透明度 logit。

直观理解：一个高斯基元就是一个可学习、可旋转、可拉伸、可调透明度、颜色随视线变化的三维椭球。它不是 mesh 三角面，也不是物理材质面片。

## 3. 从 3D 高斯到 2D 椭圆

渲染时必须把 3D 协方差投影到图像平面。论文 §4 公式 (5) 给出：

$$
\Sigma'=JW\Sigma W^TJ^T
$$

其中：

- $W$：世界坐标到相机坐标的 viewing transformation；
- $J$：透视投影在局部的一阶近似雅可比；
- $\Sigma'$：相机 / 图像空间下的协方差；去掉第三行与第三列，得到用于屏幕 splatting 的 $2\times2$ 协方差。

在常见针孔相机模型下，$J$ 可展开为：

$$
J=
\begin{bmatrix}
\dfrac{f_x}{z_c} & 0 & -\dfrac{f_x x_c}{z_c^2}\\[4pt]
0 & \dfrac{f_y}{z_c} & -\dfrac{f_y y_c}{z_c^2}
\end{bmatrix}
$$

它表达的是：在高斯中心附近，把非线性透视投影近似为线性变换。因此，3D 椭球被近似投影为 2D 椭圆，而不是做严格精确的透视投影。

边界：高斯很小、离相机较远时，一阶近似较准；高斯很大、靠近相机或位于画面边缘时，透视畸变更明显。

## 4. 颜色、不透明度与 Alpha 合成

论文 §2.3 说明，3DGS 的点基 alpha blending 与 NeRF 体渲染共享同一图像形成模型。一个像素的最终颜色为：

$$
C=\sum_{i\in\mathcal{N}} c_i\alpha_i\prod_{j=1}^{i-1}(1-\alpha_j)
$$

其中：

- $c_i$：第 $i$ 个高斯在当前视线方向下的颜色，由 SH 系数计算；
- $\alpha_i$：该高斯对该像素的有效透明度，由 2D 高斯响应乘以 learned opacity 得到；
- $\prod_{j=1}^{i-1}(1-\alpha_j)$：前面所有高斯没有遮挡当前高斯的透射率。

论文 §3、§5 使用球谐函数 SH 表示视角相关外观：

$$
c(d)=\sum_{l=0}^{L}\sum_{m=-l}^{l} c_{lm}Y_{lm}(d)
$$

- $l=0$：DC 项，基础颜色，与视角无关；
- $l=1,2,3$：高阶项，捕捉明暗与色彩随视角的变化；
- 原版最高 3 阶，每个 RGB 通道共 $(3+1)^2=16$ 个系数。官方实现把第一项存为 `_features_dc`，其余 15 项存为 `_features_rest`。

注意：论文等价推导中有一处写作 $T_i=\prod(1-\alpha_i)$。按公式 (3) 与标准体渲染，应写为 $\prod_{j<i}(1-\alpha_j)$。本教材采用后者。

## 5. 初始化与训练闭环

论文 §3、§5.1 的训练输入是：静态场景多视图图像、SfM 标定相机，以及 SfM 输出的稀疏点云。

初始化：

- 高斯中心来自 SfM 稀疏点；
- 初始协方差近似为各向同性高斯，轴长取“到最近三个点距离的均值”；
- 颜色由点云颜色转成 SH 的 DC 项，高阶 SH 初始为 0；
- 官方实现中，尺度取最近邻距离的平方根后取 log，旋转初始化为单位四元数，不透明度激活后初始为 0.1。

优化变量：

- 位置 $p/\mu$；
- 协方差对应的尺度 $s$ 与旋转 $q$；
- 不透明度 $\alpha$；
- SH 颜色系数 $c$。

数值约束（论文 §5.1）：

- $\alpha$ 用 sigmoid 约束到 $[0,1)$；
- scale 用 exp 激活，保证为正；
- 只有位置使用类似 Plenoxels 的指数学习率衰减。

损失函数（论文 §5.1 公式 (7)）：

$$
\mathcal{L}=(1-\lambda)\mathcal{L}_1+\lambda\mathcal{L}_{\text{D-SSIM}},\quad \lambda=0.2
$$

训练细节（论文 §7.1）：

- 为稳定优化，先用 1/4 分辨率训练，在第 250、500 次迭代后各上采样一次；
- SH 先只优化 0 阶，每 1000 次迭代加入一个 band，直到 4 个 band 全部加入；
- 官方 `train.py` 对应逻辑是 `if iteration % 1000 == 0: gaussians.oneupSHdegree()`。

## 6. 自适应密度控制：clone、split、prune

论文 §5.2 的核心观察是：欠重建区域和过重建区域都可能出现较大的 view-space positional gradient，因此需要同时增密和删减。

论文规则：

- warm-up 后每 100 次迭代 densify 一次；
- 梯度阈值 $\tau_{\text{pos}}=0.0002$；
- 小高斯在欠重建区域执行 clone：复制一个同尺寸高斯，论文文字描述为沿位置梯度方向移动；
- 大高斯在过重建或高方差区域执行 split：一分为二，scale 除以 $\phi=1.6$，新位置按原高斯作为 PDF 采样；
- 几乎透明的高斯（$\alpha<\epsilon_\alpha$）执行 prune；
- 每隔 $N=3000$ 次迭代把 $\alpha$ 压到接近 0，再让优化自然恢复有用的高斯，以抑制 floaters；
- 周期性删除 world space 中过大、view space 中 footprint 过大的高斯。

官方实现补充（`scene/gaussian_model.py`、`train.py`）：

- 判断依据：`grad >= densify_grad_threshold`，且 scale 与 `percent_dense * scene_extent` 比较；
- clone：高梯度 + 小尺度；代码直接复制参数，没有显式沿梯度平移；
- split：高梯度 + 大尺度；默认一分为二，新 scale 为原 scale 的 $1/1.6$，新位置按旋转后的尺度采样；
- prune 条件：`opacity < 0.005`、`max_radii2D > max_screen_size`、`max(scaling) > 0.1 * extent`；
- 默认参数：`densify_from_iter=500`、`densify_until_iter=15000`、`densification_interval=100`、`opacity_reset_interval=3000`、`densify_grad_threshold=0.0002`。

注意：论文说 clone 后沿 positional gradient 方向移动；官方代码的 `densify_and_clone` 直接复制 `_xyz` 等参数，未显式沿梯度移动。本教材以代码事实为准，同时保留论文描述作为差异记录。

## 7. 快速可微光栅化器

论文 §6 的关键不只是高斯公式，而是如何把大量 splat 快速按可见性顺序混合并反向传播。

流程：

1. 屏幕切成 $16\times16$ tile；
2. 视锥剔除：只保留 99% 置信区间与视锥相交的高斯；用 guard band 拒绝近平面附近、极端远离视锥的高斯；
3. 每个高斯按覆盖的 tile 数实例化，key 由深度与 tile ID 组成；
4. 一次 GPU Radix Sort 全局排序，不做逐像素排序；
5. 每个 tile 一个 thread block，front-to-back 遍历并累积颜色与 $\alpha$，像素饱和后停止；
6. 反向传播时重新按 back-to-front 遍历，只存前向结束时的累积透明度，避免存储任意长的逐像素列表。

论文承认：由于排序是 tile 级的，不是严格逐像素排序，alpha blending 在某些情况下是近似的。当 splat 接近像素大小时，这种近似可忽略。

数值稳定性（论文 Appendix C）：

- 前向和反向都跳过 $\alpha<1/255$ 的混合更新；
- 单步 $\alpha$ 上限 clamp 到 0.99；
- 累积透明度达到 0.9999 前停止。

## 8. 边界与常见误解

- 3DGS 是显式辐射场表示，不是 mesh；它优化的是“从各视角看应该是什么颜色”，不保证得到准确、闭合、可打印的表面。
- SH 表达的是视角相关颜色，不是物理光照或材质分解；不能直接从 SH 得到法线、粗糙度、反照率。
- alpha blending 的可见性顺序是排序后的近似顺序，不逐像素精确排序。
- 原版高斯始终是欧氏空间中的图元，不需要 NeRF 中的空间压缩或 warping；但这不等于它能可靠恢复真实几何。
- NeRF 是隐式 MLP 加光线采样；3DGS 是显式高斯加 tile-based rasterization。两者的图像形成模型相通，但计算路径完全不同。

## 资料索引

- 论文：Kerbl, Kopanas, Leimkühler, Drettakis. *3D Gaussian Splatting for Real-Time Radiance Field Rendering*. ACM Transactions on Graphics, 42(4), 2023. arXiv:2308.04079。
- 官方项目页：<https://repo-sam.inria.fr/fungraph/3d-gaussian-splatting/>
- 官方代码：<https://github.com/graphdeco-inria/gaussian-splatting>
- 核对代码文件：`scene/gaussian_model.py`、`gaussian_renderer/__init__.py`、`arguments/__init__.py`、`train.py`。
