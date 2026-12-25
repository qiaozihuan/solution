# 题解：『STA - R10』介电常数
## A+B 问题
对于 $\forall x\in [-1,1]$，存在以下恒等式：
$$1+x=2\cos^2(\frac 1 2\arccos x)$$
$$1-x=2\sin^2(\frac 1 2\arccos x)$$
令：
$$x=[2\cos^2(\frac 1 2\arccos a)][2\cos^2(\frac 1 2\arccos b)]$$
$$y=2\cos^2(\frac 1 2\arccos ab)$$
则：
$$x=(1+a)(1+b)$$
$$y=1+ab$$
这样得到
$$a+b=x-y$$
用 $\cot(\arctan x)=\frac 1 x$ 表示 $\frac y x$：
$$z=y\cot(\arctan x)=\frac y x$$
且
$$1-z=2\sin^2(\frac 1 2\arccos z)$$
而
$$a+b=x-y=x-zx=x(1-z)$$
带入得到：
$$a+b=2x\sin^2(\frac 1 2\arccos(y\cot(\arctan x)))$$
共调用 $28$ 次计算结点。
## A*B 问题
设
$$x=\arcsin a,y=\arcsin b$$
则有：
$$\cos(x-y)-\cos(x+y)=2\sin x\sin y=2ab$$
所以
$$ab=\frac 1 2[\cos(x-y)-\cos(x+y)]$$
其中 
$$-y=\arcsin(-b)=\arcsin(cos(\arccos b+\pi))$$
$$−\cos(x+y)=\cos(x+y+\pi)$$
下面处理这个 $\frac 1 2$:  
由于 $a,b\in[0.09,0.1]$，所以 $ab\in[-1,1]$。  
令： 
$$\cos x=2ab$$
$$\cos y=\frac 1 4$$
则：
$$\cos(x+y)+\cos(x-y)=2\cos x\cos y=\frac 1 2\cos x=ab$$
$y$ 与 $-y$ 单独存常数即可，共调用 $21$ 次计算结点。  
以上三角函数与反三角函数运算均在题目条件下成立。
