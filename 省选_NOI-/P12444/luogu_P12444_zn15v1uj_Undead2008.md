[COTS 2025 题解合集](https://www.luogu.com.cn/article/dupadkce)

直接暴力树形 dp 会出现两个背包卷积，就炸缸了。

使用技巧规避背包卷积。对 dfs 序上每个点开一个背包，按照 dfs 序从小到大依次转移，设当前点为 $x$。

- $x$ 不给发钱，将 $\text{dfn}_x-1$ 处的背包直接和 $\text{dfn}_x+\text{sz}_x$ 处的背包对位取 $\max$，表示子树中也不会有人发钱。
- 否则给 $x$ 发钱，将 $\text{dfn}_x-1$ 处的背包加上 $1$ 的花费或者 $w_i$ 的花费和 $p_i$ 的收益转移到 $\text{dfn}_x$ 处。

```cpp
for(int i=1;i<=n;i++){
  int l=i,r=i+Sz[Id[i]]-1;
  for(int K=0;K<=k;K++)f[r][K]=max(f[r][K],f[l-1][K]);
  for(int K=1;K<=k;K++)f[i][K]=max(f[i][K],f[i-1][K-1]);
  for(int K=w[Id[i]];K<=k;K++)f[i][K]=max(f[i][K],f[i-1][K-w[Id[i]]]+c[Id[i]]);
  for(int K=0;K<=k;K++)A=max(A,f[i][K]);
}
```
