~~似乎真的是相对简单的套路题？~~

那个权值的意思就是序列中每一个逆序对较大数的乘积。

然后我们就有一个简单的暴力递推，设 $f_{n,m}$ 为长度为 $n$ 的有 $m$ 个逆序对的排列的权值和。我们枚举 $n$ 的位置，如果它后面有 $i$ 个数就会多出 $i$ 个逆序对并让排列的权值乘上 $n^i$，于是

$$f_{n,m}=\sum_{i=0}^{n-1}n^if_{n-1,m-i}$$

然后就有生成函数的形式了：

$$F_n(x)=\frac{1-(nx)^n}{1-nx}F_{n-1}(x),F_0(x)=1$$

注意到这是一个不好处理的连乘的形式，我们套路的 $\ln$  然后 $\exp$ 回去：

$$F_n(x)=\prod_{i=1}^n\frac{1-(ix)^i}{1-ix}=\exp\left(\sum_{i=1}^n\ln(1-i^ix^i)-\ln(1-ix)\right)$$

显然要把分子分母分开计算。

考虑分母，套路的将 $\ln$ 求导再积分即可直接得到每一项系数：

$$\sum_{i=1}^n-\int\frac{\mathrm d}{\mathrm dx}\ln(1-ix)\mathrm dx=\sum_{i=1}^n\int\frac{i}{1-ix}\mathrm dx=\sum_{i=1}^n i\int \sum_{j=0} i^{j}x^j=\sum_{j=1}\left(\sum_{i=1}^n i^{j}\right)\frac{x^{j}}{j}$$

难点在于如何得到自然数幂前缀和，这是一个经典问题。我们求它的 EGF：

$$\sum_{j=0}\left(\sum_{i=0}^n i^{j}\right)\frac{x^j}{j!}=\sum_{i=0}^ne^{ix}=\frac{1-e^{(n+1)x}}{1-e^x}$$

注意到上下两项常数项均为零，消去因子 $x$ 即可。一次求逆加一次乘法，$\Theta(k\log k)$。

使用与分母完全相同的方法可得到分子：

$$\sum_{i=1}^n\ln(1-(ix)^i)=-\sum_{i=1}^n \sum_{j=1} \frac{(ix)^{ij}}{j}$$

暴力计算每项系数即可 $\Theta(\min(n,k)\log k)$。

最后两个一加做一次 $\exp$ 就做完了。
