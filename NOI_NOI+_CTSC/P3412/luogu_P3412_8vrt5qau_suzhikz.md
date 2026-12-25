对学哥的题解做点补充。

这种题目有个很套路的技巧，计算每个点到他的父亲期望走的次数，在[学哥的题解](https://www.luogu.com.cn/article/tuvsk8zd)里讲的很清楚了。这里主要讲另一种化简方式。

我们先以 $1$ 为根算一次儿子到父亲的期望次数，然后我们要考虑计算父亲到儿子走的期望次数。我们放张图。这是第一次 dfs 计算的边。

![](https://cdn.luogu.com.cn/upload/image_hosting/5fkt5j9n.png)

然后假设算 $2$ 到 $3$ 这条边，有关的值就变成这样了。

![](https://cdn.luogu.com.cn/upload/image_hosting/bayxvuss.png)

所以我们只需要计算一个点内儿子到他距离的和就可以和父亲到父亲的父亲的距离就能算这个点到父亲的距离。

大概的程序长这样。


```cpp
void dfs2(int x,int fa){
	if(x!=1){
		invto_fa[x]=(summ[fa]+invto_fa[fa]-to_fa[x])+g[fa].size();
		ans=ans+invto_fa[x]*siz[x]%mod*(n-siz[x])%mod;ans%=mod;
	}
	for(int i:g[x]){
		if(i==fa)continue;dfs2(i,x);
	}
}
```

然后我们把每条有向边（因为 $u$ 到 $v$ 和反过来的边权不一定一样，所以把无向边变成有向边）的权值都算出来。题目现在转化为任选两个点，求平均距离，这玩意非常的板子。

考虑每条边的贡献，就是可以在一条边内子树任选一个，另一个点的反子树内任选一个，即为经过次数，然后乘上权值加起来即为答案。
