先看看 $f(n)$。注意到原式里有个平方，考虑一堆边长为斐波那契数的正方形拼起来。不难发现原式等于下图大长方形的面积的数值，即为 $\operatorname{fib}(n)\operatorname{fib}(n+1)$。（~~图有点丑凑合着看吧~~）

![](https://cdn.luogu.com.cn/upload/image_hosting/xx2smnsn.png)

再看看题目要我们算的东西，先拆括号暴力计算一下：

原式 $=\sum_{i=1}^n \operatorname{fib}(i)f(i-2)+\operatorname{fib}^3(i)+\sum_{i=1}^n\operatorname{fib}^2(i)$

$=(\sum_{i=1}^n \operatorname{fib}(i)\operatorname{fib}(i-1)\operatorname{fib}(i-2)+\operatorname{fib}^3(i))+\operatorname{fib}(n)\operatorname{fib}(n+1)$

$=(\sum_{i=1}^n \operatorname{fib}(i)\operatorname{fib}(i-1)(\operatorname{fib}(i)-\operatorname{fib}(i-1))+\operatorname{fib}^3(i))+\operatorname{fib}(n)\operatorname{fib}(n+1)$

$=(\sum_{i=1}^n \operatorname{fib}^2(i)\operatorname{fib}(i-1)+\operatorname{fib}^3(i)-\operatorname{fib}^2(i-1)\operatorname{fib}(i))+\operatorname{fib}(n)\operatorname{fib}(n+1)$

$=(\sum_{i=1}^n \operatorname{fib}^2(i)\operatorname{fib}(i+1)-\operatorname{fib}^2(i-1)\operatorname{fib}(i))+\operatorname{fib}(n)\operatorname{fib}(n+1)$。

然后，sigma 后面一大坨东西裂项一下，最后得到原式的结果是 $\operatorname{fib}^2(n)\operatorname{fib}(n+1)+\operatorname{fib}(n)\operatorname{fib}(n+1)$。矩阵快速幂求解即可。
