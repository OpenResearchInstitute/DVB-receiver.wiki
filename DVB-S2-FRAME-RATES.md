### FRAME SIZE

DVB-S2 has two frame sizes, 16200 FEC bits and 64800 FEC Bits. These are the bits fed into the LDPC decoder and include the data, the outer BCH coding, and the inner LDPC coding. 

### VCM

P4B is planning on using VCM (variable coding and modulation). This means that we can change both the modulation and coding on every frame. This allows lots of different stuff to be multiplexed onto the single downlink. 

### SYMBOL RATE

In DVB-S2 the symbol rate is always a constant. Receivers have to track the frequency and symbol alignment. This usually requires course acquisition, fine acquisition, and then tracking with every symbol. Once the receiver has acquired the symbol stream, it searches for the PLHEADER's SOF or start of frame pattern which gives it frame alignment. Continuous back to back frames are always transmitted. If there is nothing to send, a dummy frame is sent instead. The dummy frame consist only of pilot symbols. The dummy frame has it's own modcode so that the receiver will know how long it is. 

### PLHEADER

In addition to the SOF, the PLHEADER contains a PLSCODE that indicates the type of modulation and coding that is in the frame. This code also indicates whether the frame is normal or short and whether or not pilot symbols are present. Together, these provide the length of the frame in symbols. 

### IGNORED FRAMES

A receiver doesn't have to be able to demodulate and decode every frame. In fact, most users with smaller dishes will be unable to decode a 32APSK 9/10 FEC coded frame. Every receiver, however, has to be able to decode a QPSK rate 1/4 frame (to be useful) and every receiver has to be able to maintain frame alignment and decode every PLHEADER.
 
### BANDWIDTH

Currently, the maximum bandwidth is 10MHz with a maximum symbol rate of 8Mbaud. This compares with the standard commercial broadcast transponder of 36MHz and 30Mbaud. Commercial transponder are normally allocated in 40MHz channels. There is at present no standard way of allocating Amateur Radio Service wideband channels (but we should think about it).

### DEMODULATOR

The demodulator takes the incoming digitized ADC, applies various filtering, finds the frequency and symbol alignment, and demodulates the symbols to an IQ constellation. That constellation may have 4, 8, 16, or 32 points depending on the modcod. At the output of demodulator a "mapper" translates a single constellation point to 2, 3, or 4 bits, again depending on the modcod. These bit are described not by a one but zero but rather are transformed to an LLR (discussed further in another article) that encodes the probability that each individual bit is a one or a zero. These LLR's are then fed to the FEC decoder. 

.....more to follow soon!







