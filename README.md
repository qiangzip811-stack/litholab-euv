# LithoLab · EUV 光刻机三维探索

**[打开交互网页](https://qiangzip811-stack.github.io/litholab-euv/)**　·　[摄影漫游](https://qiangzip811-stack.github.io/litholab-euv/#cinema)　·　[Sn 液滴](https://qiangzip811-stack.github.io/litholab-euv/#sn)　·　[碎屑迁移](https://qiangzip811-stack.github.io/litholab-euv/#debris)　·　[数据联动](https://qiangzip811-stack.github.io/litholab-euv/#replay)

从一颗锡滴出发，逐步追踪光路，直到晶圆上的一层铜线。建议使用支持 WebGL 2 的 Edge 或 Chrome，首次加载只需下载网页，旁白按需读取。需要断网演示时，在网页右上角点问号，下载内置两种中文声音的 [离线版](./LithoLab.html)。

1. 首次参观，点「全景目录」底部的完整导览，或点「洁净室全景」后启动「自动讲解」。顶部声波图标可试听、切换音色和语速。
2. 拖动整机下方的滑块进行拆解，点选部件放大查看。摄影漫游支持手动旋转、六个运镜位置和景深切换。
3. 在「原理特写」看射流断裂、单滴到靶同步、双脉冲、气体输运和撞壁，拖动时间轴观察每个阶段。「公式与依据」给出解释、适用条件和文献。
4. 在「晶圆工艺」跟随同一组线路完成九步形貌变化。用「成像实验」将计算结果与对照曲线叠加。
5. 在「数据联动」按同一帧查看六镜热变形、光瞳与晶圆像。见 [文件格式和三份合成示例](./examples/README.md)。

三维场景根据公开原理重新构建。几何尺寸、材料外观、运镜、光线、粒子与工艺动画均为教学示意，未复原特定商用机型。微观特写中的低速和高速碎屑输运参考 [Meng 等，Physics of Fluids 36, 023322 (2024)](https://doi.org/10.1063/5.0190136)。轨迹按机制绘制，未采用论文原始仿真场。在「整机探索 → EUV 光源」中，点选 ① 电离、② 发散、③ 会聚，可逐步查看一颗锡滴形成等离子体、发出辐射以及部分辐射经集光镜反射后到达中间焦点的过程。紫色表示不可见的 EUV，分步慢放的时长不代表实际时间比例。

页面使用 Three.js 和 Lucide。合成旁白采用 [Kokoro 中文语音模型](https://huggingface.co/hexgrad/Kokoro-82M-v1.1-zh) 的两种预设音色。
