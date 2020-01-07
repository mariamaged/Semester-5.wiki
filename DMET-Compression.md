# Lecture 7 -  Compression
## Image Compression
 > In order to display the image or manipulate it, it would have to be represented in this form, but when we only wish to record the values of its pixels, for storage or transmission over a network, we can use a much more compact data representation.
 - **Run-length encoding:** the simple technique of replacing a run of consecutive pixels of the same colour by a single copy of the colour value and a count of the number of pixels in the run.
    - Its effectiveness depends on the image that is being compressed.
    - It is always possible to decompress the run-length encoded data and retrieve an exact copy of the original data as it was before compression.
 - Instead of storing the value of each pixel explicitly, we could instead store a `value`, followed by a `count` to indicate the number of `consecutive pixels of that value`.
 - For example, the first row consists of `128` gray-scale pixels all of the same color.
   - Instead of using 128 bytes to store that row, we could just use two.
   - One to store the value corresponding to that colour.
   - Another to record the number of occurrences.\
   &nbsp;
 -  It is a general property of any compression scheme that there will be some data for which the `compressed` version is actually larger than the `uncompressed`.
 - This must be so: if we had an algorithm that could always achieve some compression, no matter what input data it was given, it would be possible to apply it to its own output to achieve extra compression, and then to the new output and so on, arbitrarily many times, so that any data could be compressed down to a `single byte`.\
