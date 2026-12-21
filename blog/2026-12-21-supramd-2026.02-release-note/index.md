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

本版是 v2026.01 之后的一次大版本迭代，主线是**系综与势函数的可用性**：NPT 补齐了三种压强控制模式并支持 MTP 势的压强计算，NVT 换成了严格时间可逆的 Nosé–Hoover 链；同时引入了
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
| 系综 | NPT 支持 `P_iso` / `P_aniso` / `P_xyz` 三种压强控制模式 | #51 #52 |
| 系综 | 新的 Nosé–Hoover 链 NVT（严格时间可逆） | #53 |
| 势函数 | 第三方自定义势（注册表 + API + CMake 接入 + Morse 示例） | #66 |
| 势函数 | LJ 势（verlet-list） | #58 |
| 势函数 | MTP 势支持压强张量中的 virial 项（NPT + MTP 压强计算正确） | #70 |
| 势函数 | 二元浓度依赖 EAM 势 `eam/cd`（setfl + h(x) 尾部） | #74 |
| 势函数 | deepmd-kit 机器学习势（冻结模型，支持消息传递模型；编译开关默认关闭） | #82 |
| 输入 | 读模式改为读取文本 dump 文件（可续算其他代码的轨迹） | #75 |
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

本版同时补齐了 MTK 修正项，并支持压强张量中 virial 部分为零的情况。

示例配置见 `example/config.md-npt.yaml`。

### NVT：新的 Nosé–Hoover 链

NVT 的热浴改为新的 Nosé–Hoover 链实现，具有严格的时间可逆性，避免了旧实现中因对称性被破坏而产生的系统性漂移。

### `stages[].actions.*`：deform / del_atoms / velocity / set_v

形变与原子级操作统一收拢到 `stages[].actions` 下。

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

