## python C扩展的作用和优点
* python某个常用模块或函数出现瓶颈的时候，使用扩展突破瓶颈
## 必备知识：
   * 预处理，编译，汇编，链接程序的区别 [https://blog.csdn.net/u011240016/article/details/53285575]()
   * 静态链接库与动态链接库 [https://blog.csdn.net/freestyle4568world/article/details/49817799]()
## 编写步掫
   * cython的安装 `pip install cython`
   * cython的语法教程: 
      * 1.[https://blog.csdn.net/gzlaiyonghao/article/details/4561611]()
      * 2.[http://gashero.iteye.com/blog/649516]()
   * 编写.pyx文件后可以使用`cython filename.pyx -o filename.c`生成.c编译文件
   * 编写setup.py文件 [https://www.cnblogs.com/maociping/p/6633948.html]()
   * 可以使用`python setup.py build`编译成.so动态链接文件，window是.pyd文件，
     setup的Extension('filename',sources=[source_file,],include_dirs=[numpy.get_include()])的源可以是.c或.pyx
     ,.pyx文件要用Cython.Build.cyhtonize(filename.pyx)包装
   * 做完这些就可以直接导入模块了