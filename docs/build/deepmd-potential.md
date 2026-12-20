---
sidebar_position: 8
id: deepmd-potential
title: deepmd-kit 机器学习势函数集成
sidebar_label: deepmd-kit 势函数
---

import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';

[deepmd-kit](https://github.com/deepmodeling/deepmd-kit) 是一个机器学习势函数工具包，
支持 DPA-1、DPA-2、DPA-3、DPA-4 等模型（如 DPA-3.3-1M、DPA4-Neo 等）。
SupraMD 通过 deepmd-kit 稳定的 C ABI（`libdeepmd_c`）调用这类模型，用于分子动力学模拟中的
能量和力的计算。

:::note
SupraMD 使用的是 deepmd-kit C 接口的 **header-only C++ 封装**（`deepmd/deepmd.hpp` 中的
`deepmd::hpp::DeepPot`），而不是更重的 `deepmd::DeepPot`（`api_cc`，`libdeepmd_cc`）——
后者会把 TensorFlow / PyTorch 后端拖进本项目的链接过程，而 C ABI 不会。
:::

## 1. 安装 deepmd-kit

deepmd-kit 是一个基于 pip / conda 的包（它需要 TensorFlow 或 PyTorch 后端），
不属于 `pkg` 管理的依赖，因此它不在 `pkg.yaml` 中，而是由 CMake 自行查找。

推荐使用 conda 安装 CPU 版本：

```bash
conda create -n deepmd python=3.12
conda activate deepmd
conda install -c conda-forge deepmd-kit
```

或者用 pip 安装：

```bash
pip install deepmd-kit[cpu]
```

安装完成后，可以先确认它可用：

```bash
dp --version
```

:::note
`libdeepmd_c` 只是一个薄封装，其背后还依赖 deepmd-kit 的后端（PyTorch / TensorFlow）动态库。
这些库不会随链接自动进入加载器搜索路径，因此**运行时**需要把 deepmd-kit 的库目录加入
`LD_LIBRARY_PATH`，例如 conda 环境下：

```bash
export LD_LIBRARY_PATH=$CONDA_PREFIX/lib:$LD_LIBRARY_PATH
```

漏掉这一步时，程序启动会报 `libtensorflow_framework.so: cannot open shared object file`
之类的错误，但该错误指向的是运行环境而非编译过程，容易误判。本文后续的示例都默认已经设置好。
:::

:::tip
需要 GPU 版本时，请安装对应 CUDA / ROCm 的变体（例如 `deepmd-kit[gpu]`），
并在配置文件中通过 `potential.params.gpu_rank` 指定模型运行在哪张卡上。
:::

## 2. 编译支持 deepmd 的 SupraMD

在编译时打开 `MD_FEATURE_POT_DEEPMD_ENABLE_FLAG` 选项，并通过 `MD_DEEPMD_ROOT`
指向 deepmd-kit 的安装前缀（即包含 `include/deepmd/deepmd.hpp` 和 `lib/libdeepmd_c.so` 的目录）：

<Tabs>
  <TabItem value="host" label="CPU 版本" default>
    ```bash
    cmake -S . -B build -G Ninja \
      -DCMAKE_BUILD_TYPE=Release \
      -DMD_FEATURE_POT_DEEPMD_ENABLE_FLAG=ON \
      -DMD_DEEPMD_ROOT=$CONDA_PREFIX
    cmake --build build -j 4
    ```
  </TabItem>
  <TabItem value="preset" label="使用 CMake Preset">
    ```bash
    cmake --preset=host-default \
      -DCMAKE_BUILD_TYPE=Release \
      -DMD_FEATURE_POT_DEEPMD_ENABLE_FLAG=ON \
      -DMD_DEEPMD_ROOT=$CONDA_PREFIX
    cmake --build --preset=host-default
    ```
  </TabItem>
</Tabs>

相关的 CMake 选项与变量如下：

| 选项 / 变量 | 取值 | 默认值 | 说明 |
| :- | :-: | :-: | :- |
| `MD_FEATURE_POT_DEEPMD_ENABLE_FLAG` | ON/OFF | OFF | 是否编译 deepmd-kit 势函数支持 |
| `MD_DEEPMD_ROOT` | 路径 | 空 | deepmd-kit 安装前缀，CMake 据此自动搜索头文件与库 |
| `MD_DEEPMD_INCLUDE_DIR` | 路径 | 空 | 显式指定 `deepmd/deepmd.hpp` 的上一级目录（需与下一项同时设置） |
| `MD_DEEPMD_LIBRARY` | 路径 | 空 | 显式指定 `libdeepmd_c` 的完整路径（需与上一项同时设置） |

当 deepmd-kit 的头文件和库不在同一前缀下时，可以改用显式的一对变量：

```bash
cmake -S . -B build \
  -DMD_FEATURE_POT_DEEPMD_ENABLE_FLAG=ON \
  -DMD_DEEPMD_INCLUDE_DIR=/path/to/include \
  -DMD_DEEPMD_LIBRARY=/path/to/lib/libdeepmd_c.so
```

:::note
`MD_DEEPMD_INCLUDE_DIR` 与 `MD_DEEPMD_LIBRARY` **必须成对设置**。只设置其中一个是歧义的
（无法判断该用哪一套安装），CMake 会直接报错退出。
:::

### 验证编译结果

编译完成后，可以用 `--list-pot` 检查 deepmd 是否已注册：

```bash
./build/bin/supramd --list-pot
```

输出中应包含类似如下一行：

```text
deepmd #arch: cpu(verlet-list)
```

## 3. 准备模型文件

deepmd-kit 的模型有多种格式，**支持的格式取决于你使用的推理路径**：

| 格式 | 说明 | 是否支持 |
| :- | :- | :-: |
| `.pb` | TensorFlow 冻结图 | 支持 |
| `.pth` | TorchScript（`dp freeze` 产出） | 支持 |
| `.pt2` | PyTorch Exportable / AOTInductor 归档 | 支持（见下方说明） |
| `.pt` | 普通 PyTorch state_dict | **不支持** |

:::warning
预训练模型（从 deepmd-kit registry 下载的 `.pt` 文件）是**普通 PyTorch state_dict**，
它不包含可执行的计算图，因此**无法被 C++ 接口直接加载**。
必须先把它转换成受支持的格式，例如用 `dp freeze` 冻结成 `.pth`。
:::

### 多任务模型需要先冻结到单个 head

DPA-3 系列的预训练模型通常是**多任务模型**（一个描述符带多个拟合头，即多个 head）。
C 接口只接受一个模型文件，无法指定使用哪个 head，因此必须先冻结到你想用的那一个：

```bash
# 查看模型包含哪些 head
dp --pt show DPA-3.3-1M.pt model-branch

# 冻结到指定的 head，输出 .pth
dp --pt freeze -c DPA-3.3-1M.pt --head Domains_Alloy -o my_model.pth
```

### `.pt2` 格式的两个限制

`.pt2` 是较新的导出格式，性能通常更好，但对 ghost 原子的处理方式与 `.pth` 不同，
使用时需要注意：

1. **多进程运行时，模型导出时必须带 `use_loc_mapping=False`**。
   否则 deepmd-kit 会拒绝运行并提示重新导出。
2. **单进程运行时，需要通过邻居表提供每个原子的 owner 映射**。
   SupraMD 已经自动完成这一步，无需用户干预。

:::note
并非所有模型都能导出为 `.pt2`。例如 DPA-3 系列在 `dp --pt-expt convert-backend` 转换时
可能在 Dynamo / Inductor 阶段失败，此时请继续使用 `.pth`。
:::

## 4. 配置与运行

在配置文件中将 `potential.type` 设为 `deepmd`，并用 `potential.file_path` 指向模型文件：

```yaml
potential:
  format: "deepmd"        # 仅用于日志记录
  type: "deepmd"          # 选择 deepmd-kit 势函数
  file_path: "example/dp/zr.pth"
  params:
    gpu_rank: 0           # 模型运行的 GPU 编号；无 GPU 时填 0
    type_map: ["Zr"]      # 系统各原子类型对应的元素名，按 creation.alloy.types 的顺序
```

各字段说明如下：

| 字段 | 必填 | 说明 |
| :- | :-: | :- |
| `potential.type` | 是 | 固定为 `deepmd` |
| `potential.file_path` | 是 | 模型文件路径（`.pb` / `.pth` / `.pt2`） |
| `potential.params.gpu_rank` | 否 | 模型运行的 GPU 编号，默认 `0` |
| `potential.params.type_map` | 否 | 系统各原子类型对应的元素符号，按原子类型顺序给出 |

### 关于 `type_map`

deepmd 模型内部按**自己训练时的元素顺序**给原子类型编号，而 SupraMD 按配置文件里
`creation.alloy.types` 的声明顺序编号，两者不一定一致。`type_map` 就是用来建立这个对应关系的。

- 当系统原子类型数 **等于** 模型原子类型数时，可以省略 `type_map`，此时按顺序一一对应。
- 当系统原子类型数 **少于** 模型原子类型数时（例如模型训练时覆盖了全部 118 种元素），
  **必须**显式给出 `type_map`，否则程序会报错并提示你补上。

例如使用覆盖全周期表的 DPA 模型模拟纯 Zr 系统：

```yaml
potential:
  type: "deepmd"
  file_path: "my_zr_model.pth"
  params:
    type_map: ["Zr"]
```

### 运行

```bash
mpirun -np 4 ./build/bin/supramd --conf config.dp.yaml --algo verlet-list
```

:::warning
deepmd 势函数**只支持 verlet-list 原子容器**，必须通过 `--algo verlet-list` 指定。
使用其他原子容器（如 `hash`）时程序会直接报错退出。
:::

### 关于截断半径

`simulation.cutoff_radius` **不能小于**模型自身的截断半径（`rcut`），否则模型只能看到被截断的
局部环境，得到错误的能量。程序在加载模型时会自动核对：

- 若 `simulation.cutoff_radius < 模型 rcut`，程序报错退出并提示你把截断半径提高到至少模型的 rcut；
- 若 `simulation.cutoff_radius >= 模型 rcut`，正常继续。

例如 DPA-3.3-1M 的 `rcut = 6.0`，则配置中应写：

```yaml
simulation:
  cutoff_radius: 6.0
```

## 5. 完整示例

仓库中的 `example/dp/config.dp.yaml` 是一个可直接运行的完整示例，
模拟 1000 个原子（`10 × 10 × 10` 晶格）的 bcc Zr 系统：

```yaml
simulation:
  phasespace: [10, 10, 10]
  cutoff_radius: 6.0
  lattice_const: 3.571
  def_timesteps_length: 0.001

potential:
  format: "deepmd"
  type: "deepmd"
  file_path: "example/dp/zr.pth"
  params:
    gpu_rank: 0
    type_map: ["Zr"]

creation:
  create_phase: true
  create_seed: 466953
  create_t_set: 300.0
  create_dist: uniform # initial velocity distribution: uniform (default) or gauss
  lattice:
    style: bcc
  alloy:
    types:
      - name: Zr
        mass: 91.224
        weight: 1

stages:
  - name: run
    step_length: 0.001
    steps: 100
    ensemble:
      type: "nvt"
      nvt:
        type: "nose-hoover"
        T_target: 300.0
        tau: 0.01
    thermo_logs:
      use: my_thermo
      every_steps: 10
```

运行方式：

```bash
mpirun -np 4 ./build/bin/supramd --conf example/dp/config.dp.yaml --algo verlet-list
```

## 6. 常见问题

**程序没有任何错误信息就退出（MPI_Abort）**

deepmd-kit 的 C 接口在某些失败情况下（例如模型格式不支持、后端无法创建）会直接终止进程，
而不返回可读的错误信息。遇到这种情况时，请优先排查：

1. 模型格式是否受支持（`.pt` 不支持，需先冻结成 `.pth`）；
2. 多进程运行时 MPI 运行时是否匹配（见下方「多进程运行时段错误」）。

**报错 `Invalid communicator`**

这通常意味着模型需要消息传递（DPA-2 / DPA-3 / DPA-4），但邻居表没有携带通信元数据。
SupraMD 已经自动处理这一情况；若仍出现，请确认使用的是 `--algo verlet-list`。

**报错提到 `mapping` 或 `maps to owner`**

这是 `.pt2` 模型在缺少原子 owner 映射时的报错。SupraMD 已自动填充该映射，
若仍出现，请确认模型导出时带有 `use_loc_mapping=False`（多进程场景）。

**多进程运行时段错误（`np > 1`）**

如果单进程运行正常，但 `np > 1` 时在 `DP_DeepPotComputeNList2` 内部崩溃，通常是
**MPI 运行时不一致**导致的。deepmd-kit 的 conda 包自带一份 MPI 实现（通常是 MPICH，
`libmpi.so.12`），而 SupraMD 默认可能链接系统的 OpenMPI（`libmpi.so.40`）。
两者在单进程下不会冲突，但在多进程时，SupraMD 的 `MPI_Comm` 会被传进在另一套 MPI 上
编译的 deepmd 后端，从而导致崩溃。

解决办法是**编译 SupraMD 时选用与 deepmd-kit 自带的 MPI 具有相同 SONAME 的 MPI**，
最稳妥的是直接使用 conda 环境自带的 `mpicxx`：

```bash
cmake -S . -B build \
  -DCMAKE_C_COMPILER=$(which mpicc) \
  -DCMAKE_CXX_COMPILER=$(which mpicxx) \
  -DMD_FEATURE_POT_DEEPMD_ENABLE_FLAG=ON \
  -DMD_DEEPMD_ROOT=$CONDA_PREFIX
```

可以用以下命令检查当前二进制链接的是哪一套 MPI：

```bash
ldd ./build/bin/supramd | grep mpi
ldd $CONDA_PREFIX/lib/libdeepmd_c.so | grep mpi
```

如果两处输出的 `libmpi.so.*` 版本号不一致，那么多进程运行就可能出问题。
