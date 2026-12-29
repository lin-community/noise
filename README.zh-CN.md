# noise

[English](README.md) | 简体中文

纯 Lin、零依赖、确定性的程序化噪声库，适用于游戏地形、程序化纹理与数值模拟。

- **零 IO / 零时钟 / 零 FFI**：严禁导入 `std.net`、`std.fs`、`std.time` 或 `std.ffi`，天然支持 Native、`wasm32` 与 `js` 多目标编译。
- **完整 64 位种子确定性**：全部标量与批量接口均接受 `seed: U64`，采用基于 SplitMix64 混合的晶格哈希（无周期重复、零堆分配）。
- **`@NoGC` 热核与 `.rodata` 常量表**：全部标量噪声函数标注 `@NoGC`，梯度查表均采用 `.rodata` `const Slice`（符合 C3）。
- **完整 2D / 3D 噪声族**：Perlin 2D/3D、无专利风险的 OpenSimplex2 风格 2D/3D（等边三角单形晶格 + BCC 双简单立方晶格）、Value 2D、Worley 细胞噪声（`F1`、`F2`、`F2MinusF1`），以及 FBM、Ridged、Billow 与 Domain Warp。
- **零分配批量填充与 SIMD 核**：`FillPerlin2D`、`FillSimplex2D`、`FillWorley2D`、`FillFbm2D` 直接向任意 `MutSeq[F64]`（`List[F64]`、`MutListView[F64]`、`Array[F64, N]` 等）写入行主序场数据，并带防溢出边界检查且全程零 `unsafe`。模块化 `core.simd`（`F64x2` / `F64x4`）内核位于 `src/simd_*.lin`（`0.1.6` 新增无除法单元游程与凸三角游程外提、代数折叠 2D Perlin 水平斜率、展开的 Worley `F1` 快速路径以及末倍频融合归一化）。

