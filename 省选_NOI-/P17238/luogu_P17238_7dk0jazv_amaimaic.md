比较套路的推式子做法，但是最后一步没想到。

首先考虑转换：

$$\gcd(ij, k) = \gcd(i,k) \gcd(j, \frac{k}{\gcd(i, k)})$$

然后枚举这个 $\gcd(i,k) = g$，得到如下式子：

$$\sum\limits_{g|k}g(\sum\limits_{i=1}^n [\gcd(i, k) = g])(\sum\limits_{j=1}^n \gcd(j, \frac{k}{g}))$$

枚举 $k$ 和 $g$，式子分成了三个部分，其中后者可以看出一个关于 $\frac{k}{g}$ 的函数并简单反演预处理。

考虑中间的部分，也就是 $\sum\limits_{i=1}^n [\gcd(i, k) = g]$，如何快速计算：

变成：

$$\sum\limits_{i=1}^n [\gcd(i, k) = g] = \sum\limits_{i=1}^{\lfloor \frac{n}{g} \rfloor} [\gcd(i, \frac{k}{g}) = 1]$$

看成如下形式并变换：

$$f_m(k) = \sum\limits_{i=1}^{m} [\gcd(i, k) = 1] = \sum\limits_{d|k} \mu(d) \lfloor \frac{m}{d} \rfloor$$

这个看成对序列 $g_m(d) = \mu(d) \lfloor \frac{m}{d} \rfloor$ 的狄利克雷前缀和，由于 $m = \lfloor \frac{n}{g} \rfloor$，我们的序列长度和是调和级数的。

狄利克雷前缀和可以看成对质数集合做的高维前缀和进行维护，时间复杂度是素数倒数和级别，也就是 $\log \log n$。