`del_atoms` 与 `velocity` 均支持 hash 与 verlet-list 两种数据结构。`set_v` 的语义由“叠加”改为“设置”
（见[迁移指南](#3-set_v-语义由叠加改为设置)）。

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
- hash（晶格 + 间隙原子）与 verlet-list 两种数据结构均支持。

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
- 引擎负责建邻接表、清理力与累加器、把计算模式展开成三个模板参数，并在全邻接表下处理重复计数与 MPI 归约。
- 第三方代码只需包含 API 头文件即可。
- 构建：`cmake/custom_potential.cmake` 收集 `src/potential/custom/sample/*`、`src/potential/custom/user/*`
  与 `${MD_CUSTOM_POTENTIAL_DIRECTORY}/*`，直接编进可执行文件。若自定义势需要第三方库，可通过
  `MD_CUSTOM_POTENTIAL_CMAKE_FILE` 引入自己的 cmake 片段，设置
  `MD_CUSTOM_POTENTIAL_EXTRA_INCLUDE_DIRS` / `MD_CUSTOM_POTENTIAL_EXTRA_LIBS`。
- 随代码附带 `example/morse` 示例势与示例配置 `example/custom-potential/config.morse.yaml`。

> 自定义势目前只支持 verlet-list 后端，运行时需加 `--algo verlet-list`。

### Lennard-Jones 势

新增 `lj/cut` 势，带力、能量与压力张量计算：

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
- 势文件的截断半径必须与 `simulation.cutoff_radius` 完全一致，否则程序启动时报错；
- 热力学与 dump 输出里的 `press` 用整步速度重算动能项，使输出的压强与同一帧写出的速度自洽；
- 目前只有宿主（CPU）实现，且只支持 verlet-list 容器（hash 容器的入口会直接报错）。

### deepmd-kit 机器学习势

新增 `deepmd` 势，使用一份由 [deepmd-kit](https://github.com/deepmodeling/deepmd-kit) 导出的冻结模型计算能量与力，
支持 DPA-1、DPA-2、DPA-3、DPA-4 等模型（包括消息传递模型）。程序本身不需要链接 TensorFlow 或 PyTorch：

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
- 模型的截断半径不得大于 `simulation.cutoff_radius`，否则程序在加载模型时报错退出；
- 体系中若存在 `type_map` 未覆盖的原子类型，程序同样在加载时报错退出。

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

- 位置列接受 scaled（`xs`/`ys`/`zs`）、wrapped（`x`/`y`/`z`）与 unwrapped（`xu`/`yu`/`zu`）三种写法，
  速度列可有可无；三斜盒子（带 tilt 因子）的文件会以明确的错误拒绝；
- `type` 列默认按 **1-based**（其他代码的约定）解释；读取本代码自己写出的 0-based dump 时，
  设置环境变量 `SUPRAMD_DUMP_TYPE_ZERO_BASE=1`（也接受 `true`/`yes`/`on`）；
- hash 与 verlet-list 两种容器均支持；MD 的读模式直接采用 dump 里的速度列，文件中没有该列时速度为零。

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

- `gauss` 按能量均分给出的宽度为速度的每个分量抽样正态分布；这样在去掉整体动量并按 `create_t_set`
  重标定之后，重标定只需修正统计涨落，而不必把 `uniform` 的有界速度硬拉伸到目标温度（后者会让初始
  状态缺少热化体系应有的快原子）。
- `uniform` 保持原行为：每个分量取 `(-0.5, 0.5)` 上的均匀随机数再除以元素质量。
- 两种模式均可由 `create_seed` 复现，且各进程不会得到同一段速度序列。
- 解析器会拒绝 `uniform` / `gauss` 之外的值（大小写不敏感），而不是静默回退到默认值。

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
`-DMD_FEATURE_POT_MLIP2_ENABLE_FLAG=ON` 后 `mlip2` 会出现在列表里。第三方自定义势会自动出现在列表中。）

- 每个势会列出其支持的原子数据结构（hash / verlet-list）；数据结构只列出势真正实现了的后端：
  eam 与 mlip2 两种容器都有，`lj/cut` 与第三方势只有 verlet-list；
- `--list-pot` 只保留宿主后端与**本二进制实际编译进去的加速器**（CUDA / HIP / hThreads），
  `--list-pot-all` 则是源码能力矩阵，输出前会有一行说明这不是本二进制的运行时能力；
- `--version` 不再输出 `with GPU: HIP (eam)` 这类不完整的势信息（已移到 `--list-pot`）。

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

- 新增示例 `example/mlip/config.mtp.yaml`：用 MTP（mlip-3）势跑 2000 原子 bcc W 的 NVT 算例。
  它需要以 `-DMD_FEATURE_POT_MLIP2_ENABLE_FLAG=ON` 构建（用 `--list-pot` 确认 `mlip2` 在列），
  `potential.file_path` 直接指向模型文件本身（本例为 `pot.mtp`）；仓库不分发模型文件，需自备。
  示例中 `cutoff_radius`（5.0 Å）不小于模型的 `max_dist`；
- 安装后的算例可直接运行（配置里的路径相对于工作目录）：
  `cd <prefix>/share/examples/lj-cut && <prefix>/bin/supramd -c config.lj.yaml`；
- `-DMD_INSTALL_EXAMPLES=OFF` 时不会生成任何示例安装规则。

### 日志噪声清理

- 删掉了每个时间步都打印的 `simulating steps: n/total` 一行；
- 每步打印的 `simulated physical time` 与之合并，只在 stage 结束时（紧跟性能行）输出一次：
  ```log
  simulated steps: 12/18, simulated physical time: 0.0048 ps.
  ```
- 删除 EAM verlet-list 无牛顿第三定律路径上残留的 `unimplemented func` 打印。

### 热力学输出：原子数与质量密度

`output.thermo.presets` 的 `with` 列表新增两项（追加在 `etotal` 之后，未使用它们的输出格式保持不变）：

```yaml
thermo:
  presets:
    - name: my_thermo
      output_target: md.csv
      with: [step, temp, pe, ke, etotal, natoms, density]
```

- `natoms`（别名 `atoms`）：整个体系的真实原子数，空位不算原子，ghost 原子不计入。
- `density`：体系总质量除以盒子体积，单位 g/cm³。仅在预设请求该列时才计算。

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
论文工作），支持 hThreads / DSP 加速与能量、应力计算：

- 新增构建开关 `MD_TH_ARCH_ENABLE_FLAG`；
- 设备镜像 `.dat` 由 CMake 生成，可通过 `--image` 指定路径；
- 新增 `--acc-dsp` 命令行开关。

### 性能基准测试框架 `md::bench`

新增 `benchmarks/` 目录，包含一套 MPI 感知的基准框架与 MD 用例（二进制 `md-bench`）。

```bash
$ cmake -DCMAKE_BUILD_TYPE=Release -H. -Bbuild/
$ cmake --build build --target md-bench
$ ./build/benchmarks/cases/md-bench --benchmark_describe      # 列出用例与说明
$ ./build/benchmarks/cases/md-bench --benchmark_filter=BM_Eam
```

- 用例：`BM_EamHash`、`BM_EamVerletList`（同一 Fe–Cu–Ni EAM 体系，两种数据结构可直接对比）、
  `BM_Mtp`，以及三者的加速器版本 `BM_Hetero*`（含 20 步不计时的预热）。
- 统一使用**固定迭代步数**，因此报告中的 `Iterations` 就是步数，跨机器可比。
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
| MTP 势的压力张量缺少 virial 项 | NPT + MTP 时压强只剩动能项（等价于理想气体）；现已计入 virial，HIP 后端同样可用 |
| 全局原子计数溢出 | 超过约 7.15 亿原子时计数溢出，现已修复 |
| FCC 原子构造器在非立方子盒下位置错误 | 非立方子盒（y/z 晶格原点非零）被建到错误位置，现已修复 |
| `alloy.create_seed` 不生效 | 修改该配置项没有任何效果，现已生效（与 `creation.create_seed` 相互独立） |
| verlet-list 下 ghost 原子受力通信方向错误 | ghost 原子的受力被加到错误的原子上且无提示，现已修复 |
| 同一进程内多次解析配置失败 | 已修复 |
| `actions.deform` 拒绝 `e_rate <= 0` | 无法指定单轴压缩；现只拒绝 `e_rate == 0` |
| LJ 势编译失败 | 已修复 |
| 测试构建下 ghost 原子缺少 id | 新增 `MD_OPT_COMM_INC_ATOM_ID_FLAG`（默认跟随 `MD_TEST_ENABLE_FLAG`） |
| hThreads 核函数编译错误与运行时崩溃 | 已修复 |
| EAM verlet-list 无牛顿第三定律路径残留 `unimplemented func` 打印 | 已移除误导性输出 |
| 每个时间步打印进度与物理时间两行日志 | 合并为 stage 结束时的一行 |
| KMC 读模式初速度初始化错误 | 现与 MD 创建模式一样按配置的分布填充速度 |
| 热力学 CSV 仅保留 6 位有效数字 | 改为 17 位，便于与参考值逐位比对 |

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

- 新增回归测试框架与 “NVT test for BCC Fe” 回归用例；持续集成改用 md-builder v3.0.0，
  并新增性能测试阶段（使用 `md-bench`），回归测试与性能测试两个阶段只在推送到 `master`、`main`、
  `develop` 分支时运行。
- 新增了覆盖本版新特性的单元测试。
- 部分测试用例依赖仓库根目录的相对路径势文件，建议在仓库根目录运行 `md-test`。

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
- **MTP 的应力在 HIP（`--acc-gpu`）后端未单独实现**，由宿主侧重算；hash 数据结构复用了同一实现，
  但未单独标定。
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
