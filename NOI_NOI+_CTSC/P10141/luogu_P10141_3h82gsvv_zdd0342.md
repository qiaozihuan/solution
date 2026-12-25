## [[USACO24JAN] Merging Cells P](https://www.luogu.com.cn/problem/P10141)

定义 $S(l,r)=\sum_{i=l}^{r}a_i$。

证明：区间 $[l,r]$ 合并后的细胞只有一个状态。

> 细胞大小是 $\sum_{i=l}^{r}a_i$ 为定值。
>
> 具体的编号不重要，因为之后只会和 $[1,l-1]$ 和 $[r+1,n]$ 的编号比较，$[l,r]$ 中每一个数的结果都是一样的。

这样就很区间 `dp`。

### 第一

对于每一个位置 $x$ 考虑。

定义 $dp_{l,r}$ 表示 $[l,r]$ 合并后编号为 $x$ 的概率。若 $x\notin [l,r],dp_{l,r}=0$。

$dp_{x,x}=1$。

转移：
$$
dp_{l,r}=\sum_{k=l}^{r-1}\frac{1}{r-l}([S(l,k)>S(k+1,r)]dp_{l,k}+[S(l,k)\le S(k+1,r)]dp_{k+1,r})
$$
复杂度单次 $O(n^3)$，总共 $O(n^4)$。

可以通过双指针或者二分枚举 $k$ 做到 $O(n^3)$ 或者 $O(n^3\log n)$。

好像没有优化空间了。

### 第二

从上往下考虑，定义 $dp_{l,r}$ 表示最后编号 $res\in[l,r]$ 的概率。

$dp_{1,n}=1$。

转移：
$$
\left\{\begin{matrix} 
  dp_{l,k}\leftarrow dp_{l,r}\times \frac{1}{r-l} &S(l,k)>S(k+1,r)\\  
  dp_{k+1,r}\leftarrow dp_{l,r}\times \frac{1}{r-l} &S(l,k)\le S(k+1,r)\\  
\end{matrix}\right. 
$$
改写成填表：
$$
dp_{l,r}=\left\{\begin{matrix} 
  \sum_{R=r+1}^{n}dp_{l,R}\times \frac{1}{R-l}&S(l,r)>S(r+1,R)\\
  \sum_{L=1}^{l-1}dp_{L,r}\times \frac{1}{r-L}&S(L,l-1)\le S(l,r)\\
\end{matrix}\right.
$$
发现 $L$ 和 $R$ 的可取区间都是一个区间，可以直接二分端点。

然后记录：
$$
lft_{i,j}=\sum_{r=j}^{n}dp_{i,r}\times\frac{1}{r-i}\\
rgt_{i,j}=\sum_{l=1}^{i}dp_{l,j}\times\frac{1}{j-l}\\
$$
就可以转移了。
