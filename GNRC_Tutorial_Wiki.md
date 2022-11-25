##Data Types

Data types are very important in GNU Radio Companion, and in the the *-decode projects. This section will give an overview of data types used in GNRC and *-decode.  If you want more info, you should look elsewhere for detailed documentation. 

Data types signify 3 important attributes of numbers used by computers:
* The the amount of bits used to store them (8, 16, 32, etc. etc.)
* Whether or not they are _signed numbers_  (unsigned = only positive numbers, signed = positive and negative numbers)
* Whether they may contain _decimal points_  (no decimal point = only integer numbers,  has decimal point = integers and decimals)

The data types in the *-decode suite and GNRC have overlap, but are not identical. Following are a list of common data types used and their  GNRC name, associated file name extensions, numerical range, and example of where it might be used (this list is NOT all inclusive, and only contains data types commonly used in processing *-decode files):

* Unsigned 8 bit
  * GNRC name: uchar
  * Common file extensions: .u8 and .r8
  * Numerical range:  0 to 255
  * Where used: cx card 8 bit capture
* Signed 8 bit, char, .s8, -128 to +127,  FL2K raw input file 
* Unsigned 16 bit, .u16 and .tbc, ushort (note 1), 0 to 65,536, cx card 16 bit capture, .tbc file
* Signed 16 bit, short,  -32,768 to +32,767 


