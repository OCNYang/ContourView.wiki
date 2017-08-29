![](http://obbu6r1mi.bkt.clouddn.com/github/contourview/Bezier01.gif)  
![](http://obbu6r1mi.bkt.clouddn.com/github/contourview/Bezier02.gif)  
![](http://obbu6r1mi.bkt.clouddn.com/github/contourview/Bezier03.gif)  

本库中轮廓的闭合曲线就是通过上述的方法来求得贝塞尔曲线的两个控制点。  
闭合的处理：把最后一个锚点作为第一个锚点的前一个坐标，又把第一个锚点作为最后一个锚点的后一个坐标，这样就形成了一个圆润的闭合曲线。  

示意图：  
![points](http://obbu6r1mi.bkt.clouddn.com/github/contourview/points.jpg)  

这就要求，在通过` setPoints() `设置锚点坐标时，给出的锚点要是有序的，同时注意首尾锚点的坐标。  
