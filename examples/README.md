# 合作数据接入

[进入数据联动](https://qiangzip811-stack.github.io/litholab-euv/#replay)。三个文件均为独立构造的教学样例，用于核对格式。可在 GitHub 对应文件页点击 Download raw file，或使用网页上的 CSV 下载按钮。导入在浏览器本地完成，页面不会把所选文件传到 GitHub，不会将记录写入分享链接。刷新后回到教学样例。含敏感内容时可先下载离线版，断网打开。

## 1　锡滴检测事件

在「数据联动 → 锡滴测量」或「原理特写 → 单滴到靶同步 → 锡滴测量」导入 [sn-events.csv](sn-events.csv)。UTF-8 逗号分隔，每行一颗已配对的完整液滴，最多 10,000 行、2 MiB。

| 列名 | 单位 | 定义 |
|---|---|---|
| t1_us | μs | 光幕 A 的探测时刻 |
| t2_us | μs | 同一颗液滴经过光幕 B 的时刻 |
| diameter_um | μm | 可选的球等效直径 |

两列共用同一时钟，各自严格递增，B 晚于 A。将实际的 A 到 B 间距 L、B 到靶点距离 d 填入页面，均用 mm。假设同一滴匀速直线飞行，速度为 1000 L / (t₂ − t₁)，单位 m/s。预计到靶时刻为 t₂ + 1000 d / v，单位 μs。示例 L = 1 mm，d = 2 mm，第一行给出 50 m/s 和 60 μs。当两次测量没有对应到同一颗锡滴，或后段速度显著变化时，这个预测不适用。

## 2　时间序列

在「数据联动 → 导入本地文件」导入 [trajectory.csv](trajectory.csv)。UTF-8 逗号分隔，至多 5 MiB、20,000 行、32 组运行。至少提供 time_s 和一列物理量。多个工况可用 runId 与 mode 分组，每组按物理时间和非负整数帧号 seq 升序排列。空值留空。CSV 只显示实际提供的标量，不反推空间场。

| 字段 | 约定 |
|---|---|
| time_s | 非负物理时间，秒 |
| power_W | 第一面投影镜 M1 前的入射功率，W。光源功率和吸收功率需先换算到这个参考面 |
| flow_kg_s、inlet_K | M1 冷却质量流量 kg/s、入口温偏 K |
| angle_urad | M2 绕 y 轴的微小转角增量，μrad |
| ir1_W 至 ir4_W | M1 四区红外功率，W |
| peak_dT_K、normal_pv_nm | 镜体峰值温升 K、法向位移峰谷值 nm |
| rms_nm、offset_nm | 波前 RMS 与像心分量偏移量，nm。多视场汇总应注明取值规则 |
| cd1_nm、cd2_nm | 两处线宽相对指定目标的偏差，nm |
| J、passed、compute_ms | 文件给出的评分、布尔判定和计算耗时 ms |

## 3　带空间场的帧

[synthetic.json](synthetic.json) 含四个教学帧、六面镜和三个视场。可导入 euv-live/1 的单帧、带 frame 的状态或带 frames 的运行包。JSON 上限 96 MiB，JSON.GZ 上限 48 MiB，解压后至多 96 MiB。每包最多 300 帧。

- meta.protocol 为 euv-live/1。温升参考温度由 meta.baseTemperature_K 说明。帧序列包含 time_s 或 time、seq、actual、mirrors、fields。每包对应同一 runId 和同一组视场。
- mirrors 中 M1 到 M6 各一次。grid 为 [行数, 列数]，dT_K 和 normal_nm 是按行展平的前表面温升和法向位移。峰温升、表面峰温升、面形峰谷值分别可用 peak_dT_K、surface_peak_dT_K、normal_pv_nm 提供。
- fields 中 field_mm 指定视场。opd_nm 包含 data 和归一化坐标 pupil_xy，坐标按 x₁、y₁、x₂、y₂ 顺序排列。wafer 包含 shape、按行展平的 data 和可选的 axis_nm。样例中 axis_nm 是两轴共用的晶圆面坐标，使用正方采样。
- 单帧可给出 rms_nm、centroid_nm、cd_nm、roots、score、passed。缺失值写 null，不能用零代替缺测。固定参考后只对兼容网格作差。三维定位用于找到对应部件，不表示计算网格已经和三维表面配准。

以上均为本地文件回放接口。页面未连接硬件控制器、云数据库或远端求解服务。
