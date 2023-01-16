Welcome to the cuda-std-par wiki!

### TODOs

Colab setup 
1. nvc++ version check

Profiler setup
1. nsys version check
2. Command to profile with options on
2.1 - --stats, --cuda-memory-usage=, --cuda-um-cpu-page-faults=, --cuda-um-gpu-page-faults=, --gpu-metrics-device=

Explain CUDA code (clean up a little bit) - 
1. naive implementation
2. Arithmetic intensity computation
3. Shared memory implementation
3.5 Arithmetic intensity compute second one and argue improvement
3.9 Bonus: Think about more algorithm optimisation
- how to reduce gpu shared memory usage  - code
- influence coalesced memory access patterns - using transposed B 
- play with block size to hit acute warp size (32) compatibility 

4. Profiler observe kernels launched and latter one’s  memcpy to shared memory duration and compare to naive one (nsys for first one (just observation) and Nsight compute (ncu cli) for the second comparison) - report numbers and observation with screenshots


1. std::sort a good example comparison that performs comparable to the native implementation on cpu/gpu

Workloads - std::transform/std::reduce/std::transform_reduce/<custom lambda not possible to do par>/

???<custom lambda not possible to do unseq>

Have a for loop implementation which will have data races so for_each with par policy should give errors but transform_reduce will work with par. How to know about transform reduce go look at inner product docs.

2. Reference links for std par
* Identify execution policies available.
* Differentiate (par vs seq), (par vs unseq). Identify which workload can speed up using which execution policies safely
* note - about deadlock and forward progress guarantees

3. 
-  recompile library with nvc++ flag -stdpar - makefile change
- Incorrect array data in stack copy by value or copy by reference not work (make correction), 
- copy by address array pointer from stack example warning (make correction).
- function pointer error - function object or lambda
- using sorted map iterator - replace with vector and std sort implementation
- issue with IO inside function object std::cout replace with printf
- any change needed with many cmath function calls inside function object?  None required for most but one - have a sqrt/sin function not from math but C++ lib and replace with math equivalent
- remove try catch block replace for CPU version with MACRO - this is a runtime issue cannot be caught by compiler

4. Write code for naive matmul cpu - hint use std::for_each/for-loop and std::inner_product/for-loop (what is the disadvantage with using for-loop — cannot vectorise)
4.0. Identify a way to loop over indices 
a. Use a vector with indices and loop over that
b. Calculate index from element address using reference operator
c. Use counting iterator of thrust library

4.1 Parallelise and optimise the algorithm on multicore CPU and observe speedup - done
4.2. compile with nvc++ and print info to verify execution on GPU
4.3 identify a simpler way to loop over indices in gpu code using counting iterators - done
4.3.5 For smaller matrix sizes at what point does GPU start to perform better than CPU? - N/A
4.4 initialise using simple for loop in main() - this has issues due to memcpy from DtoH - part 2 blog
4.5 even std::cout is hidden to check output but that too causes one dtoh copy as seen in profiler - do verification using macro compilation flag (if runtime flag using if else work?)
4.6 Pin the memory from malloc to device using cudaMalloc to see even further improvements in time.
4.7 Why does cudaMallocHost perform bad? Observe and reason from profile.
4.8 Can we mimic gpu kernel using std::par - idea is to use nested for_each but that does not support nested std::par so what is the closest we can get to is using std::unseq inside std::par but performance poor due to lesser parallelisation
4.9 In the nested GPU implementation above can you make sense of the difference in timings when you switch outer and inner loop - row and column for for_each  - reason for improvement? - write prefers column major - related to GPU warps - warp threads need to access contiguous elements - assign threads to columns is better
4.10 Can transposed  - row-major vs column-major reordering of A/B/C show any improvements - only C shows improvements since write is more time consuming - verify with experiments


