## DMET Lecture 2
### Digital Media
 - **Byte:** 8 bits.
 - **Word:** 2 bytes.
 - Memory sizes --> KB is 1024 bytes not 1000 bytes.
 - Memory sizes --> MB is 1024 KB not 1000 KB.

### Digitization
#### Sampling
 - Measuring the analog signals at `discrete intervals`.
 - We will assume that these intervals are equally spaced.
 - **Sampling rate:** the number of samples in a unit time.
 -  To reconstruct the `original signal` from the `digitized signal`, we need to sample at a rate that is high enough to capture the signal changes.\
 &nbsp;
![enter image description here](https://lh3.googleusercontent.com/1hCPk209lSewC8YbbUh_fjcLQKFM178RdrvzhViysbVNMPyWr6alT5FxK-f8FBvDKEOffEXC2BA6)


#### Quantization
 - Restricting the values to a fixed set of levels.
 - We will assume that these levels are equally spaced.\
 &nbsp;
![enter image description here](https://lh3.googleusercontent.com/fHBiUPeq5DtwvfF8ZdrYOsTXx95nREHogUFzjjccG2-X8gSzdywuxNmidxaRIDmG-y9r0sfYQm9j)

### Advantages of Digital Media over Analogue Media
 - If a signal is transmitted over a `wire` or stored on some `physical medium` such a `magnetic tape`, inevitably some random noise will be introduced, either because of interference from `stray magnetic fields`, or simply because of the unavoidable fluctuations in `thermal energy` of the transmission medium.
 - The changed signal is still `legitimate`, and thus it cannot be distinguished from the clean one.
 - Because digital systems can be described numerically, schemes to detect and correct errors on the basis of arithmetic properties of groups of bits can be devised and implemented.

### Reconstructing Methodoligies
#### Sample and Hold
 - The value of the sample is used for the entire extent between it and the next sample.
 - When such a signal is passed to an output device, such as `CRT display` or `loudspeaker`, for `display` or `playback`, the `lag` and `imperfections` inherent in the physical device will cause these discontinuities to be smoothed out, and the result actually approximates to the theoretical optimum quite well.\
 &nbsp;
 ![enter image description here](https://lh3.googleusercontent.com/YDElVqoRK1urktGg1I9Jv8LtyrzYdv_FsvOnmm0swRNtM4h09kIN2Hm0ZZRz9gQ_auaPYboJG02J)\
 &nbsp;
  - However, if the original samples were too far apart, any reconstruction is going to be inadequate, because there may be details in the analogue signal that, as it were, slipped between samples.
  - They are manifested as distortions and artefacts which are always undesirable.\
  &nbsp;
  ![enter image description here](https://lh3.googleusercontent.com/U0yCqnnOqOAdFznwzNwzh55cbVAXl2FS5MScXhvjvruKUgjLwmQfxNaPdGVaD1yq4NFphKMQRSxu)\
  &nbsp;
  
  ### Frequency Domain 
   - Any `periodic waveform` can be decomposed into a collection of `different frequency components`, each a pure sine wave.
   - **Temporal signals:** frequency is the number of times a periodic signal repeats in a unit time.
   - **Spatial signals:** frequency is the number of times a periodic signal repeats in a unit distance.\
&nbsp;
 - **Periodic square wave**
      - We start with a sine wave with frequency f and amplitude a.
      - We add a component sine wave with frequency 3f and amplitude a/3 to it.
      - We continue with 5f, 7f, 9f ,.. with amplitudes a/5,a/7,a/9 respectively,...infinitely till we reach the square wave.\
  &nbsp;
  ![enter image description here](https://lh3.googleusercontent.com/e25x77BbRpGqs5apirCAfl0d3EmNUJpkmI9M-GP5iPOS8oPboDcqTMEy5Fl88y4MN38VBt2BuciY)\
&nbsp;
 - The collection of frequencies and amplitudes is called ***frequency domain***.
 - It can be computed using a mathematical operation called ***fourier transform***.
 - It can be displayed in the form of a graph, where the `horizontal axis` represents `frequencies` and the `vertical axis` represents `amplitude`.
 - Where the frequency is equal to 0, the amplitude is called the ***DC component*** and can be considered as the average value of the signal.\
&nbsp;
![enter image description here](https://lh3.googleusercontent.com/0b0H3xQmc4TMX_t85bUAygKQLgc449sWAvPOEOrpumfV98Wi3BuU9Ny5NK58Yviq3Bt2zM_oGRfh)
 - `Higher frequency components` are associated with -->  abrupt transitions.
 - Operations, such as `sharpening` and `smoothing` an image, can be described and implemented in terms of `filters` that remove `certain frequencies`. 


## Sampling theorem
 - If the highest frequency component of a signal is at `fh`, then the signal can be properly reconstructed if it has been sampled at a rate `greater than` `2fh`.
 - This limiting value is called `Nyquist rate`.
 - **Undersampling:** some frequency components in the original signal will be converted into other frequencies when the signal is reconstructed.
    - **Aliasing** happens.
    - Sound --> distortion.
    - Images --> jagged edges, moire patterns.
    - moving pictures --> jerkiness of motion.


## Quantization Noise
- If we can only represent a limited number of different values, we will be unable to make fine distinctions among those that fall between.
- In a less regular image, the effect manifests itself as `posterization`, more formally known as `brightness contouring`, where coloured areas coalesce, somewhat like a cheaply printed poster.
- Quantization noise is clearly discernible when sound is sampled to 8 bits (256 levels), but not (except in the opinion of some audiophiles) at the 16 bits (65536 levels) used for audio CDs.