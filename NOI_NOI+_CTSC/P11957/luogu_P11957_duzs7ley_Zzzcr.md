验题人题解

$$
\sum_{i=0}^{n}(-1)^{\operatorname{pc}(i)}(i+x)^k=\sum_{i=0}^{n}(-1)^{\operatorname{pc}(i)}\sum_{j=0}^k(^k_j)i^jx^{k-j}=\sum_{j=0}^{k}(^k_j)x^{k-j}\sum_{i=0}^{n}(-1)^{\operatorname{pc}(i)}i^j
$$

所以，只需要求出

$$
\sum_{i=0}^{n}(-1)^{\operatorname{pc}(i)}i^j,\forall j\in[0,k]
$$

注意到 $(-1)^{\operatorname{pc}(i)}$ 的生成方式形如每次复制一遍，再将后半取反，容易想到倍增。具体的，令 $ g_{p,j}=\sum_{i=0}^{2^p-1}(-1)^{\operatorname{pc}(i)}i^j $，有：

$$
g_{p+1,j}=g_{p,j}-\sum_{i=0}^{2^p-1}(-1)^{\operatorname{pc}(i)}(i+2^p)^j
$$

只用考虑式子的后半部分，令 $t=2^p$，再次使用二项式定理：

$$
\sum_{i=0}^{t-1}(-1)^{\operatorname{pc}(i)}(i+t)^j=\sum_{i=0}^{t-1}(-1)^{\operatorname{pc}(i)}\sum_{d=0}^{j}(^j_d)i^{j-d}t^d=\sum_{d=0}^jg_{p,j-d}(^j_d)t^d
$$

把组合数拆开就是一个卷积形式，对 $n$ 二进制拆位，从高位到低位每个再卷一遍，即可做到 $\mathcal{O}(k\log k\log n)$。
