代码 ： kdsdevl@s101:/u1/face_recognize/code

功能 ： 
          1. 给定人脸图片，提取人脸特征，并import进UBX
	  2. 对于给定的图片，识别图片中的人脸。

用法 ：
1. python3 fg.py -h
 ```
s101@code$ python3 fg.py -h
usage: fg.py [-h] [-f {standard,test}] [-n NAME] [-g GRAPH]

optional arguments:
  -h, --help            show this help message and exit
  -f {standard,test}, --flag {standard,test}
                        generate standard face featurue:'standard'; face
                        recognize : 'test'
  -n NAME, --name NAME  the person's name in the graph for generating standard
                        feature
  -g GRAPH, --graph GRAPH
                        the full the path of the graph

```
2. 提取特征，并import进UBX
```
s101@code$ python3 fg.py -f standard -n CalvinMiao -g ~/calvin/Calvin_1.jpg 
```
3. 人脸识别
```
s101@code$ python3 fg.py -f test -g ~/calvin/Calvin_2.jpg
```

小提示：
1. 图片中的人脸尽量是正面照，如果是侧面照，相对镜头的角度最好不要超过30度。
2. 运行人脸识别的时候，如果5秒没有从UBX（SDM/SDMpriv）取得结果，会有如下输出：
“The face recognization is failed!”
这个时候需要检查SDM/SDMpriv环境，可能需要Start或者换node，等等。