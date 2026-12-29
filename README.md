# noise

English | [简体中文](README.zh-CN.md)

Pure-Lin, zero-dependency, deterministic procedural noise library for games, terrain, textures, and simulations.

- **Zero IO / zero clock / zero FFI**: Never imports `std.net`, `std.fs`, `std.time`, or `std.ffi`, so it compiles cleanly across native, `wasm32`, and `js`.
- **Full 64-bit seed determinism**: Every scalar and batch function takes `seed: U64` and uses a SplitMix64-based lattice hash (non-periodic, zero heap allocation).
- **`@NoGC` hot kernels + `.rodata` tables**: All scalar noise functions are annotated `@NoGC`, and gradient tables use `.rodata` `const Slice` (`C3`).
- **2D & 3D noise suite**: Perlin 2D/3D, patent-free OpenSimplex2-style 2D/3D (triangular simplex + BCC dual simple-cubic lattice), Value 2D, Worley cellular noise (`F1`, `F2`, `F2MinusF1`), plus FBM, Ridged, Billow, and Domain Warp.
- **Zero-alloc batch fills + SIMD kernels**: `FillPerlin2D`, `FillSimplex2D`, `FillWorley2D`, and `FillFbm2D` write row-major fields directly into any `MutSeq[F64]` (`List[F64]`, `MutListView[F64]`, `Array[F64, N]`, etc.) with overflow-checked bounds guards. Modular SIMD kernels live in `src/simd_dispatch.lin`, `src/simd_perlin.lin`, `src/simd_simplex.lin`, `src/simd_worley.lin`, and `src/simd_fbm.lin` (`0.1.4` replaces SIMD FBM normalize division with a precomputed reciprocal multiply).

