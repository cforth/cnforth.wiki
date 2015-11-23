
## c_forth是什么？

c_forth是用C语言编写的FORTH系统。目前的c_forth支持:

1. 核心字;

2. 定义和使用扩展字;

3. if else then 控制语句（包含if then）;

4. for next 循环语句;

5. $字定义变量，!存入，@取出;

6. 从外部读取forth代码（Hack中...）。

## c_forth的历史
* 2011年(大概) c_forth的雏形出现在[Ear](https://github.com/earforth)的[《Forth系统入门手册》](https://github.com/cforth/myforth)，手册中有一章使用C语言阐述了FORTH系统的构成原理。

* 2012年 我在Ear的指点下，尝试用C语言编写Forth系统。但因为水平有限，只写出了不带扩展字和控制循环结构的一个模拟系统。

* 2015年11月 Ear发布了一个C语言编写的forth系统框架，我受他的启发在此基础上加上控制结构、循环语句、变量等。