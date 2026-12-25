题解摘自[做题记录](https://www.luogu.com.cn/article/8qahaaun)。

## 分析

因为我们要判断是否对于每组 $(x,y)$ 都能凑出来，那么就相当于构造一组不可行的 $(x,y)$。

考虑一个分割点 $x$，使得 $0\sim \sum\limits_{i=1}^{x} w_i$ 这些数都能被凑出来。那么如果我们只有一个 $a$ 的限制，那么当 $s_{i-1} \ge w_i-1$ 时就是可以凑出来的.证明简单，考虑我们需要让能够凑出来的数连续。

那么现在考虑有 $(a,b)$ 的限制。仿照一个限制的情况，不难发现能够凑出来的 $(x,y)$ 是形如一个等腰直角三角形的（把 $(x,y)$ 视作拼平面上的点），不难得到当 $s_{i-1}\ge 2(w_i-1)$ 时可行。

现在考虑一个询问。首先，如果我们能够使用的点的和都比 $a+b$ 小，显然一定存在不合法的情况，$(a,b)$ 就是。我们能够找到两个下标 $l,r$，使得 $l$ 是第一个比 $a$ 大的位置，$r$ 是最后一个不大于 $b$ 的位置。对 $k$ 的大小分类讨论：

1. $k <b$，此时不合法的构造只会有上面的那种情况和 $l$ 比分割点大的情况。
2. $k \ge b$，如果 $l$ 比分割点大，显然存在不合法构造。如果小，说明我们对于一组不合法的情况 $(x,y)$，可以转化为 $(a,y-(a-x))$。那么此时已经固定一边的值了，只要使另一边不合法。已知我们可能的 $y$ 至少会取 $1$ 个 $(l,r]$ 中的数，因为不取的话就相当于两个和不超过 $s_l$ 的数了，而分割点比 $l$ 大导致这些情况全部合法。我们去枚举最大的下标 $i$，根据最开始的分析得知，当 $s_{i-1}<w_i-1$ 时存在不合法情况，而我们 $i-1 \ge l$，所以实际的和减去了 $a$。那么问题就变成了，查询是否存在 $l < i \le r$，使得 $s_{i-1}-a < w_i-1$。移项就变成了：$a>s_{i-1}-w_i+1$，右边是定值，维护区间最小值就行了。时间复杂度 $O(n\log n)$。

## 代码

```cpp
il void up(int u){
	tr[u].mi=min(tr[ls(u)].mi,tr[rs(u)].mi);
	return ;
} 
il void build(int u,int l,int r){
	tr[u].l=l,tr[u].r=r;
	if(l==r) return tr[u].mi=(s[l]-a[l]+1),void(0);
	int mid=l+r>>1;
	build(ls(u),l,mid),build(rs(u),mid+1,r);
	return up(u),void(0); 
}
il int query(int u,int l,int r){
	if(tr[u].l>=l&&tr[u].r<=r) return tr[u].mi;
	int mid=tr[u].l+tr[u].r>>1,Min=1e18;
	if(l<=mid) Min=min(Min,query(ls(u),l,r));
	if(mid< r) Min=min(Min,query(rs(u),l,r));
	return Min; 
}

il void solve(){
	n=rd,q=rd;
	for(re int i=1;i<=n;++i) a[i]=rd;
	sort(a+1,a+n+1);
	for(re int i=1;i<=n+1;++i) s[i]=s[i-1]+a[i];
	for(re int i=1;i<=n+1;++i) s[i]-=a[i];
	build(1,1,n+1);
	int R_=0;
	for(re int i=1;i<=n;++i) if(s[i]<2*(a[i]-1)){
		R_=i;break;
	} 
	int z=rd;
	if(!R_) R_=n+1;
	for(re int i=1;i<=q;++i){
		int j=rd,c=rd,d=rd;
		j-=lstans*z,c-=lstans*z,d-=lstans*z;
		int k=j,x=c,y=d;
		if(x>y) swap(x,y); 
		int L=upper_bound(a+1,a+n+1,x)-a;
		int R=upper_bound(a+1,a+n+1,min(y,k))-a;
		if(L>R_||s[R]<x+y) printf("No\n");
		else{
			--R;
			if(L<=R){
				if(query(1,L,R)<x) printf("No\n");
				else stans+=i,printf("Yes\n");
			} 
			else lstans+=i,printf("Yes\n");
		}
	}
    return ;
}
```
