题解摘自 [CSP2024 前做题情况](https://www.luogu.com.cn/article/9zpicw3e)。

## 分析
注意到不正常的时限。考虑分块做法。

对于一个区间 $[l,r]$ 与当前的 $x$。$x$ 遍历完这个区间之后一定会成为 $\max(\max\limits_{i=l}^{r}a_i,x)$。看出这个不难。那么，我们对于每个块动态维护其最大值，就能得到 $x$ 最终的值了。

现在考虑修改。记 $j$ 为区间 $[l_i,r_i]$ 中第一个比 $x$ 大的位置。那么 $[j,r_i]$ 一定程不降的形式，因为一但有一个 $a_k >a_{k+1}$，我们都会通过 $x$ 将其排好。那么对于 $[l_r,j)$ 中的值，能够保证 $\forall k\in[l_i,j),a_k<a_j$。因为 $a_k\le x\land a_j >x$。于是就好做了，我们能够通过维护前缀最小值得到 $a_i$ 的值。形式化地，对于每次将最大值与 $x$ 比较时，先将 $x$ 加入队列。对于每个 $i$，将 $a_i$ 加入队列。然后每次 $a_i$ 的实际值为当前最小的值。

证明简单。如果 $x$ 存在 $x<a_j$ 的情况，那么 $Max$ 将会被顶出来。如果不存在，那么 $x$ 将会成为最后一个（这里的最后一个不一定是队列的最后一个，因为可能存在多个这样的 $x$）。

动态维护最大和最小值，使用优先队列即可。时间复杂度 $O(q\sqrt{n}\log n)$。$9$ 秒足够了。

## 代码

```cpp
il void rebuild(int k){
	for(re int i=L(k);i<=R(k);++i){
		q[k].push(a[i]);
		a[i]=q[k].top();
		q[k].pop();
	}
	while(!q[k].empty()) q[k].pop();
	while(!qu[k].empty()) qu[k].pop();
	return ;
}
il int query(int l,int r,int x){
	int bl=id(l),br=id(r);
	if(bl==br){
		rebuild(bl);
		for(re int i=l;i<=r;++i)
			if(a[i]>x) swap(x,a[i]);
		for(re int i=L(bl);i<=R(bl);++i) qu[bl].push(a[i]);
		return x;
	}
	rebuild(bl);
	for(re int i=l;i<=R(bl);++i)
		if(a[i]>x) swap(x,a[i]);
	for(re int i=L(bl);i<=R(bl);++i) qu[bl].push(a[i]);
	for(re int i=bl+1;i<br;++i){
		qu[i].push(x),q[i].push(x);
		x=qu[i].top();
		qu[i].pop();
	}
	rebuild(br);
	for(re int i=L(br);i<=r;++i)
		if(a[i]>x) swap(x,a[i]);
	for(re int i=L(br);i<=R(br);++i) qu[br].push(a[i]);
	return x;
}

il void solve(){
	n=rd,m=rd,len=sqrt(n);
	for(re int i=1;i<=n;++i){
		a[i]=rd;
		qu[id(i)].push(a[i]);
	}
	while(m--){
		int l=rd,r=rd,x=rd;
		if(l<=r) printf("%lld\n",query(l,r,x));
		else printf("%lld\n",query(1,r,query(l,n,x)));
	}
    return ;
}
```
