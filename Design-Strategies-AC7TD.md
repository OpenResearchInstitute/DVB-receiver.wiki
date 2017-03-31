## Towards a Reference Design
_from Jan Schiefer, ac7td, @jschiefer_

### Purpose
Jan is working on a reference design in order to better understand LDPC. 

> I am putting together a little toy LDPC decoder (without any regards to performance), to understand how it works.

This will be a big step forward in teaching LDPC, as easily-accessible implementations seem to be thin on the ground.

### Introduction 
These are some travel notes from the journey to understanding LDPC decoding. This is one of the more intimidating parts of the DVB-S2x standard (to me at least). It is also one of the more processing-intensive parts of the receiver, so the implementation is more challenging at the required performance point, and will  require more than just software. Probably, a realistic implementation on low-cost hardware will require some more advanced technologies, like implementations on GPU, FPGA or other special-purpose hardware.  

This raises a lot of questions: 

Could an LDPC decoder implemented on an FPGA? How many logic elements? Could the Parallella's [Epiphany III](http://www.adapteva.com/epiphanyiii/) co-processor do it? Or how about the 2 [PRUs (Programmable Real-Time Units)](http://processors.wiki.ti.com/index.php/PRU-ICSS) you find on a BeagleBone Black, might they be sufficient? Do you need floating point arithmetic to do this? How do you answer these questions? Where 
do you even start? 
 
I have decided to start by implementing a "thin slice" of the simplest possible decoder I can think of, and then build on that. How simple? Very simple: 
 
1. Get a single frame of test data created by the [gnuradio DVB-S2x LDPC encoder](https://github.com/gnuradio/gnuradio/blob/master/gr-dtv/lib/dvb/dvb_ldpc_bb_impl.cc) 
2. For the MODCOD used in this data frame, find the relevant parts of the standard and implement those parts, nothing else. 
3. Implement a first simple decoder that decodes this one frame. As there are no bit errors, the assumption is that this should require only a single iteration. 
4. Play with introducing errors and see how many iterations it takes. 
5. Play with and understand different optimized algorithms as described in literature.
 
Here are some non-requirements: 
* Performance, memory consumption, throughput, latency – none of them matter 
* Yes, we have floating point, and we are not afraid to use it. 
* It's OK to throw this code away when it is done. In fact, that is the expectation. 
* Clarity of thought and implementation is paramount. I will use a mix of C and  F# (on .NET Core) on Linux for the initial prototype.  
 
So let's get started.  

[[images/qpskTestDataGen.psk]]

[to be continued]