要求 [Lin](https://github.com/linlang-dev/lin) `>=0.22.0-rc.1`。

## 安装

```toml
[dependencies]
"lin-community/noise" = "0.1.6"
```

## 快速上手

```lin
import noise

fun Example() {
	let opt = noise.Noise2dOptions{
		seed: 1337u64
		freq: 0.02
		octaves: 4
		lacunarity: 2.0
		gain: 0.5
	}

	let p = noise.Perlin2D(12.5, -4.25, opt.seed)
	let p3 = noise.Perlin3D(1.0, 2.0, 3.0, opt.seed)
	let s = noise.Simplex2D(12.5, -4.25, opt.seed)
	let s3 = noise.Simplex3D(1.0, 2.0, 3.0, opt.seed)
	let v = noise.Value2D(12.5, -4.25, opt.seed)
	let w = noise.Worley2D(12.5, -4.25, opt.seed, .F2MinusF1)

	let fbm = noise.Fbm2D(120.0, 45.0, opt)
	let ridged = noise.Ridged2D(120.0, 45.0, opt)
	let billow = noise.Billow2D(120.0, 45.0, opt)
	let warped = noise.Warp2D(120.0, 45.0, 20.0, opt)

	var field = List[F64].WithCapacity(64 * 64)
	var i: I64 = 0
	for i < 64 * 64 {
		field.Push(0.0)
		i += 1
	}
	noise.FillPerlin2D(var field, 64, 64, 0.0, 0.0, opt)
	noise.FillSimplex2D(var field, 64, 64, 0.0, 0.0, opt)
	noise.FillWorley2D(var field, 64, 64, 0.0, 0.0, opt, .F1)
	noise.FillFbm2D(var field, 64, 64, 0.0, 0.0, opt)
}
```

## 公开 API

### 类型与常量表

- `Noise2dOptions`：`{ seed: U64 = 1337u64; freq: F64 = 0.01; octaves: I64 = 4; lacunarity: F64 = 2.0; gain: F64 = 0.5 }`
- `WorleyMode`：`F1` | `F2` | `F2MinusF1`
- `.rodata` 梯度表（`const Slice[F64]`）：`GRAD2_X`、`GRAD2_Y`、`GRAD3_X`、`GRAD3_Y`、`GRAD3_Z`

### 标量采样（`@NoGC`）

| 函数 | 值域 | 说明 |
| :--- | :---: | :--- |
| `Perlin2D(x, y, seed)` | `[-1.0, 1.0]` | 五次平滑 2D 梯度噪声（8 方向单位梯度） |
| `Perlin3D(x, y, z, seed)` | `[-1.0, 1.0]` | 五次平滑 3D 梯度噪声（16 项立方体棱梯度表） |
| `Simplex2D(x, y, seed)` | `[-1.0, 1.0]` | OpenSimplex2 风格 2D 三角单形噪声（`r^2 = 0.5`） |
| `Simplex3D(x, y, z, seed)` | `[-1.0, 1.0]` | OpenSimplex2 风格 3D BCC 双简单立方晶格噪声 |
| `Value2D(x, y, seed)` | `[-1.0, 1.0]` | 五次平滑 2D 晶格值噪声 |
| `Worley2D(x, y, seed, mode)` | `[0.0, 1.0]` | 3×3 细胞欧氏距离（`F1`、`F2`、`F2MinusF1`） |
| `Fbm2D(x, y, opt)` | `[-1.0, 1.0]` | 归一化 Perlin 分形布朗运动 |
| `Ridged2D(x, y, opt)` | `[0.0, 1.0]` | 归一化山脊多分形（`(1 - |n|)^2`） |
| `Billow2D(x, y, opt)` | `[-1.0, 1.0]` | 归一化云朵噪声（`2*|n| - 1`） |
| `Warp2D(x, y, strength, opt)` | `[-1.0, 1.0]` | 域扭曲 FBM（`strength` 按世界坐标单位偏移） |

### 批量场填充（`where S: MutSeq[F64]`）

由于 Lin 使用 `trait MutSeq[T]` 而非 `MutSlice[T]`，批量填充接受任意可变序列（`List[F64]`、`MutListView[F64]`、`Array[F64, N]` 等）：

- `FillPerlin2D[S](var dst: S, w: I64, h: I64, x0: F64, y0: F64, opt: Noise2dOptions) where S: MutSeq[F64]`
- `FillSimplex2D[S](var dst: S, w: I64, h: I64, x0: F64, y0: F64, opt: Noise2dOptions) where S: MutSeq[F64]`
- `FillWorley2D[S](var dst: S, w: I64, h: I64, x0: F64, y0: F64, opt: Noise2dOptions, mode: WorleyMode) where S: MutSeq[F64]`
- `FillFbm2D[S](var dst: S, w: I64, h: I64, x0: F64, y0: F64, opt: Noise2dOptions) where S: MutSeq[F64]`

`FillPerlin2D`、`FillSimplex2D`、`FillWorley2D` 采样坐标为 `((x0 + col) * opt.freq, (y0 + row) * opt.freq)`；`FillFbm2D` 直接按 `(x0 + col, y0 + row)` 配合 `opt` 采样。当 `w <= 0`、`h <= 0` 或 `dst.Len() < w * h`（防溢出检查）时安全空操作，不会越界写入。

### 健壮性保证

- 非有限值（`NaN`、`±Inf`）或超大坐标（`|x| >= 1e15`）通过 IEEE-754 有序比较直接归零，避免 `NaN` 传播与 WASM32 浮点转整数 trap。
- `opt.octaves` 限制在 `[0, 32]`，`opt.lacunarity` 限制在 `[0.0, 16.0]`，`opt.gain` 限制在 `[0.0, 4.0]`；非有限 `freq` 或 `strength` 返回 `0.0`。

## 性能基线（Performance Baselines）

Apple M6（`arm64`，`Lin 0.22.0-rc.1 --opt speed`，100% 纯 Lin、零 `unsafe`、零堆分配）：

| 场景（`freq = 0.02`） | v0.1.5 | v0.1.6 | 加速比 | 吞吐 | 参考（`clang -O3` C） |
| :--- | ---: | ---: | :---: | :---: | ---: |
| `FillWorley2D`（`F1`，256×256） | `1539.1 us` | **`261.0 us`** | **5.90×** | `2.01 GB/s` | — |
| `FillPerlin2D`（512×512） | `3269.4 us` | **`980.6 us`** | **3.33×** | `2.14 GB/s` | `700.4 us` |
| `FillSimplex2D`（512×512） | `9672.6 us` | **`3140.8 us`** | **3.08×** | `668 MB/s` | — |
| `FillWorley2D`（`F2MinusF1`，256×256） | `1414.9 us` | **`551.2 us`** | **2.57×** | `951 MB/s` | — |
| `FillFbm2D`（4 倍频，512×512） | `23828.8 us` | **`10182.5 us`** | **2.34×** | `206 MB/s` | — |

所有批量填充均以 `0 B / 0 allocs/op` 直接写入调用方 `MutSeq[F64]`，并在正、零、负频率下与标量参考误差严格小于 `1e-12`。

## 已知限制（Known Limitations）

- 仅提供 CPU 标量与 `core.simd` 批量采样，暂不包含 4D 噪声与 GPU Compute Shader。
- Worley 欧氏距离采用 `[0.0, 1.0]` 限幅输出，而非按 `sqrt(2)` / `sqrt(5)` 缩放。
- 分形族（`Fbm2D`、`Ridged2D`、`Billow2D`、`Warp2D`）固定以 `Perlin2D` 作为基底噪声。
- 批量填充接口采用 `where S: MutSeq[F64]` 替代 `MutSlice[F64]`。

## 许可证

Apache-2.0，详见 [LICENSE](LICENSE)。
