<a href="https://duanqichao888.github.io/" title="打开段启超的个人主页">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./assets/overworld-night.webp">
    <img src="./assets/overworld-day.webp" width="100%" alt="Qichao Duan · 方块山谷与观测站，点击打开个人主页">
  </picture>
</a>
<picture><img src="./assets/status.svg" width="100%" alt=""></picture>

<p align="center">
  <a href="https://duanqichao888.github.io/" title="打开个人主页"><img src="./assets/bar/compass.svg" width="11.1%" alt="打开个人主页"></a><!--
  --><a href="#user-content-work" title="单图三维建模"><img src="./assets/bar/grass.svg" width="11.1%" alt="单图三维建模"></a><!--
  --><a href="#user-content-trace" title="图像隐写检测"><img src="./assets/bar/torch.svg" width="11.1%" alt="图像隐写检测"></a><!--
  --><a href="#user-content-signs" title="交通标志检测"><img src="./assets/bar/target.svg" width="11.1%" alt="交通标志检测"></a><!--
  --><a href="https://github.com/DuanQiChao888?tab=repositories" title="浏览全部仓库"><img src="./assets/bar/pickaxe.svg" width="11.1%" alt="浏览全部仓库"></a><!--
  --><a href="#user-content-about" title="教育经历"><img src="./assets/bar/book.svg" width="11.1%" alt="教育经历"></a><!--
  --><a href="#user-content-honors" title="荣誉与奖励"><img src="./assets/bar/trophy.svg" width="11.1%" alt="荣誉与奖励"></a><!--
  --><a href="#user-content-service" title="任职与志愿服务"><img src="./assets/bar/potion.svg" width="11.1%" alt="任职与志愿服务"></a><!--
  --><a href="#user-content-mail" title="联系方式"><img src="./assets/bar/pearl.svg" width="11.1%" alt="联系方式"></a>
</p>

<p align="center"><strong>点击物品跳转</strong> · <a href="https://duanqichao888.github.io/">打开主页 ↗</a> · <a href="#user-content-mail">邮箱 ↓</a></p>

<h3><picture><img src="./assets/items/explorer.svg" width="38" align="absmiddle" alt="👋"></picture> 段启超 · Qichao Duan <picture><img src="./assets/items/gem.svg" width="21" align="absmiddle" alt="✨"></picture></h3>

我在中国科学技术大学攻读电子信息硕士，研究计算机视觉。最近在做单图三维重建，想弄清楚一张图能告诉我们多少关于物体形状的信息。

I'm a master's student at **USTC**. I study what a single image can tell us about the shape of a 3D object.

<details>
<summary><picture><img src="./assets/blocks/front.svg" width="70" align="absmiddle" alt="正面四列，高度分别为 1、2、3、1"></picture> <strong>只有 7 块？</strong> 点击看背面</summary>

<picture><img src="./assets/blocks/behind.svg" width="384" alt="左边只有 7 块，右边还藏了 3 块钻石矿"></picture>

**可能是 7 块，也可能是 10 块。** 右边多了 3 块钻石矿，正对着看，前排把矿石完全挡住了。模型能补出一个合理的背面，但光凭正面这张图，没法验证它补得对不对。

