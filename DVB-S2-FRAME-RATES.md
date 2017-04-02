### FRAME SIZE

DVB-S2 has two frame sizes, 16200 FEC bits and 64800 FEC Bits. These are the bits fed into the LDPC decoder and include the data, the outer BCH coding, and the inner LDPC coding. (FEC Bits are the bits that carry both the data being sent and the forward error correction code bits used to correct the data for the errors that occur during transmission)

### VCM

P4B is planning on using VCM (variable coding and modulation). This means that we can change both the modulation and coding on every frame. This allows lots of different stuff to be multiplexed onto the single downlink. HIgh performance stations can utilize higher order modulations and lighter coding to achieve greater data rates. Lower performance stations can operate using only the most robust codes. All stations receive and track a single carrier. 

### SYMBOL RATE

In DVB-S2 the symbol rate is always a constant. A symbol in DVB-S2 carries 2 to 5 bits. Receivers have to track the carrier frequency and locate and maintain the symbol alignment. This usually requires course acquisition of frequency, fine acquisition of frequency, and then the tracking of frequency and phase with every symbol. 
Once the receiver has acquired the symbol stream, it searches for a 90 symbol block called the PLHEADER. The PLHEADER contains a special start of frame pattern PLHEADER's SOF or start of frame pattern which gives it frame alignment. Continuous back to back frames are always transmitted. If there is nothing to send, a dummy frame is sent instead. The dummy frame consist only of pilot symbols. The dummy frame has it's own modcode so that the receiver will know how long it is. 

### PLHEADER

In addition to the SOF, the PLHEADER contains a PLSCODE that indicates the type of modulation and coding that is in the frame. This code also indicates whether the frame is normal or short and whether or not pilot symbols are present. Together, this information indicates the length of the frame in symbols. 

### IGNORED FRAMES

A receiver doesn't have to be able to demodulate and decode every frame. In fact, most users with smaller dishes will not be able to decode a 32APSK 9/10 FEC coded frame. Every receiver, however, has to be able to decode a QPSK rate 1/4 frame (to be useful) and every receiver has to be able to maintain frame alignment and decode every PLHEADER. 
 
### BANDWIDTH

Currently, the maximum bandwidth envisioned for the satellites is 10MHz with a maximum symbol rate of 8Mbaud. This compares with the standard commercial broadcast transponders which typically use 36MHz wide carries transmitting at 30Mbaud. Commercial transponders are normally allocated in 40MHz channels. There is at present no standard way of allocating Amateur Radio Service wideband channels (but we might want to start thinking about this).

### DEMODULATOR

The demodulator takes the incoming digitized ADC samples, applies various filtering, finds the frequency and symbol alignment, and demodulates the symbols to an IQ constellation. All of this is typically done using a fixed sampling rate and all digital processing. The recovered signal constellation for a symbol may have 4, 8, 16, or 32 points depending on the modcod. 
At the output of the demodulator proper, a "mapper" function translates a single constellation point to 2, 3, 4, or 6 bits, again depending on the modcod. These bits are described NOT by a one but zero. Rather, they are transformed to an LLR (discussed further in another article) that encodes the probability that each individual bit encoded in the symbol is a one or a zero. These LLR's are then fed to the FEC decoder. 

##Frame Organization

.....more to follow soon!







