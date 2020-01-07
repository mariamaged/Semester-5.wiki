
# Color
## Colour Spaces Based on Colour Differences
> For some purposes it is useful to separate the brightness information of an image from its color.

> By separating brightness and colour, it is possible to transmit a picture in such a way that the colour information is undetected by a black and white receiver, which can treat the brightness as a monochrome signal.

  - The basic of the RGB representation of colour is that light can always be broken down into three components.
  - What we consider as brightness - the extent to which a pixel appears to be lighter or darker  - is clearly related to the values of the red, green and blue components of the colour, since these tell us how much light of each primary colour is emitted.
  - `( R + G + B) /3` is not quite adequate, because it takes no account of the eye's differing sensitivity to the different primaries.
  - **Green** contributes far more to the perceived brightness of a colour than red, and blue hardly contributes hardly at all.
  - The quantity ***Y*** defined here, is called *luminance*.\
 &nbsp;
 ![enter image description here](https://lh3.googleusercontent.com/bkf224IW-DE-vXxzvRuLxi3f8x1zNWAYqam9yeuIWvuB8oJw5ihxUNdrW-41hy1l1OAbZdVLekBt)
  - You should be able to see that Red, Green, Blue can be reconstructed from luminance and any two of its primaries.
  - It is normal, though, to use some variant of a representation consisting of *Y* together with two *colour difference* values, usually *`B - Y`* and *`R- Y`*.
  - Digital television uses <a href="https://www.codecogs.com/eqnedit.php?latex=Y'C_{B}C_{R}" target="_blank"><img src="https://latex.codecogs.com/gif.latex?Y'C_{B}C_{R}" title="Y'C_{B}C_{R}" /></a>.