Requires [Lin](https://github.com/linlang-dev/lin) `>=0.22.0`.

## Installation

```toml
[dependencies]
"lin-community/noise" = "0.1.4"
```

## Quick Start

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

## Public API

### Types & Tables

- `Noise2dOptions`: `{ seed: U64 = 1337u64; freq: F64 = 0.01; octaves: I64 = 4; lacunarity: F64 = 2.0; gain: F64 = 0.5 }`
- `WorleyMode`: `F1` | `F2` | `F2MinusF1`
- `.rodata` gradient tables (`const Slice[F64]`): `GRAD2_X`, `GRAD2_Y`, `GRAD3_X`, `GRAD3_Y`, `GRAD3_Z`

### Scalar Samplers (`@NoGC`)

| Function | Output Range | Notes |
| :--- | :---: | :--- |
| `Perlin2D(x, y, seed)` | `[-1.0, 1.0]` | Quintic-faded 2D gradient noise with 8 unit gradients |
| `Perlin3D(x, y, z, seed)` | `[-1.0, 1.0]` | Quintic-faded 3D gradient noise with 16-entry cube-edge table |
| `Simplex2D(x, y, seed)` | `[-1.0, 1.0]` | OpenSimplex2-style 2D triangular simplex noise (`r^2 = 0.5`) |
| `Simplex3D(x, y, z, seed)` | `[-1.0, 1.0]` | OpenSimplex2-style 3D BCC dual simple-cubic lattice noise |
| `Value2D(x, y, seed)` | `[-1.0, 1.0]` | Quintic-faded 2D lattice value noise |
| `Worley2D(x, y, seed, mode)` | `[0.0, 1.0]` | 3×3 cellular Euclidean distance (`F1`, `F2`, `F2MinusF1`) |
| `Fbm2D(x, y, opt)` | `[-1.0, 1.0]` | Normalized Perlin-basis fractal Brownian motion |
| `Ridged2D(x, y, opt)` | `[0.0, 1.0]` | Normalized squared-ridge multifractal (`(1 - |n|)^2`) |
| `Billow2D(x, y, opt)` | `[-1.0, 1.0]` | Normalized billow noise (`2*|n| - 1`) |
| `Warp2D(x, y, strength, opt)` | `[-1.0, 1.0]` | Domain-warped FBM (`strength` displaces in world units) |

### Batch Field Fills (`where S: MutSeq[F64]`)

Because Lin uses `trait MutSeq[T]` rather than `MutSlice[T]`, batch fills accept any mutable sequence (`List[F64]`, `MutListView[F64]`, `Array[F64, N]`, etc.):

- `FillPerlin2D[S](var dst: S, w: I64, h: I64, x0: F64, y0: F64, opt: Noise2dOptions) where S: MutSeq[F64]`
- `FillSimplex2D[S](var dst: S, w: I64, h: I64, x0: F64, y0: F64, opt: Noise2dOptions) where S: MutSeq[F64]`
- `FillWorley2D[S](var dst: S, w: I64, h: I64, x0: F64, y0: F64, opt: Noise2dOptions, mode: WorleyMode) where S: MutSeq[F64]`
- `FillFbm2D[S](var dst: S, w: I64, h: I64, x0: F64, y0: F64, opt: Noise2dOptions) where S: MutSeq[F64]`

`FillPerlin2D`, `FillSimplex2D`, and `FillWorley2D` sample `((x0 + col) * opt.freq, (y0 + row) * opt.freq)`. `FillFbm2D` samples `(x0 + col, y0 + row)` with `opt`. All four are safe no-ops if `w <= 0`, `h <= 0`, or `dst.Len() < w * h` (overflow-checked).

### Robustness Guarantees

- Non-finite (`NaN`, `±Inf`) or huge coordinates (`|x| >= 1e15`) are sanitized to `0.0` via IEEE-754 ordered checks to avoid `NaN` propagation and WASM32 float-to-int traps.
- `opt.octaves` is clamped to `[0, 32]`; `opt.lacunarity` to `[0.0, 16.0]`; `opt.gain` to `[0.0, 4.0]`; non-finite `freq` or `strength` yields `0.0`.

## Performance Baselines

Historical scalar baseline measured with `lin bench . --samples 5 --time 200ms` on `lin 0.20.2` (`aarch64-macos`, `samples=5`, `warmup=50ms`, `time=200ms`), prior to the modular `core.simd` kernels (`0.1.3`) and FBM reciprocal-multiply optimization (`0.1.4`):

| Benchmark | Median | +/- | Mean | Throughput | B/op | allocs/op |
| :--- | ---: | ---: | ---: | ---: | ---: | ---: |
| `BenchPerlin2dFill512` | 70.6 ms | 15.8% | 70.1 ms | 28.3 MB/s | 0 B | 0 |
| `BenchSimplex2dFill512` | 75.5 ms | 18.5% | 80.2 ms | 26.5 MB/s | 0 B | 0 |
| `BenchWorley2dFill256` | 20.0 ms | 40.0% | 24.4 ms | 25.1 MB/s | 0 B | 0 |
| `BenchFbm4Octaves512` | 373.5 ms | 15.1% | 355.2 ms | 5.4 MB/s | 0 B | 0 |

Notes:
- After initial profiling, `Perlin2D` / `Perlin3D` / `Value2D` / `Worley2D` were updated to hoist per-row/per-corner lattice hash multiplications and replace `math.Clamp`/`math.IsFinite` in hot loops with inline IEEE-754 checks (`BenchPerlin2dFill512`: `122.4 ms → 70.6 ms`, `BenchWorley2dFill256`: `25.3 ms → 20.0 ms`, `BenchFbm4Octaves512`: `463.5 ms → 373.5 ms`).
- That historical `lin 0.20.2` baseline predated the `core.simd` batch kernels (`src/simd_*.lin`) and `0.1.4` reciprocal-multiply FBM normalization.

## Known Limitations

- CPU scalar and `core.simd` batch sampling only; no 4D noise or GPU compute shaders yet.
- Worley Euclidean distances are clamped to `[0.0, 1.0]` rather than scaled by `sqrt(2)` / `sqrt(5)`.
- Fractal helpers (`Fbm2D`, `Ridged2D`, `Billow2D`, `Warp2D`) use `Perlin2D` as the fixed basis noise.
- Batch fill APIs accept `where S: MutSeq[F64]` instead of `MutSlice[F64]`.

## License

Apache-2.0. See [LICENSE](LICENSE).
