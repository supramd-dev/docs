---
slug: release-note-2026.02
title: SupraMD Release Notes v2026.02
# authors: [genshen]
tags: [supramd, GPU]
---

# SupraMD Release Notes

- **版本号**：v2026.02
- **上一版本**：v2026.01（2026-08-27）
- **统计**：96 个提交、33 次分支合并（32 个 Pull Request）、221 个文件变更（+28,875 / −1,183）

本版是 v2026.01 之后的一次大版本迭代，主线是**系综与势函数的可用性**：NPT 补齐了三种压强控制模式并在 MTP 势下接入了 virial，NVT 换成了严格时间可逆的 Nosé–Hoover 链；同时引入了
**RDF 计算、第三方自定义势、LJ 势、二元 CD-EAM 势、deepmd-kit 机器学习势、热力学原子数/密度输出**，并新增了一套
**性能基准测试框架**。运行方式上，本版可以用 `--list-pot` 直接查询当前二进制能跑哪些势与数据结构，
读模式从旧的二进制相空间文件换成了**文本 dump 文件**（可读入其他代码写出的轨迹），初速度新增了
**高斯分布**选项，`cmake --install` 会一并装好示例配置。配置层面有一次**不兼容变更**
（`set_v` / `del_atoms` / `velocity` 迁入 `stages[].actions.*`）和一次读模式格式变更，
升级前请阅读[迁移指南](#不兼容变更与迁移指南)。

---

## 目录

- [SupraMD Release Notes](#supramd-release-notes)
  - [目录](#目录)
  - [重点特性](#重点特性)
  - [新特性](#新特性)
    - [NPT：DIAG / ANISO / P\_xyz 压强控制与 MTK 修正项](#nptdiag--aniso--p_xyz-压强控制与-mtk-修正项)
    - [NVT：新的 Nosé–Hoover 链](#nvt新的-noséhoover-链)
    - [`stages[].actions.*`：deform / del\_atoms / velocity / set\_v](#stagesactionsdeform--del_atoms--velocity--set_v)
    - [RDF：径向分布函数](#rdf径向分布函数)
    - [第三方自定义势（Custom Potential API）](#第三方自定义势custom-potential-api)
    - [Lennard-Jones 势](#lennard-jones-势)
    - [二元浓度依赖 EAM 势（`eam/cd`）](#二元浓度依赖-eam-势eamcd)
    - [deepmd-kit 机器学习势](#deepmd-kit-机器学习势)
    - [读模式：从 dump 文件初始化体系](#读模式从-dump-文件初始化体系)
    - [初速度分布：`creation.create_dist`](#初速度分布creationcreate_dist)
    - [查询可用的势与后端](#查询可用的势与后端)
    - [示例配置随安装一起发布](#示例配置随安装一起发布)
    - [日志噪声清理](#日志噪声清理)
    - [热力学输出：原子数与质量密度](#热力学输出原子数与质量密度)
    - [公共 API（supra API）重构](#公共-apisupra-api重构)
    - [命令行新增开关](#命令行新增开关)
    - [天河 Matrix-3000（hThreads / DSP）移植](#天河-matrix-3000hthreads--dsp移植)
    - [性能基准测试框架 `md::bench`](#性能基准测试框架-mdbench)
  - [缺陷修复](#缺陷修复)
  - [不兼容变更与迁移指南](#不兼容变更与迁移指南)
    - [1. `set_v` / `del_atoms` / `velocity` 迁入 `stages[].actions.*`](#1-set_v--del_atoms--velocity-迁入-stagesactions)
    - [2. NPT 压强控制模式必须显式指定](#2-npt-压强控制模式必须显式指定)
    - [3. `set_v` 语义由“叠加”改为“设置”](#3-set_v-语义由叠加改为设置)
    - [4. 读模式的输入文件格式由二进制换为 dump 文本](#4-读模式的输入文件格式由二进制换为-dump-文本)
    - [5. 热力学 CSV 的数值精度提高](#5-热力学-csv-的数值精度提高)
    - [6. 新增构建选项 `MD_OPT_COMM_INC_ATOM_ID_FLAG`](#6-新增构建选项-md_opt_comm_inc_atom_id_flag)
    - [7. 依赖版本](#7-依赖版本)
  - [构建、依赖与测试](#构建依赖与测试)
    - [新增/变更的 CMake 选项](#新增变更的-cmake-选项)
    - [测试](#测试)
  - [已知限制](#已知限制)
  - [完整 PR 列表](#完整-pr-列表)

---

## 重点特性

| 类别 | 特性 | 相关 PR |
| --- | --- | --- |
| 系综 | NPT 支持 `P_iso` / `P_aniso` / `P_xyz` 三种压强控制模式，补齐 MTK 修正项 | #51 #52 |
| 系综 | 新的 Nosé–Hoover 链 NVT（回文结构、时间可逆） | #53 |
| 势函数 | 第三方自定义势（注册表 + API + CMake 接入 + Morse 示例） | #66 |
| 势函数 | LJ 势（verlet-list） | #58 |
| 势函数 | MTP 势的 virial 接入压力张量（NPT + MTP 从“只有动能项”变为正确压强） | #70 |
| 势函数 | 二元浓度依赖 EAM 势 `eam/cd`（setfl + h(x) 尾部） | #74 |
| 势函数 | deepmd-kit 机器学习势（冻结模型，支持消息传递模型；编译开关默认关闭） | #82 |
| 输入 | 读模式改为读取文本 dump 文件（MPI-IO 并行读入，可续算其他代码的轨迹） | #75 |
| 初始化 | 初速度分布可选 `uniform` / `gauss`（`creation.create_dist`） | #77 |
| 命令行 | `--list-pot` / `--list-pot-all` 列出势、后端与数据结构 | #72 |
| 分析 | RDF 计算，支持 hash 与 verlet-list 两种数据结构 | #65 |
| 输出 | 热力学新增 `natoms`（原子数）与 `density`（质量密度，g/cm³） | #67 |
| 发布 | `cmake --install` 一并安装示例配置，新增 MTP 示例配置 | #78 |
| 配置 | `stages[].actions.*` 统一描述形变与原子级操作（**不兼容变更**） | #54 #55 |
| API | supra 公共 API 重写：`System` / `Env` / `Runner` / `output` | #56 #57 |
| 平台 | 天河 Matrix-3000 hThreads / DSP 移植 | #48 |
| 工程 | `md::bench` 性能基准框架与 `md-bench` 二进制 | #71 |
| 工程 | CI 的回归测试改用 md-builder v3，并新增性能测试阶段 | #81 |

---

## 新特性

### NPT：DIAG / ANISO / P_xyz 压强控制与 MTK 修正项

`ensemble.npt_mttk` 现在完整支持三种压强控制模式：各向同性、各向异性与逐轴指定。三者互斥，必须且只能设置一个：

```yaml
ensemble:
  type: "npt_mttk"
  npt_mttk:
    T:
      T_begin: 600.0
      T_end: 600.0
      T_damp: 0.1          # ps
    P_iso:                 # 各向同性：三个方向共用一个压强
      P_begin: 0.0
      P_end: 0.0
      P_damp: 1.0          # ps
    # P_aniso:             # 各向异性：x/y/z 三个方向独立控压
    #   Px_begin: 0.0
    #   ...
    # P_xyz:               # 逐轴指定：只对列出的轴控压，未列出的轴盒长保持不变
    #   y: {P_begin: 0.0, P_end: 0.0, P_damp: 1.0}
    #   z: {P_begin: 0.0, P_end: 0.0, P_damp: 1.0}
```

算法侧的主要改动：

- 引入 `NptPressCtrMode` 枚举描述压强控制模式（由模板参数改为构造函数参数，`dynamic_cast`
  更自然）；
- 新增 MTK 修正项 `mtk_term2`（速度阻尼项），修正 `mtk_term1` 中各轴共用的形式；
- 各向异性/对角模式引入**参考盒**的偏应力（deviatoric）修正；
- 虚拟质量拆分为等压模式的 `W_iso` 与各轴独立的 `W`；
- 修正 MTK 项中的 `N_f_alpha`：`(3N-3)/3 = N-1` 改用 `N_atoms`；
- 压力张量的 virial 部分允许为零（此前直接断言失败），并对 `comm::Domain` 指针增加了断言。

示例配置见 `example/config.md-npt.yaml`。

### NVT：新的 Nosé–Hoover 链

NVT 的热浴改为回文（palindromic）结构、严格时间可逆的 Nosé–Hoover 链实现。每个迭代内按
“链向下传播 → ζ₁ 更新 → 速度缩放 → 用缩放后的动能刷新链驱动力 → 再次 ζ₁ 更新 → 链向上传播”
的对称顺序推进，避免旧实现中因破坏回文对称而产生的系统性漂移。

与之配套修复了一个**影响所有 MD 运行**的随机数缺陷：
此前各 MPI 进程生成**相同的**原子类型与速度随机序列，导致长寿命的相干模式，在 NVT 中表现为异常
大的温度涨落。现在每个进程使用不同的随机序列。

### `stages[].actions.*`：deform / del_atoms / velocity / set_v

形变与原子级操作统一收拢到 `stages[].actions` 下（与该版本已有的 `actions.deform` 保持一致的
配置/实现解耦结构：`option` 只存配置数据，`params` 存面向引擎的数据，`to_params()` 负责转换）。

**单轴形变（`actions.deform`）** —— 支持拉伸与压缩，可直接配合 NPT 做应力–应变计算：

```yaml
actions:
  deform:
    axis: x              # 拉伸方向：x / y / z
    remap_pos: true      # 形变后是否同步重映射原子坐标（仿射）
    e_rate: 1.0e-3       # 工程应变率，单位 1/ps；负值表示压缩
    every_steps: 1       # 每 N 步施加一次
```

配合 NPT 使用时，把被拉伸的轴**从压强控制里排除**——即用 `P_xyz` 只列出横向轴（如下例只列 y、z），
这样 barostat 不会去缩放形变轴，压强控制的轴与形变的轴互不干扰：

```yaml
ensemble:
  type: "npt_mttk"
  npt_mttk:
    P_xyz:
      y: {P_begin: 0.0, P_end: 0.0, P_damp: 1.0}
      z: {P_begin: 0.0, P_end: 0.0, P_damp: 1.0}
```

完整示例见 `example/deform/config.md-npt-tension.yaml`（bcc Fe，单轴拉伸）。

**原子级操作**：

```yaml
actions:
  del_atoms:             # 在给定笛卡尔坐标区域内删除原子（一次性）
    step: 4
    region: [25.0, 25.0, 25.0, 80.4, 80.4, 80.4]
  velocity:              # 把晶格坐标区域内所有原子的速度“设为”给定值
    step: 2
    region: [2, 2, 2, 10, 10, 10]
    v: [0.0, 0.0, 1.0]   # A/ps
  set_v:                 # 在指定晶格位置设置 PKA 速度（一次性）
    step: 3
    lat: [40, 40, 40, 0] # 晶格位置 + 子晶格索引
    energy: 10000.0      # eV
    direction: [1.0, 2.0, 2.0]
```

引擎侧新增/复用了统一的后端接口：hash 结构新增 `AtomSet::remove_atoms_in_region`，
verlet-list 新增 `remove_atoms_in_region` 与 `find_local_atom_by_position`，两个后端均由同一套
frontend action 驱动。`del_atoms` 之后的重建邻接表与 ghost 重通信由同一时间步后半段的既有流程
自然完成。同时修正了 `set_v` 的语义：现在是**设置**速度而非叠加（修复了旧的 `MD_ADD_ATOM_V`
遗留 TODO）。

### RDF：径向分布函数

`compute` 是 `actions` 在 stage 中的对位字段：`actions` 在单步触发，`compute` 在整个 stage 中持续运行。
本版新增其第一个成员 `compute.rdf`：

```yaml
stages:
  - name: init
    steps: 10000
    compute:
      rdf:
        output: "my_rdf.csv"   # 默认 rdf.csv，仅主进程写
        nbins: 200             # 默认 100
        cutoff: 5.0            # 默认 0，表示使用 simulation.cutoff_radius
        every_steps: 3         # 每 3 步采样一次
        repeat: 4              # 每 4 次采样归约平均后写出一个数据块
        pairs:                 # 可选；缺省表示计算所有类型对（i <= j）
          - types: [0, 0]
          - types: [0, "*"]
            cutoff: 4.5
```

- 类型可用整数类型 id 或 `*`（全部类型）表示；
- hash（晶格 + 间隙原子）与 verlet-list 两种数据结构均有各自的对枚举实现；
- 采样在 MPI 上归约（各进程的局部直方图与局部原子数），按 `repeat` 组成数据块写出。

### 第三方自定义势（Custom Potential API）

用户可以用一个普通结构体 + 一行注册宏接入自己的势，无需改动引擎代码：

```cpp
struct MyPotential {
  void init(const potential::custom::Parameters &params);
  template <bool WITH_ENERGY, bool WITH_FORCE, bool WITH_STRESS>
  void compute(const potential::custom::AtomView &atoms,
               const potential::custom::NeighborView &neighbors,
               double &energy, configuration::PressTensorDefaultType &virial);
};
REGISTER_CUSTOM_POTENTIAL("my/potential", MyPotential)
```

配置侧按注册名选择，而不是按文件格式：

```yaml
potential:
  format: "custom"
  type: "custom"
  name: "example/morse"    # 必填：注册时使用的名字
  file_path: "morse.pot"   # 可选，原样传给势的 init
  params:                  # 可选，自由格式，以 yaml 文本传给势的 init
    well_depth: 0.42
    alpha: 1.8
```

设计要点：

- API 只交出裸数据：`AtomView` 给出原子数与 position/type/force 数组指针，`NeighborView` 给出 CSR
  偏移与邻居索引，由势自行遍历；累加器是内建类型（`double` 能量 + `PressTensorDefaultType` virial）。
- 引擎负责建邻接表、置零力与累加器、把计算模式展开成三个模板参数（未使用的分支不执行）、
  以及在全邻接表下对重复计数的配对做折半与 MPI 归约。
- 新增 `src/atom/atom_vec.h` 与 `src/types/press_tensor.h`，第三方代码只需包含 API 头本身即可。
- 构建：`cmake/custom_potential.cmake` 收集 `src/potential/custom/sample/*`、`src/potential/custom/user/*`
  与 `${MD_CUSTOM_POTENTIAL_DIRECTORY}/*`，**直接编进可执行文件**（不能放进静态库，否则注册表项会被
  链接器丢弃）。若自定义势需要第三方库，可通过 `MD_CUSTOM_POTENTIAL_CMAKE_FILE` 引入自己的 cmake 片段，
  设置 `MD_CUSTOM_POTENTIAL_EXTRA_INCLUDE_DIRS` / `MD_CUSTOM_POTENTIAL_EXTRA_LIBS`。
- 随代码附带 `example/morse` 示例势与示例配置 `example/custom-potential/config.morse.yaml`。

> 自定义势目前只支持 verlet-list 后端（API 交出的是单一扁平邻居表），运行时需加 `--algo verlet-list`。

### Lennard-Jones 势

新增 `lj/cut` 势，带力、能量与压力张量计算，参数文件由主进程读入后广播到所有进程：

```yaml
potential:
  format: "lj"
  type: "lj/cut"
  file_path: "lj.pot"
```

参数文件格式（元素类型数、全局截断、能量平移开关、各元素的 ε/σ 等）见 `example/lj-cut/lj.pot`，
配套示例为 `example/lj-cut/config.lj.yaml`（FCC 氩）。

> 目前仅支持 verlet-list，hash 数据结构尚未接入。

### 二元浓度依赖 EAM 势（`eam/cd`）

新增二元浓度依赖 EAM（CD-EAM，one-site 形式，Stukowski 等，*Model. Simul. Mater. Sci. Eng.* 17,
075005 (2009)）。势文件是二元体系的 `setfl` 文件，其尾部携带的 h(x) 多项式按局部浓度缩放异类原子
对相互作用——这正是它与普通 `eam/alloy` 的区别：

```yaml
potential:
  format: "setfl"
  type: "eam/cd"
  file_path: "FeCr.cdeam"
creation:
  create_phase: true
  alloy:
    types:            # 必须正好两个，顺序与文件中的两个元素一致；weight 为整数
      - {name: Fe, mass: 55.845, weight: 9}
      - {name: Cr, mass: 51.9961, weight: 1}
```

- `format` 必须是 `setfl`，且 `creation.alloy.types` 必须**正好两个**（不符时解析器直接报错）：
  类型 0 对应文件中的第一个元素、类型 1 对应第二个，元素名与质量都取自配置（文件中写的是哪两个
  元素并不参与匹配，只要求是两个不同的元素）；
- 文件在启动时由主进程校验（网格尺寸、步长、截断半径必须与 `simulation.cutoff_radius` 完全一致、
  表项有限），h(x) 系数再广播到所有进程；
- 热力学与 dump 输出里的 `press` 用**整步速度**重算动能项（用于系综积分的压强保持原值），
  使输出的压强与同一帧写出的速度自洽；
- 目前只有宿主（CPU）实现，且只支持 verlet-list 容器（hash 容器的入口会直接报错）。

### deepmd-kit 机器学习势

新增 `deepmd` 势，使用一份由 [deepmd-kit](https://github.com/deepmodeling/deepmd-kit) 导出的冻结模型计算能量与力，
支持 DPA-1、DPA-2、DPA-3、DPA-4 等模型。该势通过 deepmd-kit 的 C 接口调用模型，程序本身不需要
链接 TensorFlow 或 PyTorch：

```yaml
potential:
  type: "deepmd"                   # 选择 deepmd-kit 势
  file_path: "example/dp/zr.pth"   # 必填：冻结后的模型文件
  params:                          # 可选
    gpu_rank: 0                    # 模型运行所在的 GPU 编号；没有 GPU 时填 0
    type_map: ["Zr"]               # 体系各原子类型对应的元素，顺序与 creation.alloy.types 一致
```

- `file_path` 指向的模型必须是**冻结后**的文件，可用的格式为 `.pb`、`.pth` 与 `.pt2`；
  训练得到的检查点文件（`.pt`）只是模型的权重，不含计算图，不能直接使用，需要先用 `dp freeze` 导出；
- deepmd-kit 自行识别模型的格式，`potential.format` 只用于日志记录；
- `params.gpu_rank` 指定模型运行的 GPU，默认为 0（没有 GPU 时模型在 CPU 上运行）；
- `params.type_map` 给出体系各原子类型对应的元素，顺序与 `creation.alloy.types` 的声明顺序一致。
  deepmd-kit 按模型训练时的元素顺序为原子类型编号，与配置文件中的声明顺序不一定相同，`type_map`
  负责建立二者的对应关系。省略时按“体系第 `i` 种原子类型对应模型第 `i` 种类型”处理，因此模型的
  类型数多于体系的原子类型数时（例如覆盖整个元素周期表的预训练模型）**必须**给出 `type_map`；
- 模型的截断半径不得大于 `simulation.cutoff_radius`，否则邻居表不完整、模型只能看到被截断的
  局部环境，程序在加载模型时报错退出，并提示把截断半径提高到模型的截断半径以上；
- 体系中若存在 `type_map` 未覆盖的原子类型，程序同样在加载时报错退出。

DPA-2、DPA-3、DPA-4 属于**消息传递模型**：原子沿邻居表的边交换描述符信息，ghost 原子也参与这一过程，
因此需要知道每个 ghost 原子来自哪个进程。SupraMD 把 verlet-list 容器在建立 ghost 区域时保存的收发列表
交给模型，其中各维度的收发顺序与 ghost 原子的追加顺序严格一致；顺序不一致时消息会发到错误的原子，
程序在每次计算前都会核对 ghost 原子的数量，数量不符时停止运行。不进行消息传递的模型（如 `se_e2_a`、
`se_atten`）不读取这些信息，计算结果与不支持该功能的版本一致。

示例配置为 `example/dp/config.dp.yaml`（bcc Zr 的 NVT 算例），随安装一并发布到 `share/examples/dp`。
仓库不分发模型文件，运行示例前需要自备模型并修改 `potential.file_path`。

> 该势由编译开关 `MD_FEATURE_POT_DEEPMD_ENABLE_FLAG` 控制，**默认关闭**。构建前需要先安装 deepmd-kit，
> 并用 `MD_DEEPMD_ROOT` 指向其安装目录；目前只支持 verlet-list 容器，运行时需加 `--algo verlet-list`。

### 读模式：从 dump 文件初始化体系

`read_phase` 的读模式不再读取旧的二进制相空间文件，改为读取**文本 dump 文件**（本代码自己写出的
dump，或别的 MD 代码写出的 dump），可用于续算与跨代码接力：

```yaml
read_phase:
  enable: true
  format: "dump"        # 目前只支持 dump，也是默认值
  file_path: "./restart.dump"
  init_step: 20000      # 续算的起始步数
  frame_timestep: 20000 # 读取 `ITEM: TIMESTEP` 等于该值的帧；-1（默认）表示最后一帧
```

读取器（`src/input_dump.cpp`）的行为：

- 先在文件中定位帧（按 `frame_timestep`，或最后一帧），解析帧头：时间步、原子数、盒子边界与
  `ITEM: ATOMS` 的列名；
- 原子段用 **MPI-IO 并行读取**：每个进程解析一段字节区间，一行归属于持有其换行符的进程，
  解析行数再与 `ITEM: NUMBER OF ATOMS` 校验；
- 位置列接受 scaled（`xs`/`ys`/`zs`）、wrapped（`x`/`y`/`z`）与 unwrapped（`xu`/`yu`/`zu`）三种写法，
  速度列可有可无；三斜盒子（带 tilt 因子）的文件会以明确的错误拒绝；
- `type` 列默认按 **1-based**（其他代码的约定）解释；读取本代码自己写出的 0-based dump 时，
  设置环境变量 `SUPRAMD_DUMP_TYPE_ZERO_BASE=1`（也接受 `true`/`yes`/`on`）；
- hash（晶格）容器把原子放到最近的晶格点上：落在别的进程子盒的原子在读取末尾做一次交换，
  读完后仍为空的格点是空位，同一格点上的第二个原子成为间隙原子（近边界的原子会尝试其周期像）；
  verlet-list 容器则直接追加本子盒的原子；
- `read_phase.format` 是“读哪种格式”的唯一开关，`readPhaseFile`（`src/input_read.h`）
  按它选择读取器，上层（frontend、`simulation::createAtoms`、`KMC::createAtoms`、公共 API 的
  `readAtoms`）只传路径与选项，新增一种格式不需要改动它们。公共 API 的 `readAtoms` 现在在
  verlet-list 下也能读（此前会直接中止）。

`read_phase` 的配置字段保持兼容：不写 `format` / `frame_timestep` 的旧配置照常被接受，按默认值
（`dump` / 最后一帧）读取；`file_path` 与 `init_step` 的含义不变。但**配置字段兼容不等于文件兼容**：
`file_path` 现在必须指向 dump 文本文件，v2026.01 的二进制相空间文件已不能再读取
（见下文「不兼容变更与迁移指南」第 4 节）。`version` 仍被解析并打印，但在读
dump 时不再有实际作用（它是旧二进制格式的版本号）。

读模式下 `creation` 块仍需给出 `alloy.types`（元素名、质量、权重），体系的质量与类型编号以它为准，
`create_phase: false`；`creation` 的其余字段（`create_seed`、`lattice` 等）在读模式下被忽略。

### 初速度分布：`creation.create_dist`

创建体系时的初速度分布可配置，取值为 `uniform`（默认，即此前晶格构造器的行为）或 `gauss`：

```yaml
creation:
  create_phase: true
  create_t_set: 300.0      # 目标温度，K
  create_seed: 466953
  create_dist: gauss       # uniform / gauss
```

- `gauss` 对速度的每个分量从均值为 0、标准差为 `sqrt(BOLTZ * tset / mvv2e / mass)` 的正态分布抽样，
  即能量均分给出的宽度；这样在去掉整体动量并按 `tset` 重标定之后，重标定只需修正统计涨落，
  而不必把 `uniform` 的有界速度硬拉伸到目标温度（后者会让初始状态缺少热化体系应有的快原子）。
- `uniform` 保持原行为：每个分量取 `(-0.5, 0.5)` 上的均匀随机数再除以元素质量。
- 两种模式共用 `WorldBuilder::createSystemVelocity`，随机数种子由 `create_seed` 与 MPI 进程号混合，
  因此一个 run 仍可由种子复现，各进程也不会得到同一段速度序列。
- 解析器会拒绝 `uniform` / `gauss` 之外的值（大小写不敏感），而不是静默回退到默认值。

速度场初始化也从各晶格构造器（`LatticeSetup`）上移到了 `createSystemVelocity`：构造器现在只放位置、
速度置零，创建模式的初速度只有这一个入口。这顺带修掉了一个缺陷：KMC 在读模式下调用的是一个自身
有 bug 的 `createVelocity`（三个分量都被写进了 `v[0]`），现在它与 MD 的创建模式一样按配置的分布
填充速度；MD 的读模式则直接采用 dump 里的 `vx vy vz` 列（文件中没有该列时速度为零）。

### 查询可用的势与后端

新增两个命令行开关，直接回答“这个二进制能跑什么”：

```bash
$ supramd --list-pot        # 本二进制已构建的势与后端
eam/alloy #arch: cpu(hash, verlet-list)
eam/cd #arch: cpu(verlet-list)
eam/fs #arch: cpu(hash, verlet-list)
example/morse #arch: cpu(verlet-list)
lj/cut #arch: cpu(verlet-list)

$ supramd --list-pot-all    # 源码里有 kernel 的全部后端（不限于本二进制）
# every backend the potentials have kernels for in the source, not only the ones this binary was built with (see --list-pot)
eam/alloy #arch: cpu(hash, verlet-list), gpu/hip(hash, verlet-list), dsp/hthreads(hash)
...
```

（上面的输出取自一个未开 MLIP2、无加速器的构建，所以没有 `mlip2` 与 GPU 后端；开了
`-DMD_FEATURE_POT_MLIP2_ENABLE_FLAG=ON` 后 `mlip2` 会出现在列表里。）

实现要点：

- 每个势在本文件旁边声明自己的元数据（`src/potential/potential_info.h`）：配置文件里选它的名字，
  以及每个后端支持的原子数据结构（hash / verlet-list），并提供 `is_accelerated()` 与
  `supports(arch, data_structure)`；
- 第三方自定义势的元数据来自 `custom::Registry`，用户接入自己的势**无需新增任何代码**；
- 数据结构只列出势真正实现了的后端：eam 与 mlip2 两种容器都有，`lj/cut` 与第三方势只有 verlet-list；
- `--list-pot` 只保留宿主后端与**本二进制实际编译进去的加速器**（CUDA / HIP / hThreads），
  `--list-pot-all` 则是源码能力矩阵，输出前会有一行说明这不是本二进制的运行时能力；
- 顺带清理：`--version` 不再输出 `with GPU: HIP (eam)` 这类不完整的势信息（已移到 `--list-pot`），
  并修正了 hThreads 构建下 `ARCH_TH` 宏未被发布的问题。

### 示例配置随安装一起发布

新增 CMake 选项 `MD_INSTALL_EXAMPLES`（默认 `ON`），`cmake --install` 会把示例配置装到
`<prefix>/share/examples`：

```
share/examples/config.md.yaml
share/examples/config.md-npt.yaml
share/examples/config_nh.yaml
share/examples/config.kmc.yaml
share/examples/deform/config.md-npt-tension.yaml
share/examples/custom-potential/config.morse.yaml
share/examples/lj-cut/{config.lj.yaml,lj.pot}
share/examples/mlip/config.mtp.yaml
share/examples/dp/config.dp.yaml
```

- 安装清单在 `example/CMakeLists.txt` 中逐个文件列出，而不是用通配符：`example/` 同时也是跑算例的
  目录，里面会有 `*.dump`、`*.csv` 等运行产物与下载来的势表，它们都不应该进入安装目录；
- 新增示例 `example/mlip/config.mtp.yaml`：用 MTP（mlip-3）势跑 2000 原子 bcc W 的 NVT 算例。
  它需要以 `-DMD_FEATURE_POT_MLIP2_ENABLE_FLAG=ON` 构建（用 `--list-pot` 确认 `mlip2` 在列），
  `potential.file_path` 直接指向模型文件本身（本例为 `pot.mtp`）而不是配置文件——mlip-3 的 settings
  由本程序自行合成；仓库不分发模型文件，需自备（并已在 `.gitignore` 中排除
  `example/mlip/*.mtp`）。示例中 `cutoff_radius`（5.0 Å）不小于模型的 `max_dist`；
- 安装后的算例可直接运行（配置里的路径相对于工作目录）：
  `cd <prefix>/share/examples/lj-cut && <prefix>/bin/supramd -c config.lj.yaml`；
- `-DMD_INSTALL_EXAMPLES=OFF` 时不会生成任何示例安装规则。

### 日志噪声清理

- 删掉了每个时间步都打印的 `simulating steps: n/total` 一行；
- 每步打印的 `simulated physical time` 与之合并，只在 stage 结束时（紧跟性能行）输出一次：
  ```log
  simulated steps: 12/18, simulated physical time: 0.0048 ps.
  ```
  判定条件与性能日志一致，因此两行报告始终自洽；
- 删除 EAM verlet-list 无牛顿第三定律路径上残留的 `unimplemented func` 打印（该函数早已实现，
  这行输出会误导用户以为走了一条未实现的路径）。

### 热力学输出：原子数与质量密度

`output.thermo.presets` 的 `with` 列表新增两项（追加在 `etotal` 之后，未使用它们的输出格式保持不变）：

```yaml
thermo:
  presets:
    - name: my_thermo
      output_target: md.csv
      with: [step, temp, pe, ke, etotal, natoms, density]
```

- `natoms`（别名 `atoms`）：整个体系的真实原子数，跨所有进程归约；空位不算原子，ghost 原子不计入。
- `density`：体系总质量除以盒子体积，单位 g/cm³。质量由各进程的相对原子质量求和归约，仅在预设
  请求该列时才执行归约。

### 公共 API（supra API）重构

公共 API 重新设计为 `System` / `Env` / `Runner` / `output` 四个概念：`Env` 负责 `MPI_Init` 与加速器
环境，`System` 负责建盒、建原子、设势与时间步，`Runner` 承载系综与 actions，`output` 提供 trajectory
与 thermo。新增两个完整示例：

- `apis/examples/npt`：NVT 弛豫 + NPT 的两段式驱动；
- `apis/examples/cascade`：级联场景（对 PKA 施加初始速度）；

同时新增 `apply_newton_3rd_law(bool)` API 与对应的 `--no-newton` 命令行开关（默认开启牛顿第三定律）。

### 命令行新增开关

| 开关 | 说明 |
| --- | --- |
| `--no-newton` | 关闭牛顿第三定律（默认开启），用于与不使用牛顿第三定律的对端做对比 |
| `--acc-dsp` | 在天河架构上启用 MT3000 DSP 加速 |
| `--image <path>` | 指定 hThreads 架构的核函数镜像（`.dat`）路径 |
| `--list-pot` | 列出本二进制已构建的势及其后端与数据结构（详见[上文](#查询可用的势与后端)） |
| `--list-pot-all` | 列出源码中有 kernel 的全部势与后端（与 `--list-pot` 同时给出时以它为准） |

### 天河 Matrix-3000（hThreads / DSP）移植

合并了基于天河 Matrix-3000 异构架构的 MISA-MD 实现（算法来自 Future Generation Computer Systems
论文工作），并更新到与当前主分支一致的引擎 API（含能量与应力支持）。相关改动：

- 新增 `MD_TH_ARCH_ENABLE_FLAG` 构建开关与 `src/arch/hthreads/` 源码目录；
- 设备镜像 `.dat` 改由 CMake 生成，并由 `configure_file` 生成 `md_hthreads_building_config.h`
  携带镜像路径（原 Makefile 方式废弃）；
- 修复宿主侧与设备侧 `AtomElement` 尺寸不一致导致的数据污染崩溃；
- 修复 hThreads 核函数代码 `kernel.c` 的编译错误；
- EAM 计算 API 更新到最新引擎接口。

### 性能基准测试框架 `md::bench`

新增 `benchmarks/` 目录，包含一套从零实现的 MPI 感知基准框架（`core/`，库名 `bench_core`）与 MD 用例
（`cases/`，二进制 `md-bench`）。之所以不复用 `google/benchmark`：MD 的测量是**集体**的（每个 rank 都要
跑同一个 benchmark，只有主进程输出），而报告的时间应是各 rank 的归约而非单进程时间。

```bash
$ cmake -DCMAKE_BUILD_TYPE=Release -H. -Bbuild/
$ cmake --build build --target md-bench
$ ./build/benchmarks/cases/md-bench --benchmark_describe      # 列出用例与说明
$ ./build/benchmarks/cases/md-bench --benchmark_filter=BM_Eam
```

- 用例：`BM_EamHash`、`BM_EamVerletList`（同一 Fe–Cu–Ni EAM 体系，两种数据结构可直接对比）、
  `BM_Mtp`，以及三者的加速器版本 `BM_Hetero*`（含 20 步不计时的预热）。
- 统一使用**固定迭代步数**（无时间预算、无自动校准），因此报告中的 `Iterations` 就是步数，跨机器可比。
- 计数器输出 `atoms`、`atom_steps/s`、`ns/day`；加速器用例额外报告设备时间作为计数器。
- 输出格式支持 console / csv / json；每行结果附带各 rank 时间的最大值/最小值（`rank_time_min` /
  `rank_time_max`），因为分布式步耗时由最慢的 rank 决定。
- 缺少后端时用例不会让进程失败，而是以 `SkipWithError()` 标记为 skipped，并提示需要打开的配置开关。

默认 `MD_BENCHMARK_ENABLE_FLAG=ON`。编写自己的用例请见 `benchmarks/API.md`。
**注意**：`md-bench` 需要在仓库根目录运行（用例中的势文件为相对路径）。

---

## 缺陷修复

| 修复 | 影响 |
| --- | --- |
| 各 MPI 进程生成相同的原子类型/速度随机序列 | NVT 中出现异常大的温度涨落；修复后每个进程独立随机 |
| MTP 势的压力张量 virial 部分始终为零（代码里是 `assert(false)`） | NPT + MTP 时压强只剩动能项（等价于理想气体）。现从 mlip-3 的 `stresses[9]` 重映射为压力张量；HIP 后端无应力实现，改为在 ghost 力交换前于宿主侧按 `sum(x_b · f_a)` 重算 |
| 全局原子计数使用 `int` 保存跨进程求和 | 超过约 7.15 亿原子时 `3N-3` 溢出。新增 `_type_atom_count_global` 与 `MPI_DATATYPE_GLOBAL_ATOM_COUNT`，所有跨进程求和的原子数（热浴自由度、温度/重标定、RDF、dump、公共 API、`get_global_n_atoms`）改用它，`_type_atom_count` 保持“单进程计数”语义 |
| FCC 原子构造器使用了 `sub_box_start_measure_pos[0]` 计算 y/z 起点 | 非立方子盒（y/z 晶格原点非零）被建到了错误位置 |
| 创建原子类型时把随机数种子写死为 0，配置中的 `alloy.create_seed` 没有传到原子类型的随机数生成器 | `alloy.create_seed` 不生效：合金中各类型的原子分布只由程序内部的固定种子决定，修改该配置项没有任何效果。现在该种子（与进程编号混合后）会传到原子类型的随机数生成器，与初速度的种子 `creation.create_seed` 相互独立 |
| verlet-list 容器下，把 ghost 原子受力发回其所属进程时，收发列表的方向没有翻转 | ghost 原子的受力被加到了错误的原子上，原子受力因此偏离正确值。通信过程本身不会报错，因此此前没有任何提示。以 4 进程、6×6×6 bcc W 的 MTP 算例为例，各进程局部受力绝对值之和由修复前的 77–93 降到 5.2–5.6（完美晶体的总受力应为零）。同时为该通信模块补充了 5 个单元测试 |
| `ConfigParser::newInstance()` 第二次调用会静默跳过解析 | 同一进程内多次解析配置时失败（单元测试暴露） |
| `actions.deform` 拒绝 `e_rate <= 0` | 无法指定单轴压缩；现只拒绝 `e_rate == 0` |
| LJ 势包含不存在的头文件 | 编译失败 |
| `setup_ghost_comm` 单元测试因 ghost 原子缺少 id 而失败 | 新增 CMake 选项 `MD_OPT_COMM_INC_ATOM_ID_FLAG`，默认取 `MD_TEST_ENABLE_FLAG` 的值：构建测试时自动带上 id，不构建测试时不付出更大的 ghost 通信消息开销 |
| md-builder 单元测试缺少势文件 | 测试无法运行 |
| hThreads 核函数编译错误、宿主/设备 `AtomElement` 尺寸不一致 | 编译失败与运行时崩溃 |
| `compute_rdf_test` 直接包含 AoS 头文件 | 默认 GPU/DCU 预置使用 SoA 内存布局，该测试在 HIP 构建下编译失败（AoS 头在 SoA 下既无法解析，也会重定义 `MD_LOAD_ATOM_VAR`）。改用 `atom_props_macro_wrapper.h` |
| EAM verlet-list 无牛顿第三定律路径残留 `unimplemented func` 打印 | 误导用户以为该路径未实现 |
| 每个时间步打印进度与物理时间两行日志 | 长算例日志噪声极大；合并为 stage 结束时的一行 |
| KMC 读模式调用的 `createVelocity` 三个分量都写进 `v[0]`；初速度初始化分散在各晶格构造器里 | 速度场只有一个入口 `createSystemVelocity`，按配置的分布填充，KMC 读模式同样受益 |
| 热力学 CSV 使用 iostream 默认的 6 位有效数字 | 压力等分量在 CSV 中精度不足，难以与参考值逐位比对；输出改为 `std::setprecision(17)` |

---

## 不兼容变更与迁移指南

### 1. `set_v` / `del_atoms` / `velocity` 迁入 `stages[].actions.*`

此前写在 stage 顶层的字段现在统一放在 `actions` 下，且 `set_v` 的 `collision_step` 更名为 `step`。

```yaml
# v2026.01
stages:
  - name: cascade
    set_v:
      collision_step: 2
      lat: [40, 40, 40, 0]
      energy: 10000.0
      direction: [1.0, 2.0, 2.0]

# v2026.02
stages:
  - name: cascade
    actions:
      set_v:
        step: 2
        lat: [40, 40, 40, 0]
        energy: 10000.0
        direction: [1.0, 2.0, 2.0]
```

仓库内所有示例配置已迁移完成，可作为对照：`example/config.md.yaml`、`example/config_nh.yaml` 等。

### 2. NPT 压强控制模式必须显式指定

`ensemble.npt_mttk` 必须设置 `P_iso`、`P_aniso`、`P_xyz` 三者之一；旧的单一标量压强写法不再适用。
参考 `example/config.md-npt.yaml`。

### 3. `set_v` 语义由“叠加”改为“设置”

`set_v` 现在把 PKA 的速度**设置**为给定方向与能量对应的速度，而不是在原速度上叠加。

### 4. 读模式的输入文件格式由二进制换为 dump 文本

`read_phase` 描述的输入不再是旧的二进制相空间文件，而是 dump 文本文件。`read_phase` 的字段本身
向后兼容（旧配置仍能被解析，`format` 缺省为 `dump`），但**旧二进制文件不能再读**：已有算例需要用
dump 输出重新导出，或用本版的 dump 输出作为续算起点。

### 5. 热力学 CSV 的数值精度提高

`output.thermo.presets` 写到 CSV 的数值改为 17 位有效数字（此前保留 6 位）。解析脚本若对列宽或
字符串比对做了假设，需要放宽。

### 6. 新增构建选项 `MD_OPT_COMM_INC_ATOM_ID_FLAG`

默认值跟随 `MD_TEST_ENABLE_FLAG`。若你有自建的、依赖 ghost 原子 id 的下游代码或测试，需要显式打开它。

### 7. 依赖版本

- `mtp3` 升到 v0.2.1：修复无 GPU 支持时 CMake 脚本的构建错误；
- `hip-potential` 升到 v0.5.2：统一内部引用的 `potential` 包路径，修复 GPU 构建时 `pkg fetch`
  把同一个包当成两个不同包的问题。

---

## 构建、依赖与测试

### 新增/变更的 CMake 选项

| 选项 | 默认 | 说明 |
| --- | --- | --- |
| `MD_BENCHMARK_ENABLE_FLAG` | `ON` | 构建 `md-bench` 性能基准 |
| `MD_OPT_COMM_INC_ATOM_ID_FLAG` | `= MD_TEST_ENABLE_FLAG` | ghost 通信是否携带原子 id |
| `MD_CUSTOM_POTENTIAL_SAMPLE` | `ON` | 构建示例第三方势（`example/morse`） |
| `MD_CUSTOM_POTENTIAL_DIRECTORY` | 空 | 用户势源码目录 |
| `MD_CUSTOM_POTENTIAL_CMAKE_FILE` | 空 | 用户势所需的额外 cmake 片段 |
| `MD_TH_ARCH_ENABLE_FLAG` | `OFF` | 天河 hThreads / DSP 架构 |
| `MD_FEATURE_POT_DEEPMD_ENABLE_FLAG` | `OFF` | 编译 deepmd-kit 机器学习势。打开后用 `MD_DEEPMD_ROOT` 指向 deepmd-kit 的安装目录；若头文件与库不在同一目录下，改为成对设置 `MD_DEEPMD_INCLUDE_DIR` 与 `MD_DEEPMD_LIBRARY` |
| `MD_INSTALL_EXAMPLES` | `ON` | `cmake --install` 时安装 `share/examples` 下的示例配置 |

### 测试

- 新增单元测试：RDF 配置解析与 RDF 实现、自定义势 API/适配器/单一头文件包含性、热力学配置解析与
  原子数/密度计算、`actions.*` 解析、verlet-list 的 `remove_atoms_in_region`、
  `config_parsing_vsl` 等；以及 dump 读取器 `tests/unit/input/dump_input_test.cpp`（帧头解析、帧定位、
  hash/verlet-list 两种容器的读入与跨进程交换、`SUPRAMD_DUMP_TYPE_ZERO_BASE` 的编号、非 dump 文件
  与三斜盒子的报错）、`eam/cd`（对 `tests/unit/potential/cdeam-reference.dump` 参考盒逐原子比对
  能量与力、力总和为零、单一元素盒须与 `eam/alloy` 一致、ghost 区域、单/多进程）、
  `potential/potential_info_test.cpp`（名字、eam 的加速器矩阵、各势的数据结构、`--list-pot` 的后端
  裁剪与行格式）、`config_parsing_create_dist_test`（默认值、两个取值、大小写与拒绝未知值）与
  `world_builder_dist_test`（两种分布的峰度与目标温度、同种子可复现、各进程的速度序列互不相同）。
- 本版后期新增的单元测试：
  - verlet-list 的 ghost 受力通信模块（`verlet_list_ghost_force_packer_test.cpp`，5 个用例：收发长度、
    发送时打包的内容、接收时写入的原子、一次完整的收发往返，以及「一对原子相互作用的力大小相等、
    方向相反」这一性质）；
  - `alloy.create_seed` 的配置解析与传递（`config_parsing_alloy_seed_test`、`world_builder_alloy_seed_test`）；
  - deepmd-kit 势的配置解析（`config_parsing_deepmd_potential_test.cpp`：模型路径、`params` 的内容、
    缺少 `file_path`、`params` 不是映射、未知类型的报错信息）。该测试不需要安装 deepmd-kit，
    在任何构建下都会运行；势函数本身的计算没有单元测试，是通过与 deepmd-kit 自身的计算结果比对来验证的。
- 测试二进制通过 `md_attach_custom_potentials` 链入第三方势，使测试可以注册自己的势。
- 新增回归测试框架：`tests/regression/run-reg-local.py` 与 `md-builder.yaml`（描述回归/单元/构建测试），
  并给出 “NVT test for BCC Fe” 回归用例。持续集成改用 md-builder v3.0.0：进程数与 MPI 启动方式由
  环境提供（`MD_RANKS`、`MD_MPIRUN`、`MD_MPI_NP`），回归测试固定使用 regression-tests 的 v0.1.0
  版本，而不跟随其主分支；同时新增**性能测试**阶段，用 `md-bench` 产生 Google Benchmark 格式的
  性能报告，回归测试与性能测试两个阶段只在推送到 `master`、`main`、`develop` 分支时运行。
- 说明：`eam/cd` 的单元测试需要 `example/FeCr.cdeam`（势文件不入库），文件缺失时用例报 `GTEST_SKIP`
  而非中断整个测试二进制；`md-test` 建议在仓库根目录运行（用例中的势文件为相对路径）。
- 发布前事项：`version.cmake` 中的 `MD_VERSION` 当前仍是 `2026.01`，打 v2026.02 标签前需改为
  `2026.02`（`supramd --version` 与安装目录的版本号都取自它）。

---

## 已知限制

- **第三方自定义势、LJ 势、`eam/cd` 与 deepmd-kit 势仅支持 verlet-list 后端**，运行需 `--algo verlet-list`；hash 结构
  尚未接入（`--list-pot` 会如实列出这一点）。
- **`eam/cd` 只支持二元体系**，势文件必须是带 h(x) 尾部的 `setfl` 文件，且文件截断半径必须与
  `simulation.cutoff_radius` 完全一致。
- **deepmd-kit 势只支持 verlet-list 容器，且只能在 CPU 上运行**（没有 GPU 后端）；运行需加
  `--algo verlet-list`。仓库与安装包都不包含模型文件，需要自备。
- **deepmd-kit 势不能读取训练得到的检查点文件（`.pt`）**，只能读取冻结后的 `.pb`、`.pth` 与 `.pt2`。
  带多个拟合头的多任务模型需要先冻结到其中一个头，因为接口只接收一个模型文件，无法指定使用哪个头。
- **deepmd-kit 势在多进程下要求编译时使用的 MPI 与 deepmd-kit 自带的是同一套**。deepmd-kit 的
  安装包通常自带一份 MPI 实现，如果 SupraMD 是用另一套 MPI 编译的，单进程运行正常，但多进程运行时
  会在模型的计算过程中崩溃，并且不会给出指向原因的错误信息。构建前请确认 SupraMD 链接的 MPI 与
  deepmd-kit 的一致。
- **`.pt2` 格式的模型在多进程下要求导出时使用 `use_loc_mapping=False`**，否则模型拒绝运行。这是
  模型文件自身的属性，无法在程序一侧绕过。
- **读模式目前只支持 `dump` 一种格式**，且拒绝三斜盒子（带 tilt 因子）的 dump；`type` 列默认按
  1-based 解释，读本代码自己写的 dump 需设置 `SUPRAMD_DUMP_TYPE_ZERO_BASE=1`。
- **MTP 模型文件不随仓库或安装包分发**，`example/mlip/config.mtp.yaml` 需要自备 `pot.mtp`；
  `potential.file_path` 指向模型本身，模型的 `max_dist` 不得超过 `simulation.cutoff_radius`。
- **MTP 的应力在 HIP（`--acc-gpu`）后端未实现**，代码改为在宿主侧用一次 O(N) 遍历重算，且只在真正需要
  压力的步骤执行；hash 数据结构复用了同一实现，但未单独标定。
- **hThreads / DSP 代码目前只在天河上做过编译验证**，未运行完整测试。
- `actions.deform` 目前只支持**单轴**拉伸/压缩，不支持多轴、剪切或扭转。
- `example/custom-potential/config.morse.yaml` 引用的 `docs/custom-potential.md` 与
  `example/mlip/config.mtp.yaml` 引用的 `docs/build/mtp-potential.md` 尚未提交，这两个示例的说明
  目前以源码注释与本文档为准。
- RDF 输出文件仅由主进程写入，采样在 stage 内按 `every_steps × repeat` 的节奏分块写入文件。

---

## 完整 PR 列表

| PR | 说明 |
| --- | --- |
| #48 | EAM on hThreads（天河 Matrix-3000 / DSP 移植） |
| #51 | NPT 系综：各向异性模式与修正项 |
| #52 | 配置解析 `ensemble.npt_mttk.P_xyz` 与 DIAG/ANISO 调用 |
| #53 | 新的 Nosé–Hoover 链 NVT |
| #54 | `actions.deform` 配置解析与形变实现 |
| #55 | `del_atoms` / `velocity` / `set_v` 迁入 `stages[].actions.*` |
| #56 | supra 公共 API 重构 |
| #57 | 牛顿第三定律的命令行开关与 API |
| #58 | LJ 势 |
| #60 | 修复配置解析测试失败 |
| #61 | 修复 fcc 构造器非立方子盒 |
| #62 | `actions.deform` 支持负应变率（压缩） |
| #63 | 依赖包版本升级（mtp3、hip-potential） |
| #64 | 回归测试框架与用例 |
| #65 | RDF 计算 |
| #66 | 第三方自定义势与 API |
| #67 | 热力学输出原子数与密度 |
| #68 | 全局原子计数溢出修复 |
| #69 | md-builder 单元测试修复与 ghost 通信 id 选项 |
| #70 | MTP virial 接入压力张量 |
| #71 | 性能基准框架与 `md-bench` 用例 |
| #72 | `--list-pot` / `--list-pot-all` 与势元数据 |
| #73 | 日志噪声清理（每步进度行、残留的 `unimplemented func` 打印） |
| #74 | 二元浓度依赖 EAM 势 `eam/cd` |
| #75 | 读模式：从 dump 文件初始化体系 |
| #76 | 修复 HIP 构建下 `compute_rdf_test` 的 AoS 头包含 |
| #77 | 初速度分布 `creation.create_dist`（`uniform` / `gauss`） |
| #78 | 示例配置安装与 MTP 示例配置 |
| #79 | 修复 verlet-list 下 ghost 原子受力的通信方向，并将该通信模块提取为通用模块 |
| #80 | 修复 `alloy.create_seed` 未生效 |
| #81 | 持续集成改用 md-builder v3，新增性能测试与分支过滤 |
| #82 | deepmd-kit 机器学习势 |
