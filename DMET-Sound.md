# Sound
## The Nature of Sound
> If a tuning fork is struck sharply on a hard surface, the tines will vibrate at a precise frequency.
 - All sounds are produced by the `conversion` of `energy` into `vibrations` in the `air` or some other `elastic medium`.
 -  A they move backwards and forwards, the air is `compressed` and `rarefied` in time with the vibrations.
 - `Interactions between adjacent air molecules` cause this ***periodic pressure fluctuation*** to be ***propagated*** as a ***wave***.
 - When the sound wave reaches the ear, it causes the eardrum to vibrate at the same frequency. 
 - The vibration is then transmitted through the mechanism of the inner ear, and converted into nerve impulses.\
&nbsp;
 - While the tines of a good tuning fork vibrate cleanly at a single frequency, most other sound sources vibrate in more complicated ways, giving rise to the rich variety of sounds and noises we are familiar with.
 - We refer to a sound's description in terms of the `relative amplitudes` of its `frequency components` as its `frequency spectrum`.
 - The human ear is generally considered to be able to detect frequencies in the range between 20 Hz and 20 kHz.
 - Sounds that extend over longer periods of time, such as speech or music, exhibit a constantly changing frequency spectrum.
 - We display the ***waveform*** of any sound by plotting its amplitude against time.

#### Figure 12.1
 - This is a short speech.
 - The main speaker repeats the phrase 'Feisty Teenager' twice.
 - Then a more distant voice responds.
 - You can clearly identify the syllables, and recognize that the same phrase is repeated, the second time faster and with more emphasis.\
