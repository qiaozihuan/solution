题解摘自 [CSP2024 前做题情况](https://www.luogu.com.cn/article/9zpicw3e)。

## 分析

好题。

考虑到 $T'$ 中任意两个关键点的 $\operatorname{LCA}$ 都与 $G$ 相同，不妨先将这些关键点的虚树建出来。记虚树上有 $m$ 个节点，那么问题就转化为：将 $n-m$ 个点插入虚树中，求最终生成树的数量。

现在对 $T'$ 的树根进行分类讨论：

1. $T'$ 的根为虚树的根。
2. $T'$ 的根不为虚树的根。

对于情况 $1$。那 $n-m$ 个点可能会插入当前树上的边，也可能会直接与当前树上的点连接。考虑枚举插到边里面的点的数量，记为 $x$。因为每加一个点会多出来 $1$ 条边，而一开始有 $m-1$ 条边，所以第 $i$ 个点能插在 $m-1+i-1$ 条边中的任意一条里面。所以有方案数为：$C_{n-m}^{x}\times (\prod\limits_{i=m-1}^{m-1+x-1}i)$。

对于剩下的 $n-m-x$ 个点，我们将当前的树 $T'$ 看作 $1$ 个大小为 $m+x$ 的连通块，剩下的点看作 $n-m-x$ 个大小为 $1$ 的连通块。通过 Prüfer 序列，我们可以得到生成树的数量为：$n^{(n-m-x+1)-2}\times (m+x)\times (\prod\limits_{i=2}^{n-m-x+1}1)$。

那么，对于情况 $1$，生成树的数量即为：$\sum\limits_{x=0}^{n-m} C_{n-m}^{x}\times (\prod\limits_{i=m-1}^{m-1+x-1}i)\times n^{(n-m-x+1)-2}\times (m+x)\times (\prod\limits_{i=2}^{n-m-x+1}1)$。这里令当 $x$ 为 $n-m$ 时，后半部分结果为 $1$。

现在看情况 $2$。发现这实际上就相当于在 $n-m$ 个点中选了 $1$ 个点当虚树的新根，然后就变成情况 $1$ 了。

该算法时间复杂度为 $O(n\log n)\sim O(n)$。

## 代码

这里给出暴力二次排序建虚树求 $m$ 的做法，比较慢……

```cpp
il int C(int n,int m){
	if(n<m||m<0||n<0) return 0;
	return _[n]*inv[m]%p*inv[n-m]%p;
}
il bool cmp(int a,int b){
	return dfn[a]<dfn[b];
}
il void add(int a,int b){
	ne[++idx]=h[a],e[idx]=b,h[a]=idx;
	return ;
}
il void dfs(int u,int fa){
	dep[u]=dep[fa]+1;
	dfn[u]=++cnt,f[u][0]=fa;
	for(re int i=1;i<22;++i) f[u][i]=f[f[u][i-1]][i-1];
	for(re int i=h[u];i;i=ne[i]) dfs(e[i],u);
	return ;
}
il int lca(int x,int y){
	if(dep[x]<dep[y]) swap(x,y);
	for(re int i=21;i>=0;--i) if(dep[f[x][i]]>=dep[y]) x=f[x][i];
	if(x==y) return x;
	for(re int i=21;i>=0;--i) if(f[x][i]!=f[y][i]) x=f[x][i],y=f[y][i];
	return f[x][0];
}
il void init(){
	_[0]=1;inv[0]=qmi(_[0],p-2,p);
	for(re int i=1;i<N;++i) _[i]=_[i-1]*i%p,inv[i]=qmi(_[i],p-2,p);
	return ;
}
il int work(int n,int m){
	int sum=0;
	for(re int x=0;x<=n-m;++x)
		sum=(sum+C(n-m,x)*_[m-1+x-1]%p*inv[m-1-1]%p*((x==n-m)?1:(qmi(n,n-m-x+1-2,p)*(m+x)%p))%p)%p;
	return sum;
}

il void solve(){
	n=rd,m=rd;
	for(re int i=2;i<=n;++i) add(rd,i);
	dfs(1,0),init();
	for(re int i=1;i<=m;++i) a[i]=rd;
	sort(a+1,a+m+1,cmp);
	b[++len]=a[1];
	for(re int i=2;i<=m;++i) b[++len]=lca(a[i-1],a[i]),b[++len]=a[i];
	sort(b+1,b+len+1),len=unique(b+1,b+len+1)-(b+1);
	m=len;
	ans=(ans+work(n,m))%p;
	if(m+1<=n) ans=(ans+(n-m)*work(n,m+1)%p)%p;
	printf("%lld\n",ans);
    return ;
}
```
