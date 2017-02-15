This wiki keeps track of the variables in HelloOCV.java
--------------------------------------------------------------------------

image - Mat representing the input

camera - VideoCapture used to read from the camera to _image_

lines - Arraylist full of output from _gp_

edgeID - Array of three character strings that stores the relationships between the lines

targetLines - Array of all the lines in _lines_
---------------------------------------------------------------------

pxlWidth - Width of _image_

pxlHeight - Height of _image_

ocvLineCount - number of lines from original GripPipeline

[final] INCH_GAP_BETW - [6.25] distance between reflective targets

[final] INCH_TGT_WIDE - [2] Width of the reflective target

[final] INCH_TGT_HEIGHT - [5] Height of the reflective target

[final] INCH_GND_TO_TGT - [10.75] Distance from the ground to the bottom of the target

[final] HALF_FIELD_ANGLE - [34] Half of the angle of view for the camera in operation

halfFoView - Half of the field of view in inches

[final] TAN_HALF_FIELD_ANGLE - [calculated] Tangent of the half angle of field of view

[final] TARGET_WIDTH - [calculated] The width of the target in inches

dist2Target - Calculated distance to the target in inches


-------------------------------------------------------------------------------------------


gp - GripPipeline Object

loHue - [74]

hiHue - [96]

loSat - [45.86...]

hiSat - [140]

loLum - [80.26...]

hiLum - [163.62...]


-----------------------------------------------------------------


maxDiffX - (add explanation)


lastxAvg - (add explanation)


vLineSet - How many sets of vertical lines are observed


-----------------------------------------------------------------------

totalizedVerticalLen - containing total lengths of each line group

nominalVerticalLineX - containing average X values

*parallel arrays 

-----------------------------------------------------------------------

LastAdjVerticalLine - position of the preceding vertical line

firstAdjVerticalLine - position of the first line in the grouping



Instantiated in [processSingleImage](https://github.com/The-Charge/Vision2017/wiki/Method-Tracking) 
-----------------------------------------------------------------------------

totalizedVertica;

yMinVerticalLine - minimum y coordinate of the particular vertical line

yMaxVerticalLine - maximum y coordinate of the particular vertical line

yMinVerticalLineSet - minimum y coordinate of the particular vertical line set

yMaxVerticalLineSet - maximum y coordinate of the particular vertical line set

xMinVerticalLine - minimum y coordinate of the particular vertical line

xMaxVerticalLine - maximum y coordinate of the particular vertical line

xMinVerticalLineSet - minimum y coordinate of the particular vertical line set

xMaxVerticalLineSet - maximum y coordinate of the particular vertical line set


