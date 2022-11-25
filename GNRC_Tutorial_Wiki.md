## Data Types

Data types are very important in GNU Radio Companion, and in the the *-decode projects. This section will give an overview of data types used in GNRC and *-decode.  If you want more info, you should look elsewhere for detailed documentation. 

Data types signify at least 3 important attributes of numbers used by computers:
* The the amount of bits used to store them (8, 16, 32, 64 etc. etc.)
* Whether or not they are _signed numbers_  (unsigned = only positive numbers, signed = positive and negative numbers)
* Whether they may contain _decimal points_  (no decimal point = only integer numbers,  has decimal point = integers and decimals)

GNRC has adopted a convenient convention of associating data types with "colors". You cannot connect blocks of different data types directly (with different color connectors).  Data type conversions must be done first, with special conversion blocks that take one data type in, and output the desired data type, these blocks have different input and output "colors":
![](https://raw.githubusercontent.com/tandersn/GNRC-Flowgraphs/main/z_images/GNRCwiki_short_to_float.png)


The data types in the *-decode suite and GNRC have overlap, but are not identical. Following are a list of common data types used and their GNRC name, GNRC block identifying color, associated file name extensions, numerical range, and example of where it might be used (this list is NOT all inclusive, and only contains data types commonly used in processing *-decode files):

***
### Unsigned 8 bit:
![](https://raw.githubusercontent.com/tandersn/GNRC-Flowgraphs/main/z_images/GNRCwiki_csource_char.PNG)

  * GNRC name: uchar
  * GNRC color: purple (see note 1 below)
  * Common raw file extensions: .u8 and .r8
  * Numerical range:  0 to 255
  * Where used: cx card 8 bit capture
  * Integer only
***
![](https://raw.githubusercontent.com/tandersn/GNRC-Flowgraphs/main/z_images/GNRCwiki_csource_char.PNG)
* Signed 8 bit:
  * GNRC name: char
  * GNRC color: purple (see note 1 below)
  * Common raw file extension: .s8
  * Numerical range: -128 to +127
  * Where used:  FL2K raw input file (fl2k_file2 forked by Vrunk11 can accept more data types)
  * Integer only
***
![](https://raw.githubusercontent.com/tandersn/GNRC-Flowgraphs/main/z_images/GNRCwiki_csource_u16.png)
* Unsigned 16 bit
  * GNRC name: **_NONE_**, GNRC does not natively support this data type, but there is a work-around (described later), sometimes referred to as ushort
  * GNRC color: NONE, not natively supported in GNRC (see note 2 below)
  * Common raw file extensions: .u16 and .tbc
  * Numerical range: 0 to 65,536
  * Where used: cx card 16 bit capture and .tbc files
  * Integer only
***
![](https://raw.githubusercontent.com/tandersn/GNRC-Flowgraphs/main/z_images/GNRCwiki_csource_short.png)
* Signed 16 bit
  * GNRC name: short
  * GNRC color: yellow
  * Common raw file extensions: .s16 (also .raw by DdD application, but other programs, like audacity and ffmpeg, do not explicitly make this association)
  * Numerical range: -32,768 to +32,767 
  * Where used: DdD raw capture
  * Integer only
***
![](https://raw.githubusercontent.com/tandersn/GNRC-Flowgraphs/main/z_images/GNRCwiki_csource_float.png)
* Float 32 bit
  * GNRC name: float (32 bit is implied, but 64 bit float does exist)
  * GNRC color: orange
  * Common raw file extensions: .rf
  * Numerical range:  "it's complicated..."  3.4e+38 to 3.4e+38  (see Note 3 below)
  * Where used: inside GNRC for processing, storing SDR file captures
  * Integers and Decimals
***
![](https://raw.githubusercontent.com/tandersn/GNRC-Flowgraphs/main/z_images/GNRCwiki_csource_complex.png)
* Complex Float 32 bit (which uses 2 

> Note 3: In a lot of contexts (like .WAV files) "float" usually represents -1.0000000 to + 1.0000000, and people often get used to that, and always think of float to only include that range. Float (float32) however, can actually have a much bigger range.  The range is big enough that it can contain all the values of the aforementioned data types. The nitty gritty details of float data types is outside the scope of this wiki, see: https://en.wikipedia.org/wiki/Single-precision_floating-point_format





