FFT notes (RAW!):

Buffer needs to be a power of 2.
Make 2 arrays, one for real data, one for imaginary.  Zero out imaginary.

To do the FFT:  
`  FFT.Windowing(vReal, SAMPLE_SIZE, FFT_WIN_TYP_HAMMING, FFT_FORWARD);`  
`  FFT.Compute(vReal, vImag, SAMPLE_SIZE, FFT_FORWARD);`  
`  FFT.ComplexToMagnitude(vReal, vImag, SAMPLE_SIZE);`  

This will fill the vReal array with the magnitudes...but only first half is valid.  
That goes from 0 Hz to 1/2 your sample rate (go Nyquist!!!).

Here's a simple example:
* Sample rate of 1 KHz or 1000 times per second.  Means we're sampling every ms.
* Buffer Size = 64, making 32 bins.  It'll take 64 ms to fill that buffer.
* vReal will end up with 32 valid entries.  Those span from 1 to 500 Hz.  Each bin is 500/32 or 15.625 Hz wide.

Examples:
Using analogRead to collect samples:
* Sample at ~8 KHz.  Reproduce up to 4 KHz.  1 sample every 125 us.
* buffer size = 32.  Means it'll take about 4 ms to fill that buffer.
* vreal gets 16 valid entries...going from 1 to 4 KHz.  That's 4000/16 or 250 Hz per bin.



  


