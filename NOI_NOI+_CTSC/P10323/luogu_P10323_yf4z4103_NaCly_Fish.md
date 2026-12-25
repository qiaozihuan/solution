首先我们考虑 $v_i$ 都已经固定的情况下，如何确定 $a,b$。  
由于 $\text{RSS}$ 必然非负，可以确定其必然存在一个最小值点（同时也是极值点）。即这一点上 $\text{RSS}$ 对 $a,b$ 的偏导数都为零，也就得到两个方程：

$$\sum_{i=1}^n(ad_i+b-v_i)d_i=0 \ , \ \sum_{i=1}^n(ad_i+b-v_i)=0$$
这是一个二元一次方程组，可以直接解出 $a,b$（其中 $\bar d$ 和 $\bar v$ 分别表示 $d,v$ 的算术平均数）：
$$\left( \sum_{i=1}^n(d_i-\bar d)^2\right)a=\sum_{i=1}^n(d_i-\bar d)(v_i-\bar v)$$
$$b=\bar v-a\bar d$$
代入答案中：
$$\min\{\text{RSS}\}=\sum_{i=1}^n(a(d_i-\bar d)-(v_i-\bar v))^2$$
尝试将平方展开：

$$\min\{\text{RSS}\}=a^2\sum_{i=1}^n(d_i-\bar d)^2-2a\sum_{i=1}^n(d_i-\bar d)(v_i-\bar v)+\sum_{i=1}^n(v_i-\bar v)^2$$
现在可以把前面解出来的 $a$ 用已知量替换掉了，这样就得到
$$\min\{\text{RSS}\}=\sum_{i=1}^n(v_i-\bar v)^2-\left( \sum_{i=1}^n(d_i -\bar d)^2\right)^{-1}\left(\sum_{i=1}^n (d_i-\bar d)(v_i-\bar v)\right)^2$$
注意 $(d_i-\bar d)$ 是常量，所以答案可以表示为 $\text{RSS}=S_1-cS_2$ 的形式。根据期望线性的性质，也就可以分开来计算。先看 $S_1$：
$$S_1=\sum_{i=1}^nv_i^2-\frac 1n\left( \sum_{i=1}^nv_i\right)^2$$
前面这个和式相对容易处理，还是利用期望线性的性质：
$$ \mathbb E\left[ \sum_{i=1}^n v_i^2\right]=\sum_{i=1}^n \mathbb E[v_i^2]=\sum_{i=1}^n \frac{1}{r_i-l_i+1}\sum_{v=l_i}^{r_i}v^2$$

利用自然数平方和的公式，可以直接 $\Theta(n)$ 计算。  

而对于 $S_2$ 只要先发现 $(d_i-\bar d)$ 之和为零，就化简为
$$S_2=\left(\sum_{i=1}^n(d_i-\bar d)v_i\right)^2$$

可以发现这剩下两部分是很类似的，都是需要计算这样的式子：

$$\mathbb E\left[ \left(\sum_{i=1}^n a_i v_i\right)^2\right]$$
（其中 $a_i$ 为给定的系数）

接下来只需要维护前 $n$ 项的 $k \ (0\leq k \leq 2)$ 次方和 $f_{n,k}$，则对于第 $n+1$ 项：
$$f_{n+1,k}=\mathbb E\left[ \left( \sum_{i=1}^{n+1} a_iv_i\right)^k\right]=\sum_{j=0}^k \binom kj f_{n,j} a_{n+1}^{k-j}\mathbb E[ v_{n+1}^{k-j}]$$
这样就可以直接递推了，$\mathbb E[v_i^j]$ 也可以直接计算出来，总时间复杂度为 $\Theta(n)$。
