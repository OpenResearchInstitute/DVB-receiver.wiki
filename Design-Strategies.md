## A GPU Coding Strategy
_from G4GUO_

Parallelism

DVB-S2, the standard we are implementing, has been designed for the substantial parallel processing powers of ASIC (Application Specific Integrated Circuits), FPGA (Field Programmable Gate Arrays), and GPUs (Graphical Processing Units).  In G4GUO's opinion, GPUs don't have as steep a learning curve as FPGAs, so this was the path he selected for research and development. 

Symbol tracking and root raised cosine filtering is best done in the FPGA on the LimeSDR. 

His initial thoughts were to re-write some of the LimeSDR code so he can alter the ADC sample rate in fractions of a symbol. Then use the host computer to calculate the timing error and send the correction to the Lime FPGA code. The Lime can also do fine frequency error correction using a complex mixer. The error can be calculated in the host from the phase change in the preamble sequence.

This assumes native C/C++/Cuda code would be written, and would not be implemented in GNU Radio. 

LDPC is highly parallel and optimized for RTL. The perfomance level for standard DVB-S2 is 30Msps minimum and some ASIC's support two 60Msps channels. Of course, we only need about 1/10 of that. The idea of using a GPU or DSP for this is intriguing and even if doesn't end up being the path for Phase 4 it may still be very useful in the future for Phase 5. It would also be extremely nice to have a working software implementation of any kind for verification, even if it is far from real time.

How you organize your code makes a lot of difference as to how fast it runs on a GPU. NVIDIA, the company that makes the GPU that G4GUO is using, has a set of profiling tools. We're assuming that one way to approach GPU development is to write a naive implementation and then use the profiler to optimize it. 

G4GUO says that 
> even making slight changes to the code seems to greatly effect the time it takes. The profiler is very good at telling you about memory access conflicts, cache usage, register usage, and uS per kernel call. In fact it tells you a huge amount of information about what the GPU is doing.

[9:30]  
Probably the next thing I will do is have a good read of the implementation guide.

[9:31]  
I may leave all the BB frame decoding to someone else and just concentrate on the modem parts.

[9:32]  
It will probably be useful to use Ron's GNURadio stuff to generate test files I can feed into my decoder at various points but that will be many months away.