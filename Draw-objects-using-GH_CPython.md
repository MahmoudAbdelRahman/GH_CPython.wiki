### Super easy code: 
![image](https://user-images.githubusercontent.com/6969514/29499932-920fc2e8-861b-11e7-806e-c47ab247e234.png)
![image](https://user-images.githubusercontent.com/6969514/29499967-02d35be8-861c-11e7-9d0c-843cd7e95524.png)
```python 
# -*- coding: utf-8 -*-
""" 
Python Script
Created on  Monday August 21 2017 02:30:57 
@author:  Mahmoud AbdelRahman 

[name]Sample Plugin[/name]

[desc]
This is a sample plugin that draws
a single line in Grasshopper viewport
[/desc]

[message]SAMPLE PLUGIN
VER 0.0.1[/message]

ARGUMENTS:
----------
<inp> pointA : First point </inp>
<inp> pointB : Second point</inp>

RETURN:
----------
    <out> Line_: The output line </out>
"""
import Grasshopper as gh
Line_ = gh.addLine(pointA, pointB)
```