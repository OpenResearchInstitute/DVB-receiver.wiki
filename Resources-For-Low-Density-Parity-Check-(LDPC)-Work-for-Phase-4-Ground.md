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
