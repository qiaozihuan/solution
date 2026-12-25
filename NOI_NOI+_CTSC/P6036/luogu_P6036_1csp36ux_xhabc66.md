神秘期望？直接 dp。

显然的，设 $dp_i$ 为前 $i$ 个中**选第 $i$ 个**的期望， $ndp_i$ 为前 $i$ 个中**不选第 $i$ 个**的期望。那么计算 $dp_i$ 时，可以枚举最后不选的 $j$。转移显然如下：
$$dp_i=\sum_{j<i}((ndp_j\prod_{k=j+1}^{i}p_k)+ f(j+1,i)(1-p_j)\prod_{k=j+1}^{i}p_k)$$
$$ndp_i=(1-p_i)(dp_{i-1}+ndp_{i-1})$$
乘以 $1-p_j$ 是因为要确保 $j$ 处不选。接下来考虑优化。

拆开 $f()$
$$dp_i=\sum_{j<i}((ndp_j\prod_{k=j+1}^{i}p_k)+(a^{b(i-j-1)}\sum_{k=j+1}^{i}w_k)(1-p_j)\prod_{k=j+1}^{i}p_k)$$
可以前缀化的都前缀化一下
$$dp_i=\sum_{j<i}((ndp_j\frac{mul_i}{mul_j})+(\frac{1}{a^b}\frac{a^{bi}}{a^{bj}}(sum_i-sum_j))(1-p_j)\frac{mul_i}{mul_j})$$
$$mul_i=\prod_{j=1}^{i}p_j$$
$$sum_i=\sum_{j=1}^{i}w_j$$
拆开括号
$$dp_i=\sum_{j<i}(ndp_j\frac{mul_i}{mul_j})+\frac{1}{a^b}sum_i\sum_{j<i}((1-p_j)\frac{a^{bi}}{a^{bj}}\frac{mul_i}{mul_j})-\frac{1}{a^b}\sum_{j<i}((1-p_j)\frac{a^{bi}}{a^{bj}}sum_j\frac{mul_i}{mul_j})$$
此时我们发现三个 $\sum$ 后面的形式比较整齐。考虑这三者的递推式。**由于精度原因，将 $a^{bi},mul_i$ 提出来是不保险的**。

设 
$$x_i=\sum_{j<i}(ndp_j\frac{mul_i}{mul_j})$$
$$y_i=\sum_{j<i}((1-p_j)\frac{a^{bi}}{a^{bj}}\frac{mul_i}{mul_j})$$
$$z_i=\sum_{j<i}((1-p_j)\frac{a^{bi}}{a^{bj}}sum_j\frac{mul_i}{mul_j})$$
则有 
$$dp_i=x_i+\frac{y_i}{a^b}sum_i-\frac{z_i}{a^b}$$

考虑 $x,y,z$ 如何递推。注意到这三个都是前缀和形式，考虑拆开前缀和。
$$x_i=\sum_{j<i}(ndp_j\frac{mul_i}{mul_j})=\sum_{j<i-1}(ndp_j\frac{mul_i}{mul_j})+ndp_{i-1}p_i=p_i\sum_{j<i-1}(ndp_j\frac{mul_{i-1}}{mul_j})+ndp_{i-1}p_i=p_i(x_{i-1}+ndp_{i-1})$$
$y,z$ 思路相近，此处直接给出最后结果：
$$y_i=a^bp_i(y_{i-1}+(1-p_{i-1}))$$
$$z_i=a^bp_i(z_{i-1}+sum_{i-1}(1-p_{i-1}))$$

然后 $O(n)$ 递推即可。

注意输出时要手动设置输出 $3$ 位小数，默认是 $6$ 位**有效数字**。
