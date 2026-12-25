容易发现选择的筷子固定时，答案即为数量为奇数的筷子种类数除以二。简单拆下贡献发现就是对每种筷子分别求当前筷子选奇数种的方案数之和。

于是有 $Ans=\frac{\sum\limits_{i=1}^m \sum\limits_{x \bmod 2 =1} C_{k_i}^xC_{s-k_i}^{2n-x}}{2}$。

注意到 $x\bmod 2=1$ 这个限制，考虑单位根反演。$[x\bmod2=1]=\frac{1-(-1)^x}{2}$。

于是 $Ans=\frac{\sum\limits_{i=1}^mC_s^{2n}-\sum\limits_x (-1)^xC_{k_i}^xC_{s-k_i}^{2n-x}}{4}$。

只需要快速计算 $\sum\limits_{i=1}^m\sum\limits_x (-1)^xC_{k_i}^xC_{s-k_i}^{2n-x}$ 即可。

不难注意到 $\sum\limits_x (-1)^xC_{k_i}^xC_{s-k_i}^{2n-x}=[z^{2n}](1-z)^{k_i}(1+z)^{s-k_i}$。

于是要算的变成：
$$[z^{2n}]\sum\limits_{i=1}^m(1-z)^{k_i}(1+z)^{s-k_i}\\=[z^{2n}]\sum\limits_{i=1}^m(\frac{1-z}{1+z})^{k_i}(1+z)^{s}\\=[z^{2n}](1+z)^s\sum\limits_{i=1}^m(\frac{2}{1+z}-1)^{k_i}\\=[z^{2n}](1+z)^s\sum\limits_{i=1}^m\sum\limits_{j=0}^{2n}C_{k_i}^j(-\frac{2}{1+z})^j(-1)^{k_i}\\=[z^{2n}]\sum\limits_{j=0}^{2n}(-2)^j(1+z)^{s-j}(\sum\limits_{i=1}^m(-1)^{k_i}C_{k_i}^j)\\=\sum\limits_{j=0}^{2n}(-2)^jC_{s-j}^{2n}(\sum\limits_{i=1}^m(-1)^{k_i}C_{k_i}^j)$$。

故只需要快速计算出 $b_j=\sum\limits_{i=1}^m(-1)^{k_i}C_{k_i}^j$ 即可，剩余部分是简单的。注意到 $j!b_j=\sum\limits_{i=1}^m(-1)^{-k_i}\frac{1}{(k_i-j)!}$，于是通过简单的平移就可以得到卷积的形式，就可以直接 NTT 了。

于是就做完了，总复杂度 $O(n\log n+m)$。
