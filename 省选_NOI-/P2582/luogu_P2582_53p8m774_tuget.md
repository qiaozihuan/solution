两年前做的，最近来复盘。

考虑分析限制的性质，通过手玩一些合法的情况，我们注意到 $g(f^{(m)}(x))=f^{(m)}(g(x))$。

证明：

首先当 $m=1$ 由题目性质得 $g(f(x))=f(g(x))$。

假设对 $m=k-1$ 成立，下证对 $m=k$ 也成立：

$$
g(f^{(k)}(x))=g(f^{(k-1)}(f(x)))=f^{(k-1)}(g(f(x)))
$$

由 $g(f(x))=f(g(x))$：

$$
  f^{(k-1)}(g(f(x)))=f^{(k-1)}(f(g(x)))=f^{(k)}(g(x))
$$

即：

$$
g(f^{(k)}(x))=f^{(k)}(g(x))
$$

证毕。

考虑建图，连 $i \rightarrow f(i)$，由于 $f(i)$ 是一个排列，所以每个点恰好一个入边，一个出边，故整张图是由若干个环组成的。$f^{(m)}(x)$ 可以看作从 $x$ 开始跳 $m$ 步，于是以上条件等价于对于两个环构建一组映射。

首先若两个环大小相等，显然可行。

而对于一个小的环映射向大的环，如下图，黑色代表 $i \rightarrow f(i)$，红色代表 $i \rightarrow g(i)$，图中被蓝色圈起来的点就不满限制，因为一定有点在大环中不被小的环中的点映射到。

![](https://cdn.luogu.com.cn/upload/image_hosting/t58j20x5.webp)

而对于映射向小的环，因为需要走任意圈后仍回到同一个点，即在大的环上走了一圈，小的环必须走了整数圈，故需要满足 $size_{min} \mid size_{max}$。如中蓝色点不满足条件。

![](https://cdn.luogu.com.cn/upload/image_hosting/wnw1v8cu.webp)

而对于一组可以有 $X \rightarrow Y$ 映射的环 $X$ 和 $Y$，我们任取 $u \in X$ 和 $v\in Y$，令 $g(u)=v$，即可确定整个环的 $g(x)$。

所以对于一个环，我们找到其中标号最小的点，令这个点连向他能连向的最小的点即可。

对于每种环长处理出最小标号点，然后枚举其因子，取其和其因子的最小标号点连起来即可。


::::info[code]
```cpp
int n,f[maxn],siz[maxn],g[maxn],mn[maxn];
bool vis[maxn];
inline void find(int u)
{
	int p=u,s=0;
	while(!vis[p])vis[p]=1,++s,p=f[p];
	!mn[s]&&(mn[s]=u),siz[u]=s;
}
int main()
{
	int i,j,u,v;
	n=read();
	for(i=1;i<=n;++i)f[i]=read();
	for(i=1;i<=n;++i)if(!vis[i])find(i);
	memset(vis,0,sizeof(vis));
	for(i=1;i<=n;++i)if(!vis[i])
	{
		v=1e9;
		for(j=1;j*j<=siz[i];++j)if(siz[i]%j==0)
		{
			if(mn[j])v=min(v,mn[j]);
			if(mn[siz[i]/j])v=min(v,mn[siz[i]/j]);
		}
		u=i;
		while(!vis[u])g[u]=v,vis[u]=1,u=f[u],v=f[v];
	}
	for(i=1;i<=n;++i)printf("%d ",g[i]);
	return 0;
}
```
::::
