# DSP & Image Processing | C and OpenMP

A comparison of serial and parallel implementations of signal and image processing algorithms in C using OpenMP.

The aim is to understand how input size and computational cost affect execution time, and when the benefit of parallelisation outweighs its overhead.

## Algorithms

| Algorithm | Domain | Operation |
|---|---|---|
| Sobel Filter | Image Processing | Gradient-based edge detection |
| FIR Low-Pass Filter | Signal Processing | Discrete convolution |
| Moving Average Filter | Signal Processing | Sliding-window averaging |

## Experimental Setup

- **Hardware:** Intel® Core™ i9 (14 cores, 20 logical processors)
- **Compiler:** GCC (`-O3 -fopenmp`)
- **Timing:** `omp_get_wtime()`, averaged over three runs
- **Threads:** Default OpenMP configuration
- **MATLAB:** Signal generation, FIR filter design and result visualisation

## Results

### 1. Sobel Edge Detection

<img width="800" alt="Sobel filter results" src="https://github.com/user-attachments/assets/c9817bd9-da0d-46e0-a92b-203ad885a6fa" />

The Sobel filter calculates horizontal and vertical gradients using neighbouring pixels. Since each output pixel can be calculated independently, the workload can be distributed across multiple threads.

For small images (512 × 512), serial execution is faster. The time saved by distributing the computation is not enough to compensate for parallelisation overhead. At 4K resolution, OpenMP reduces execution time from 23.52 ms to 8.86 ms.

Increasing the image size from approximately 1 to 8.3 megapixels produces little additional speedup (2.6× to 2.7×). Although more processing time is saved, the relative improvement remains nearly constant.

### 2. FIR Low-Pass Filtering

<img width="800" alt="FIR low-pass filter results" src="https://github.com/user-attachments/assets/c25f85d2-47cf-4e8c-8f6f-d6ff20d7ddf9" />

Each FIR output sample requires a series of multiply-accumulate operations. The computational cost therefore depends on both the signal length and the number of filter coefficients.

At 48,000 IQ pairs, serial execution is slightly faster. When the signal length increases to 144,000 IQ pairs, OpenMP achieves a 3.16× speedup.

FIR achieves the highest measured speedup among the tested algorithms (3.21×). However, a further 67% increase in signal length provides little additional speedup. This shows that increasing the workload does not necessarily increase the relative performance gain.

Both implementations produce visually similar outputs, retaining the low-frequency component while suppressing the high-frequency component.

### 3. Moving Average Filtering

<img width="800" alt="Moving average filter results" src="https://github.com/user-attachments/assets/98f2f889-c268-4c9e-ad4e-285d334b19d5" />

The moving average filter smooths the input signal by averaging samples within a sliding window.

The cost of parallel execution is particularly noticeable for small inputs. At 48,000 IQ pairs, OpenMP takes 14 ms compared with 5.36 ms for serial C.

Unlike FIR filtering, the speedup continues to increase across the tested input sizes, reaching 2.5× at 240,000 IQ pairs.

Although both filters process the same number of samples, FIR consistently achieves a higher speedup. One possible reason is the difference in computational cost per output sample, which affects how much processing time can be saved through parallelisation.

## Discussion

Speedup is calculated as:

$$
S = \frac{T_{\text{serial}}}{T_{\text{parallel}}}
$$

| Algorithm | Small Workload | Medium Workload | Large Workload |
|---|---:|---:|---:|
| Sobel | 0.60× | 2.60× | 2.70× |
| FIR | 0.84× | 3.16× | 3.21× |
| Moving Average | 0.40× | 1.40× | 2.50× |

Three main observations can be drawn from the results:

- All three algorithms are slower with OpenMP for small workloads. Using more processing resources does not always reduce execution time.
- FIR and moving average achieve different speedups at identical signal lengths. Input size alone is therefore not enough to determine the benefit of parallelisation.
- FIR and Sobel show little additional speedup beyond medium workloads, while moving average continues to benefit from larger inputs over the tested range.

Another observation is that OpenMP execution time does not always increase with input size. Further measurements are needed to determine whether this is related to thread management, CPU scheduling, cache behaviour or measurement variability.

For latency-sensitive DSP applications, the choice between serial and parallel execution should consider both the computational cost of the algorithm and the overhead of parallelisation.

## Further Work

- Evaluate performance with different thread counts.
- Investigate the effect of filter length on speedup.
- Increase the number of benchmark runs and include warm-up iterations.
- Verify numerical agreement between serial and parallel outputs.
- Profile CPU and memory performance to identify bottlenecks.
