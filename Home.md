Welcome to the **MexCUDA_ArrayFire** wiki !

Dear Community, 

As the name suggests, this project creates a [MATLAB](http://www.mathworks.com/products/matlab/) mex file that has CUDA runtime and uses [ArrayFire](http://arrayfire.com/) to do Mandelbrot set computations. 

My interest began with reading the [Mandelbrot set article](http://www.mathworks.com/help/distcomp/examples/illustrating-three-approaches-to-gpu-computing-the-mandelbrot-set.html). I came across the [ArrayFire](http://arrayfire.com/) library on [NVIDIA forums](https://developer.nvidia.com/gpu-accelerated-libraries). I decided to take a new approach to the [Mandelbrot set article](http://www.mathworks.com/help/distcomp/examples/illustrating-three-approaches-to-gpu-computing-the-mandelbrot-set.html) by using ArrayFire code so that I can compare with rest of the three approaches. But the usage wasn't that straightforward.  

After getting help to setup Arrayfire libraries, on [arrayfire google groups](https://groups.google.com/forum/#!topic/arrayfire-users/hujufLlli6Y) in a Visual Studio project, I was stuck since MATLAB doesn't have an official document to setup MEX CUDA files using VS. Hence I went to [Stack Overflow](http://stackoverflow.com/questions/30408286/compiling-cuda-mex-files-using-visual-studio-2013-ide), to get help for the setup. Armed with these helps I tried to make a Mex file that has CUDA and ArrayFire to compute the mandelbrot set. 

The following is the simple MATLAB code include in folder [TestNVIDIA](https://github.com/syedalamabbas/MexCUDA_ArrayFire/tree/master/TestNVIDIA) with [GPU_4_Mandelbrot.m](https://github.com/syedalamabbas/MexCUDA_ArrayFire/blob/master/TestNVIDIA/GPU_4_Mandelbrot.m) that uses the generated file [MEXMandelbrotCUDAArrayFire.mexw64](https://github.com/syedalamabbas/MexCUDA_ArrayFire/blob/master/x64/Release/MEXMandelbrotCUDAArrayFire.mexw64) of the Visual Studio project:

`addpath('D:\GitHub\MexCUDA_ArrayFire\x64\Release')`

`t = tic();`

`x = gpuArray.linspace( xlim(1), xlim(2), gridSize );`

`y = gpuArray.linspace( ylim(1), ylim(2), gridSize );`

`[xGrid,] = meshgrid( x, y );`

`count = ones( size(xGrid), 'gpuArray' );`

`Outcount = MEXMandelbrotCUDAArrayFire(x,y, count,maxIterations, gridSize);`

`% count = gather( count ); % Fetch the data back from the GPU`

`gpuArrayFireTime = toc( t );  `

`figure, `

`fig = gcf;   `

`fig.Position = [200 200 600 600]; `

`imagesc( x, y, Outcount' ) `

`axis image `

`colormap( [jet();flipud( jet() );0 0 0] );`

`title( sprintf( '%1.3fsecs (With ArrayFire GPU Accelerated Library) = %1.1fx faster', ...`
    `gpuArrayFireTime, cpuTime/gpuArrayFireTime ) );`

Finally I was able to achieve that integration of ArrayFire GPU library to work in MATLAB enviornment. Attached are the pictures of Mandelbrot set computation using 5 approaches and the execution time on my machine:
 
1. Using CPU (see [ExecutionCPU.pdf](https://github.com/syedalamabbas/MexCUDA_ArrayFire/blob/master/ExecutionCPU.pdf))

2. Using GPU Naive (see [ExecutionGPUNaive.pdf] (https://github.com/syedalamabbas/MexCUDA_ArrayFire/blob/master/ExecutionGPUNaive.pdf)) 

3. Using GPU with arrayfun (see [ExecutionGPUArrayfun.pdf] 
(https://github.com/syedalamabbas/MexCUDA_ArrayFire/blob/master/ExecutionGPUArrayfun.pdf) )

4. Using ArrayFire CUDA (see [ExecutionGPUArrayFireLib.pdf]
(https://github.com/syedalamabbas/MexCUDA_ArrayFire/blob/master/ExecutionGPUArrayFireLib.pdf))

5. Using direct CUDA kernel as described in the original [article] (http://www.mathworks.com/help/distcomp/examples/illustrating-three-approaches-to-gpu-computing-the-mandelbrot-set.html) (see [ExecutionGPU_CUDAkernel.pdf ](https://github.com/syedalamabbas/MexCUDA_ArrayFire/blob/master/ExecutionGPU_CUDAkernel.pdf )).

Although currently ArrayFire code doesn't outperforms the direct CUDA kernel program, I plan to find out how to optimize it, but for now this is a complete set, it will suffice the need for anyone starting out. All this took weeks to finally piece together everything and produce a working program. So I decided to open this up and now anyone in the community interested in it can easily use it. 

**Enjoy !!!**
 