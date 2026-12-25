题解摘自 [CSP2024 前做题情况](https://www.luogu.com.cn/article/9zpicw3e)。

## 分析

发现性质题。因为 $l$ 固定，$r$ 连续的一些区间，$F(l,r)$ 的值也是一定的。那么记 $F(l,c)=x,F(l,d)=y$，根据界值定理，$F(l,c),F(l,c+1),\dots,F(l,d)$ 一定取遍了 $[x,y]$ 中的所有数。那么 $G(F(l,c),F(l,c+1),\dots,F(l,d))=y-x+1$。

现在就好做了。考虑容斥，即 $\le f$ 的答案减去 $<e$ 的答案。我们需要维护 $\sum\limits_{l=a}^{b}[F(l,d)-F(l,c)+1\le x]$。求区间出现次数有一个很经典的 trick，记 $pre_i$ 为最大的 $j$，使得 $a_j=a_i\land j<i$，没有记为 $0$。那么对于区间 $[l,r]$，一个数是第一次出现的当且仅当 $pre_i <l$。也就是说区间数的数量与 $\sum\limits_{i=l}^{r} [pre_i<l]$ 相等。

则问题转化为：$\sum\limits_{l=a}^{b}[\sum\limits_{i=c+1}^{d}[pre_i < l]\le x-1]$。很显然的，$\sum\limits_{i=c+1}^{d}[pre_i < l]$ 随 $l$ 增大不降，故具有可二分性。那我们直接去二分，每次 check 一下是否可行就行了。求区间小于某个数的数量用主席树即可。该算法的时间复杂度为 $O(n\log^2 n)$。

存在 $O(n\log n)$ 的主席树上二分的做法。

## 代码

```cpp
il void up(int u){
	tr[u].siz=tr[ls(u)].siz+tr[rs(u)].siz;
	return ;
}
il void modify(int &u,int l,int r,int x){
	tr[++idx]=tr[u],u=idx;
	if(l==r) return ++tr[u].siz,void(0);
	int mid=l+r>>1;
	if(x<=mid) modify(ls(u),l,mid,x);
	else modify(rs(u),mid+1,r,x);
	up(u);
	return ;
}
il int query(int u,int pre,int l,int r,int k){
	if(!u) return 0;
	if(l==r) return tr[u].siz-tr[pre].siz;
	int mid=l+r>>1;
	if(mid>=k) return query(ls(u),ls(pre),l,mid,k);
	return tr[ls(u)].siz-tr[ls(pre)].siz+query(rs(u),rs(pre),mid+1,r,k);
}
il int work(int l,int r,int x,int y,int s){
	int w=-1,le=l;
	while(l<=r){
		int mid=l+r>>1;
		int sum=query(root[y],root[x],0,n,mid-1);
		if(sum<=s) w=mid,l=mid+1;
		else r=mid-1;
	}
	return max(0ll,w-le+1);
}

il void solve(){
	n=rd,q=rd;
	for(re int i=1;i<=n;++i){
		s[i]=rd;
		pre[i]=id[s[i]],
		id[s[i]]=i;
		modify(root[i]=root[i-1],0,n,pre[i]);
	}
	while(q--){
		for(re int i=1;i<=4;++i) A[i]=rd;
		int e=rd,f=rd;
		for(re int i=1;i<=4;++i) A[i]=(A[i]+lstans)%n+1;
		sort(A+1,A+4+1);
		int a=A[1],b=A[2],c=A[3],d=A[4];
		printf("%lld\n",lstans=work(a,b,c,d,f-1)-work(a,b,c,d,e-2));
	}
    return ;
}
```