&nbsp;
#### Lossy Compression
 - Discarding some information during the compression process.
 - Once discarded, some information can never be retrieved.
 - When data that has been lossily compressed is decompressed, the result is only an approximation to the original data.\
 &nbsp;
 - Lossy compression is well suited to data, such as images and sound, that originates in analogue form, since its digital representation is an approximation anyway.
 - Clever design of compression algorithms can ensure that only data that is insignificant to perception of the image or sound is discarded, so that substantial savings in storage can be achieved with little or no perceived loss in quality.
 - However, because information is lost during every compression/decompression cycle, if data is repeatedly compressed, decompressed and then compressed again, its quality will progressively deteriorate.\
 &nbsp;
 ![enter image description here](https://lh3.googleusercontent.com/P2PKNLw8l324gk-cxaSxIiFXu61MV1QGTCXgu9bToyDUHGr5DiZN7k7ntDDVhMjfmPrE73NH4Be0)
 ### JPEG Compression
  - The most important lossy image compression technique.
  - JPEG stands for **Joint Photographic Experts Group**: it is best suited for to photographs and similar images which are characterized by **`fine detail`** and **`continuous tones`** - the same characteristics as bitmapped images exhibit in general.\
 &nbsp;
  - We considered the brightness or colour values of an image as a signal, which could be composed to its constituent frequencies.
  - One way of envisaging this is to forget that the pixel values stored in an image denote colours, but merely consider them as the values of some variable `z`; each pixel gives a z value at its x and y coordinates, so the imagine defines a three-dimensional shape.\
 &nbsp;
  - JPEG compression works by actually transforming an image into its frequency components.
  - This is done, not by computing the Fourier Transform, but using a related operation called the `Discrete Cosine Transform`.
  - In computational terms, it takes an array of pixels and produces an array of coefficients, representing the amplitude of the frequency components in the image.\
 &nbsp;
  - Applying a DCT operation to an image of any size is *`computationally expensive`*, so it is only with widespread availability of **powerful processors** that it has been practical to perform this form of compression.
  - Even now, it remains impractical to apply DCT to an entire image at once. Instead, images are divided into **8 x 8 pixel squares**, each of which is transformed separately.\
&nbsp;
![enter image description here](https://lh3.googleusercontent.com/eyclmgIM-uROXEeTIv9XXVwfO7RiL7Ri3TtYmX6hM_Plf_Uaqruk2PwCjlY6c1DgVEJhhzjXraMw)\
&nbsp;
  - Transforming an image into the frequency domain does not, in itself, perform any compression.
  - It does, however, change the data into a form which can be compressed in a way that minimizes the perceptible effect of discarding information, because the frequency components are now explicitly separated.
  - This allows information about the high frequencies, which do not contribute much to the perceived quality of image, to be discarded. \
 &nbsp;
  - If, for example, the value produced by the DCT for each frequency could range from 0 to 255, the lower frequency coefficiants might be allowed to have any integer values within this range.
  - Slightly higher frequencies might only be allowed to take on values divisble by 4.
  - The highest values might only be allowed to have the value 0 or 128.
  - Putting this another way, the different frequencies are quantized to different numbers of levels, with higher levels being used for lower frequencies.\
&nbsp;
 - The quantization process reduces the space needed to store the image in two ways.
    - First, after quantization, many components will end up with zero coefficients.
    - Second, fewer bits will be used are needed to store the non-zero coefficients.
    - To take advantage of the redundancy which has thus been generated in the data representation, two lossless compression methods are applied to the array of quantized coefficients.
       - Zeros are run-length encoded using zig-zag sequence to maximize the length of runs.
       - Huffman coding is applied to the remaining values.\
  &nbsp;
  ![enter image description here](https://lh3.googleusercontent.com/MfoubiXlNaAJYS4KHkzbLPFrzYdQ0fAHOurGkuawOTEZlT8DVA_5fVwXJCHqbmR3TRJna-SL_5t0)
#### Lossless Compression
![enter image description here](https://lh3.googleusercontent.com/oWe25jH8KDcPyUI3D0-kldSmy_9cX8Ls5-5Rel2HzcVYpkC8iq3cPEI9UyhgxjtuhNyeeh85rrn-)
 - It is the only sort of compression that can be applied to certain sorts, such as `binary executable programs`, `spreadsheet data`, or `text`, since `corruption` of `even one bit` of such data may `invalidate` it.

## Video Compression
 - We will usually prepare `video material` using a `software codec`, to form a form of compression that is more suited to the `capabilities of hardware` that is likely to be `used by consumers`.
 - Typically, our video will need to be compressed twice:
   -  First during capture.
   - Then again when it is prepared for distribution.
 - There are two ways in which this sequence of can be compressed: each individual image can be compressed in isolation, or sub-sequences of frames can be compressed by only storing the differences between them.
 - These two techniques are called **spatial compression** and **temporal compression** respectively.
 - Although the more accurate terms **intra-frame** and **inter-frame** are also used, especially in the context of MPEG.
 - Naturally, spatial and temporal compression can be used together.

### Motion JPEG and DV
 - At present, the most popular approach to compressing analogue video during capture is to apply `JPEG compression to each frame`, with no `temporal compression`.
 - JPEG compression is applied to the `three components of a colour image` separately, and works the same way `irrespective of the colour space`.
 - Analogue video data is usually stored using <a href="https://www.codecogs.com/eqnedit.php?latex=Y'C_{B}C_{R}" target="_blank"><img src="https://latex.codecogs.com/gif.latex?Y'C_{B}C_{R}" title="Y'C_{B}C_{R}" /></a> colour, with chrominance sub-sampling, as we have seen; JPEG compression can be applied directly to this data, taking advantage of the compression already achieved by this sub-sampling.
#### MPEG Video
> **MPEG** stands for `Motion Picture Experts Group`.
 - ***MPEG-2 standard*** -->`Studio equipment`, `digital broadcast TV` and `DVD`.
    - MPEG-2 was designed as a family standards, organized into different profiles and levels. 
    - Each profile defines a subset of features of the MPEG-2 data stream.
 - ***MPEG-1 standard*** --> doesn't actually define a compression algorithm: it defines a `data stream syntax` and a `decompressor`, allowing manufacturers to develop different compressors, thereby leaving scope for 'competetive advantage'.
   - MPEG compressors does not attempt to identify objects in a scene.
   - Instead, they divide each frame into 16 x 16 pixels known as **macroblocks**, and attempt to predict the whereabouts of the corresponding macroblock in the next frame.
   - No high-powered artificial intelligence is used in this prediction: all possible displacement within a limited range are tried, and the best match is chosen.
   - The difference frame is then constructed by subtracting each macroblock from its predicted counterpart, which should result in fewer non-zero pixels, and a smaller difference frame after spatial compression.
   - The price to be paid is that, in addition to difference frame, we now have to keep the motion vectors describing the predicted displacement of macroblocks between frames.\
 &nbsp;
 - Temporal compression has to start somewhere.
 - MPEG key frames are called ***I-pictures/ intra pictures***.
 - These frames are purely spatially compressed.
 - Difference frames that use previous frames are called ***P-pictures/ predicative pictures***.
 - P-pictures can be based on an earlier ***I-picture*** or ***P-picture***. 
 - B-pictures are biredirectionally predicative pictures.\
&nbsp;
 - A video clip can be encoded in compressed form as a sequence of I-, P-, B- pictures.
 - It is not a requirement that this sequence be regular, but encoders typically use a repeating sequence, known as **Group of Pictures (GOP)**, which always begins with an I-picture.  \
&nbsp;
![enter image description here](https://lh3.googleusercontent.com/jW1r9-u6kq0QiENt1J3pRb7Em-REYqXw51GHSSY5psVB15BqOVYe_rqQf7g9taxcmsKFWhGGAygY)
 - Published measurements indicate that, typically, P-pictures compress three times as much as I-pictures, and B-pictures one and a half times as much as P-pictures. 