## FFMPEG

install ffmpeg

`apt-get install ffmpeg`

Split video in frames

`ffmpeg -i video.mp4 -r 10 frame%03d.jpg`


## Image Metadata

Install exif

`apt-get install exif`

Get image metadata

`exif P1000965.jpeg

EXIF tags in 'P1000965.jpeg' ('Intel' byte order):
--------------------+----------------------------------------------------------
Tag                 |Value
--------------------+----------------------------------------------------------
Manufacturer        |Panasonic
Model               |DMC-TS3
Orientation         |Top-left
X-Resolution        |180
Y-Resolution        |180
Resolution Unit     |Inch
Software            |Ver.1.1  
Date and Time       |2012:06:02 13:56:35
Artist              |
YCbCr Positioning   |Co-sited
PRINT Image Matching|208 bytes undefined data
Compression         |JPEG compression
Orientation         |Top-left
X-Resolution        |180
Y-Resolution        |180
Resolution Unit     |Inch
YCbCr Positioning   |Co-sited
Exposure Time       |1/1300 sec.
F-Number            |f/3,3
Exposure Program    |Landscape mode (for landscape photos with the background i
ISO Speed Ratings   |100
Exif Version        |Exif Version 2.3
Date and Time (Origi|2012:06:02 13:56:35
Date and Time (Digit|2012:06:02 13:56:35
Components Configura|Y Cb Cr -
Compressed Bits per | 4
Exposure Bias       |0,00 EV
Maximum Aperture Val|3,45 EV (f/3,3)
Metering Mode       |Pattern
Light Source        |Unknown
Flash               |Flash did not fire, compulsory flash mode
Focal Length        |4,9 mm
Maker Note          |10756 bytes undefined data
FlashPixVersion     |FlashPix Version 1.0
Color Space         |sRGB
Pixel X Dimension   |4000
Pixel Y Dimension   |3000
Sensing Method      |One-chip color area sensor
File Source         |DSC
Scene Type          |Directly photographed
Custom Rendered     |Normal process
Exposure Mode       |Auto exposure
White Balance       |Auto white balance
Digital Zoom Ratio  |0,0
Focal Length in 35mm|28
Scene Capture Type  |Standard
Gain Control        |Normal
Contrast            |Normal
Saturation          |Normal
Sharpness           |Normal
GPS Tag Version     |2.3.0.0
North or South Latit|N
Latitude            |43, 53, 33,46
East or West Longitu|W
Longitude           |103, 25, 33,03
Altitude Reference  |Sea level
Altitude            |1953
GPS Time (Atomic Clo|02:09:42,00
GPS Satellites      |4
GPS Receiver Status |A
GPS Measurement Mode|2
Measurement Precisio|0,9
GPS Image Direction |M
GPS Image Direction |315,00
Geodetic Survey Data|WGS-84   
Name of GPS Processi|14 bytes undefined data
Name of GPS Area    |264 bytes undefined data
GPS Date            |2012:06:02
Interoperability Ind|R98
Interoperability Ver|0100
--------------------+----------------------------------------------------------

`


