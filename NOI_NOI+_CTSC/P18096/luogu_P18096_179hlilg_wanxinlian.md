假设给区间左右两边都加上无穷大，那么区间最大值是最后删掉的，且删掉的时间为 $1+\max(l,r)$。这样的话就可以区间 $dp$。设 $f_{i,l,r}$，为区间 $[l,r]$ 至多 $i$ 轮被删完。

$$
f_{i,l,r}=f_{i-1,l,r}+\sum\limits_{a_k=i|a_k=-1}{r-l\choose k-l}(f_{i-1,l,k-1}\cdot f_{i-1,k+1,r}-f_{i-2,l,k-1}\cdot f_{i-2,k+1,r})
$$

即为至多 $i-1$ 轮加上 恰好 $i$ 轮的，初值区间为空时值为1。

现在考虑如果两边没有无穷大怎么办。$L_i$ 为前缀 $[1,i]$ 右边有一个更大的数，$R_i$ 为后缀 $[i,n]$ 左边有一个更大的数。有转移：

$$L_i=\sum\limits_{a_k=0|a_k=-1}{i-1\choose k-1}L_{k-1}\cdot f_{n,k+1,i}$$

$$R_i=\sum\limits_{a_k=0|a_k=-1}{n-i\choose n-k}R_{k+1}\cdot f_{n,i,k-1}$$

算答案时枚举最大值位置，复杂度 $\mathcal{O}(n^4)$。
