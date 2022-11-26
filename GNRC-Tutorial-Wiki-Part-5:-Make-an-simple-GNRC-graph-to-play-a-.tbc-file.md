## Hands On: Creating your own graph.

For an exercise (requires you have a .tbc file on your machine), let's create our own graph to play a .tbc file in the Video SDL sink. Simply follow the following steps in GNRC:

1. Select File --> New QT GUI
2. Double click the `samp_rate` variable block and enter `14318181` value field (this is NTSC, for PAL see the sample rate page).
3. As we found out earlier, a .tbc file is u16 data type, and GNRC does not natively support this data type. So we are going create a set of input blocks to get where we need to go (converting 2 bytes to their u16 value inside a float data type). For our input stage, add the following blocks using the "search" and "double click" in the right tree list (see blocks page):
  * File Source
  * Uchar To Float
  * Deinterleave
  * Multiply Const
  * Add
4. Double click the `File Source` block and set the following:
  * Use the file search button to select a .tbc file on your filesystem (see cvbs/ld/vhs decode on how to make one)
  * Output Type = "byte"
  * Repeat = "no"
5. Select the `Deinterleave` and press the "Down Arrow" key once to switch it to "float" data type.
6. Double click the `Multiply constant` block and set the following:
  * Value = 256
  * IO Type = float
7. Select the `add` block and press the "Down Aarrow" key once to switch it to "float" data type. 
8. Connect all the blocks as you see in this image:
![](https://raw.githubusercontent.com/tandersn/GNRC-Flowgraphs/main/z_images/GNRCwiki_u16conversion.png)