&nbsp;
![enter image description here](https://lh3.googleusercontent.com/KcsIwWSlssH0yUN9dMYpQjxB5D63bxQA-b6VJhrf0i7DkfKK90H_LXrxDh9pmn3EXFaepEJrZN32)

#### Figure 12.5
 - Singing combines characteristics of speech and music.
 - The syllables of each word are easily identifiable, as is the rhythm, but the gaps between sung phrases are filled with the musical accompaniment.
 - It is impossible to deduce the lyrics.
 - Although voice prints are unique to each individual, we doubt whether an readers could identify the singer from this waveform.

![enter image description here](https://lh3.googleusercontent.com/ZyiwQEqAkC8Lot42Ak9vbQGEFigYCiyJis-nKePb8o5lvKLkYI7ZLQhYRrEnXpnfBAuYSju9-qHu)

#### Figure 12.7
 - There is constant background of surf and two distinct events.
 - The first is a wave breaking fairly close to the microphone.
 - While the second is the water splashing into a nearby rock pool and then receding through a gap in the rocks.

![enter image description here](https://lh3.googleusercontent.com/Thg6x1EY8lFYkMlgEVjCBGY5XXxbq_gP3gmdLRRVMQpzvGZWKfwWQbfYkZGI0xEfiA4ux_COn0bu)

## Digitizing Sound
> Since these operations are carried out in `electronic analogue` to `digital converters`, the sound information must be converted to an `electrical signal` before it can be digitized.

> This can be done by a `microphone` or other `transducer`, such as guitar pickup, just as it is for analogue recording or broadcasting.

### Sampling
- A ***sampling rate*** must be chosen that will preserve ***at least*** the full range of audible frequencies, if `high-fidelity reproduction` is desired.
- If the limit of hearing is taken to be 20 kHz, a minimum rate of 40 kHz is required by the Sampling theorem if aliasing is to be avoided.
- The sampling rate used for audio CDs is `44.1 kHz` - the precise figure being chosen by manufacturers to produce a desired playing time given the size of the medium.
  - According to legend, the time to play Karajan's recording of Beethoven's 9th symphony.
 - Because of the ubiquity of the audio CD, the same rate is commonly used by the `sound card` fitted to computers, to provide compatibility.\
 &nbsp;
 - Where a lower sound quality is `(1) acceptable`, or is `(2) demanded by limited bandwidth`, sub-multiples of 44.1 kHz are used: **22.05 kHz** is commonly used for audio destined for delivery over the internet, while **11.025 kHz** is sometimes used for speech.
 - Another important sampling rate is that used by *`DAT (digital audio tape) recorders`*, and also supported by the better sound cards.
   - Although these commonly offer a variety of sampling rates, 48 kHz is used when the best quality is desired.
   - **DAT** is a very suitable medium for live recording and low budget studio work, and is often used for capturing sound for multimedia. 

## Quantization
> The number of quantization levels for analogue to digital conversion in any medium is usually chosen to fit into convenient number of bits.
 - For sound, the most common choice of sample size is 16 bits, as used for CD audio, giving 65,536 quantization levels.
 - This is generally sufficient to eliminate `quantization noise`, if the signal is **dithered**.\
 &nbsp;
  - Smaller sample size (lower bit-depth, as we would use in the context of images) are sometimes needed to maintain` small file sizes and bit rates`.
  - The minimum acceptable is 8-bit sound, and even this has audible quantization noise, so it can be used for applications such as `voice communication`, where distortion can be tolerated.\
  &nbsp;
   - In the search for higher fidelity reproduction, as many as 24 bits are used to record audio samples, but this imposes considerable demands on the accuracy of ADC circuitry.

#### Quantization Noise
 - Quantization noise will be worst for signals of **small amplitude**.
 - In the extreme, when the amplitude is comparable to the difference between quantization levels, an analogue signal will be coarsely approximated by samples that jump between just a few quantized values.
 - The top waveform is a 16-bit sampled sine wave (a very good approximation).
 - The lower is the same waveform downsampled to 2 bits.\
&nbsp;
![enter image description here](https://lh3.googleusercontent.com/aWsxJJyOV0VkIYtMem3Nl0TgJUhcOGy9Kq_wQfDIZ-AOmUgtETywTFO48TKW8mWDmuq6DHSdlCaG)

#### Dithering
 - Before sampling, a `small amount of random noise` is added to the analogue signal.
 - The word `'dithering'` is used in the audio field to refer to this injection of noise.
 - The upper waveform is the original sine wave with added dither (we have used rather more noise than in normal, in order to show the effect more clearly).
 - The lower waveform is a sampled version of this dithered signal.
 - What has happened is that the presence of the noise has caused the samples to alternate rapidly between quantization levels, instead of jumping cleanly and abruptly from one to the next.
 - The sharp transitions have been softened.
 - The result to be paid for the resulting improvement in sound quality is the `additional random noise` that has been `introduced`.
 - This is, however, less intrusive than the quantization noise it has eliminated.\
&nbsp;
![enter image description here](https://lh3.googleusercontent.com/fy5xr0yvqJeccbUiBqjUKWaHKTeCDcZ3ODqnrQE6wAmcSFpSj70DzRBfyOFV7we9yMM3AMqvlb4X)

## Processing Sound
> Before recording, it is necessary to select a `sampling rate` and `sample size`.

 - Where the sound originates in analogue form, the choice will be determined by considerations of `(1) file size` and `(2) bandwidth`, which will depend on the `(3) final use to which the sound is to be put`, and the `(4) facilities available for sound processing`.
 - As a general rule, the highest possible sampling rate and sample size should be used, to minimize deterioration of the signal when it is processed.
 - If a compromise must be made, the effect on quality of reducing the sample size is more drastic than that of reducing the sampling rate.\
&nbsp;
 - The sampling rate is the number of samples generated each second.
 - If the rate is *r* Hz, and the the sample size is *s* bits, each second of digitized sound will occupy *rs*/8 bytes --> /1024 kbytes -> 1024 Mbytes.
 - Hence, for CD quality, <a href="https://www.codecogs.com/eqnedit.php?latex=r&space;=&space;44.1&space;*&space;10^3&space;Hz" target="_blank"><img src="https://latex.codecogs.com/gif.latex?r&space;=&space;44.1&space;*&space;10^3&space;Hz" title="r = 44.1 * 10^3 Hz" /></a> and <a href="https://www.codecogs.com/eqnedit.php?latex=s&space;=&space;16&space;$&space;bits&space;$" target="_blank"><img src="https://latex.codecogs.com/gif.latex?s&space;=&space;16&space;$&space;bits&space;$" title="s = 16 $ bits $" /></a>, so each second occupies `86 kbytes` and roughly `5 Mbytes` in one minute(In kHz, k represents 1000, following normal usage, but in kbytes, the k is 1024, in accordance with the conventions of computing).\
&nbsp;
 - Professional sound applications will record directly to disk, so that the possible length of recordings is limited only by the available disk space and any file size limitations built in by the operating system.
 - Many lower-level programs record to RAM, however, and subsequently carry out all their processing in memory.
 - While this is more efficient, it imposes severe restrictions on the length of sound that can be managed.\
&nbsp;
 - The most vexatious aspect of recording is getting the levels right. 
 - If the level of the incoming signal is too low, the resulting recording will be quiet, and more susceptible to noise.
 - If the level is too high, clipping will occur; that is, at some points, the amplitude of the incoming signal will exceed the maximum value that can be recorded.
 - The result is heard as a particularly unpleasant sort of distortion.
 - Ideally, a signal should be recorded at the highest possible level that avoids clipping.
 - Sound applications usually provide level meters, so that the levels can be monitored, with clipping alerts.

## Compression
 - The `complex` and `unpredictable` nature of sound waveforms make them makes them difficult to compress using `lossless methods`.
 - Huffman coding can be effective in cases where the the `amplitude` of sound mainly `falls below the maximum level` that can be represented in the same size being used.
    - In that case, the signal could have been represented in a ***smaller sample size***, and the Huffman algorithm, by assigning shorter codes to the values it does encounter, will effectively do this automatically.
 - This is a special case, though, and, in general, some form of lossy compression will be required.
 - Some compression of audio can be done by obtained by `run-length encoding samples` that fall below a `threshold` that can be considered `silence`.

## Perpetually Based Compression
 - The secret of effective lossy compression is to identify data that doesn't matter - in the sense of not affecting perception of the signal - and throw it away.
 - If an audio signal is digitized in a straightforward way, data corresponding to sounds that are inaudible may be included in the digitized version.\
 &nbsp;
 - This is because the signal records all the physical variations in air pressure that cause sound.
 - A very high or very low frequency sound must be much louder than a mid-range tone to be heard.\
&nbsp;
 - An algorithm must use a ***psycho-acoustical model*** - a mathematical description of the way the ear and brain perceive sounds.
 - In this case, what is needed is a description of the way the threshold of hearing varies with frequency.\
 &nbsp;
  - Loud tones can obscure softer tones that occur at the same time.
  - This is simply not a case of the loud tone 'drowning out' the softer one.
  - The effect is more complex and depends on the relative frequencies of the two tones.
  - **Masking:** can be conveniently described as the modification of the threshold of hearing curve in the region of loud tone.
  - As figure 12.3 shows, the threshold is raised in the neighborhood of the masking tone.
  - The raised portion, or ***masking curve*** is non-linear, and assymetrical, rising faster than it falls.
  - Any sound that falls within the masking curve will be inaudible, even though it raises above the unmodified threshold of hearing.
  - Thus, there is a additional opportunity to discard data. \
 &nbsp;
  - Practical implementations of pepertually based compression are the basis of MP3 compression.
  - MP3 is the standard used by MPEG-1 Layer 3 of audio compression.\
 &nbsp;
 ![enter image description here](https://lh3.googleusercontent.com/EWMK5yAB8vzjSbAeHZQ-vShqaNK19TUaWVGsI0XG-L9ZaSNAZNUOUIKfZEotmiSHZ6-TKm06L6Y5)\
 &nbsp;
 ![enter image description here](https://lh3.googleusercontent.com/zv_Llk1a5H5yk55dnOf6dkQVVv6_dYGHVMGAuntZwnuxZzxG-XecUT73az39QVH42UDlHg9sPAwx)