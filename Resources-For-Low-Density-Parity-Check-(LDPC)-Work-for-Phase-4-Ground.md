## LDPC Introductory Material

This is a fairly easy to understand description of the principals of LDPC codes and their decoding: http://circuit.ucsd.edu/~yhk/ece154c-spr15/ErrorCorrectionIII.pdf

## High Throughput Low Latency LDPC Decoding on GPU for SDR Systems

As far as real time is concerned it should be possible.
http://www.ece.rice.edu/~gw2/pdf/globalsip2013_ldpc_gpu.pdf

## FPGA implementations
An interesting bachelor's thesis on implementing a flexible LDPC decoder in VHDL. http://sigpromu.org/reports/Document833.pdf

## Square Root Kalman Filtering For High-Speed Data Received Over Fading Dispersive HF Channels

This is the algorithm I (G4GUO) have used successfully for channel equalization on HF, probably over kill for a satellite modem (warning contains some maths) https://www.dropbox.com/s/4jnjm1ret3ht465/kalman.pdf?dl=0

## Parity tables for Low Density Parity Check (LDPC) codes

An example of these tables can be found at the end of the file at the below link. 
The first byte of each element of the array is a length.

https://github.com/gnuradio/gnuradio/blob/master/gr-dtv/lib/dvb/dvb_ldpc_bb_impl.cc

## LDPC decoding algorithms

The basis for most LDPC decoding algorithms is the log-likelihood ratio 
sum-product algorithm (LLR-SPA), introduced by 
[Mackay and Neil in 1999](http://ieeexplore.ieee.org/document/748992/). 
While this algorithm achieves good performance in terms of appraching the 
Shannon limit, its implementation is rather complex, particularly for 
implementations in hardware.

Hence, finding modifications and simplifications for LLR-SPA that are cheaper
and more efficient to implement has been an area of active research for quite 
a while. All these modified algorithms attempt to strike a balance between
complexity of implementation and acceptable tradeoffs in decoding performance.
It is also important to note that regular and irregular LDPC codes require
different strategies. 

A key simplification was the Sum-Min Algorithm (SMA) proposed in 1999 by 
[Fossorier, Mihaljević and Imhai](http://ieeexplore.ieee.org/document/768759/). 
SMA is an approximation that comes with a loss in performance. This can be 
compensated by means of post-processing, which is particularly important
for irregular LDPC codes. [Lechner and Sayir](http://ieeexplore.ieee.org/document/5755868/),
as well as many others, have described some approaches to this post-processing.
A great summary can be found in [this article](https://www.researchgate.net/publication/254405862_Suboptimal_Components_How_to_Cook_well_with_Cheap_Ingredients).