[查看单图网格重建实验 ↗](https://github.com/DuanQiChao888/single-view-3d-geometry/tree/main/model)

</details>

<a id="work"></a>

<picture><img src="./assets/mineshaft.webp" width="100%" alt="Projects · 研究项目"></picture>

<h3><picture><img src="./assets/items/grass.svg" width="32" align="absmiddle" alt="🔬"></picture> 单图三维建模 · Single-view 3D</h3>

实心圆柱和底部有盲孔的圆柱，从侧面看轮廓完全一样。我用这组对照检验轮廓能约束哪些结构，再用扫描模型分别评估可见面深度和完整形状。

**[查看代码 ↗](https://github.com/DuanQiChao888/single-view-3d-geometry)** · [复现实验 ↗](https://github.com/DuanQiChao888/single-view-3d-geometry/blob/main/REPRODUCE.md)

<details>
<summary><picture><img src="./assets/items/table.svg" width="29" align="absmiddle" alt=""></picture> <strong>打开工作台</strong> · 展开 3 组实验</summary>

| 实验 | 研究问题 |
| :--- | :--- |
| [轮廓几何 ↗](https://github.com/DuanQiChao888/single-view-3d-geometry/tree/main/geometry) | 增加观察角度，能消除哪些形状歧义？ |
| [单目深度 ↗](https://github.com/DuanQiChao888/single-view-3d-geometry/tree/main/depth) | 改变物体表面的明暗，深度预测会怎样变化？ |
| [网格重建 ↗](https://github.com/DuanQiChao888/single-view-3d-geometry/tree/main/model) | 可见面和遮挡面的误差相差多少？ |

</details>

<a id="trace"></a>

<h3><picture><img src="./assets/items/torch.svg" width="32" align="absmiddle" alt=""></picture> 图像隐写检测 · CoTraceNet-Hier</h3>

从图像残差中提取共现特征，检验检测器在更换隐写算法后能否识别隐藏信息。仓库包含消融实验和 ShuffleBANet 的独立复现。

**[查看代码 ↗](https://github.com/DuanQiChao888/CoTraceNet)** · [查看训练与消融实验 ↗](https://github.com/DuanQiChao888/CoTraceNet/tree/main/experiments/feature_depth)

<a id="signs"></a>

<h3><picture><img src="./assets/items/target.svg" width="32" align="absmiddle" alt=""></picture> 交通标志检测 · YOLOv8</h3>

针对复杂背景中的小型交通标志，在 YOLOv8 中引入 MBCA 和 C2f AKConv 模块。<br>**Qichao Duan**, Pengju Han · CISAT 2025 · pp. 794–798

**[阅读论文 ↗](https://doi.org/10.1109/CISAT66811.2025.11181953)**

<details>
<summary><picture><img src="./assets/chest.svg" width="30" align="absmiddle" alt=""></picture> <strong>点击开箱</strong> · 查看 2 个早期项目</summary>

- **CIFAR-10 图像分类** · 用 Transformer 融合两路 ResNet34 提取的图像特征。[查看代码 ↗](https://github.com/DuanQiChao888/kaggle-CIFAR-10-Object-Recognition-in-Images)
- **本科毕业设计 · 聚类分析** · 跟踪学生在三个学年中的分组变化，用重采样检验聚类稳定性。[查看代码 ↗](https://github.com/DuanQiChao888/Application-of-Cluster-Analysis-to-the-Evaluation-of-College-Students-Comprehensive-Quality)

</details>

<a id="about"></a>

<picture><img src="./assets/library.webp" width="100%" alt="About Me · 教育经历与社会服务"></picture>

<h3><picture><img src="./assets/items/book.svg" width="32" align="absmiddle" alt="🎓"></picture> 教育经历 · Education</h3>

**University of Science and Technology of China (USTC)** · 保研（预推免）<br>M.S. student in Electronic Information · 2026 to present

**Huazhong Agricultural University (HZAU)**<br>B.S. in Information and Computational Science · 2022 to 2026

<a id="honors"></a>

<h3><picture><img src="./assets/items/trophy.svg" width="32" align="absmiddle" alt="🏅"></picture> 成就解锁 · Honors</h3>

<picture><img src="./assets/items/gem.svg" width="21" align="absmiddle" alt="🌟"></picture> **优秀毕业生** · 华中农业大学<br><picture><img src="./assets/items/scroll.svg" width="21" align="absmiddle" alt="🌟"></picture> **本科毕业论文创新奖、优秀毕业论文** · 华中农业大学

<a id="service"></a>

<h3><picture><img src="./assets/items/banner.svg" width="32" align="absmiddle" alt="💼"></picture> 现任职务 · Current Roles</h3>

**智能所班长** · Graduate class representative<br>**周口市青年推介官** · Youth ambassador for Zhoukou

<h3><picture><img src="./assets/items/sapling.svg" width="32" align="absmiddle" alt="🌱"></picture> 志愿服务 · Volunteering</h3>

<picture><img src="./assets/items/scroll.svg" width="23" align="absmiddle" alt="☁️"></picture> “一起云支教”长期志愿者 · Online teaching<br><picture><img src="./assets/items/water.svg" width="23" align="absmiddle" alt="🌊"></picture> 河南抗洪救灾志愿者 · Flood relief in Henan<br><picture><img src="./assets/items/potion.svg" width="23" align="absmiddle" alt="🚑"></picture> 河南蓝天救援队志愿者 · Henan Blue Sky Rescue Team

<a id="mail"></a>

<picture><img src="./assets/portal.webp" width="100%" alt="Contact · 联系方式"></picture>

<h3><picture><img src="./assets/items/pearl.svg" width="32" align="absmiddle" alt="📫"></picture> 联系方式 · Contact</h3>

<picture><img src="./assets/items/letter.svg" width="22" align="absmiddle" alt=""></picture> **校内邮箱**　qcDuan [at] mail.ustc.edu.cn<br><picture><img src="./assets/items/letter.svg" width="22" align="absmiddle" alt=""></picture> **个人邮箱**　duanqichao888 [at] gmail.com

<picture><img src="./assets/items/compass.svg" width="23" align="absmiddle" alt="🌐"></picture> **[个人主页 ↗](https://duanqichao888.github.io/)** · <picture><img src="./assets/items/pickaxe.svg" width="23" align="absmiddle" alt=""></picture> [仓库 ↗](https://github.com/DuanQiChao888?tab=repositories) · [顶部 ↑](#top)
