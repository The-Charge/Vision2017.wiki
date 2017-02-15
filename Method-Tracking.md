processSingleImage - *processes an image*
-------------------------------------------------------
initializes GripPipeline with [image](https://github.com/The-Charge/Vision2017/wiki/Variable-Tracking), [loHue](https://github.com/The-Charge/Vision2017/wiki/Variable-Tracking), [hiHue](https://github.com/The-Charge/Vision2017/wiki/Variable-Tracking), [loSat](https://github.com/The-Charge/Vision2017/wiki/Variable-Tracking), [hiSat](https://github.com/The-Charge/Vision2017/wiki/Variable-Tracking), [loLum](https://github.com/The-Charge/Vision2017/wiki/Variable-Tracking), [hiLum](https://github.com/The-Charge/Vision2017/wiki/Variable-Tracking), 

sets [ocvLineCount](https://github.com/The-Charge/Vision2017/wiki/Variable-Tracking) to correct value from [lines](https://github.com/The-Charge/Vision2017/wiki/Variable-Tracking)

calls [showImageInfo](https://github.com/The-Charge/Vision2017/wiki/Method-Tracking) with [image](https://github.com/The-Charge/Vision2017/wiki/Variable-Tracking)

instantiates and initializes [edgeID](https://github.com/The-Charge/Vision2017/wiki/Variable-Tracking)

instantiates and initializes [targetLines](https://github.com/The-Charge/Vision2017/wiki/Variable-Tracking)

calls [sortTargetLinesX](https://github.com/The-Charge/Vision2017/wiki/Method-Tracking) with [targetLines](https://github.com/The-Charge/Vision2017/wiki/Variable-Tracking)

calls [exportLineData](https://github.com/The-Charge/Vision2017/wiki/Method-Tracking) with [targetLines](https://github.com/The-Charge/Vision2017/wiki/Variable-Tracking)

calls [outputOverlayedLines](https://github.com/The-Charge/Vision2017/wiki/Method-Tracking) with [lines](https://github.com/The-Charge/Vision2017/wiki/Variable-Tracking), [targetLines](https://github.com/The-Charge/Vision2017/wiki/Variable-Tracking)

calls [groupVerticalLines](https://github.com/The-Charge/Vision2017/wiki/Method-Tracking)

calls [findLongestContinguousVLines](https://github.com/The-Charge/Vision2017/wiki/Method-Tracking) with edgeID, targetLines, nominalVerticalLineX, yMinVerticalLineSet, yMaxVerticalLineSet, xMinHorizontalLine, xMaxHorizontalLine, xMinHorizontalLineSet, xMaxHorizontalLineSet

calls [findLineFit](https://github.com/The-Charge/Vision2017/wiki/Method-Tracking) with [image](https://github.com/The-Charge/Vision2017/wiki/Variable-Tracking), [edgeID](https://github.com/The-Charge/Vision2017/wiki/Variable-Tracking), [targetLines](https://github.com/The-Charge/Vision2017/wiki/Variable-Tracking)

calls [saveLineData](https://github.com/The-Charge/Vision2017/wiki/Method-Tracking) with xAvgDiff, edgeID, targetLines, totalizedVerticalLen, nominalVerticalLineX, yMinVerticalLineSet, yMaxVerticalLineSet, xMinHorizontalLineSet, xMaxHorizontalLineSet

calls [printLineFit](https://github.com/The-Charge/Vision2017/wiki/Method-Tracking)

calls [calcAngOfIncR](https://github.com/The-Charge/Vision2017/wiki/Method-Tracking)

calls [calcTargetDistance](https://github.com/The-Charge/Vision2017/wiki/Method-Tracking)

calls [recordAnalysisResults](https://github.com/The-Charge/Vision2017/wiki/Method-Tracking)


showImageInfo - 
--------------------------------------------------------------------------------