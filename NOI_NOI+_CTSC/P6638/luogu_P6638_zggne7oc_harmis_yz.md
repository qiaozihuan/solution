题解摘自[做题记录](https://www.luogu.com.cn/article/vd2a2tvg)。

怎么没人做。

## 分析

考虑差分。那么我们就需要维护出 $[1,x]$ 的答案。

记 $m$ 为最大的 $i$，使得 $a_i <x$。那么答案为：$\sum\limits_{i=1}^{m} \lfloor\frac{x-a_i}{k}\rfloor$。把式子拆开，有：$\sum\limits_{i=1}^{m} \frac{x-a_i-(x-a_i)\bmod k}{k}$。

那么现在只需要求 $\sum\limits_{i=1}^{m} -a_i-(x-a_i)\bmod k$。前者可以前缀和，后者可以写成：$-(x\bmod k-a_i \bmod k+k[x\bmod k < a_i \bmod k])$。

那么原问题就相当于是求：$\frac{1}{k} \times (mx-s_m-m(x\bmod k)+g_m-k\times \sum\limits_{i=1}^{m} [x\bmod k < a_i \bmod k])$。其中 $s_i$ 为 $a_i$ 的前缀和，$g_i$ 为 $a_i\bmod k$ 的前缀和。又因为 $x\bmod k$ 是定值，记 $b_i=a_i \bmod k$。那么就只需要求 $[1,m]$ 中 $b_i > x\bmod k$ 的数的数量了。使用主席树可以做到 $O(n\log V)$。

## 代码

```cpp
il void up(int u){
	tr[u].sum=tr[ls(u)].sum+tr[rs(u)].sum;
	return ;
}
il void modify(int &u,int l,int r,int x){
	tr[++idx]=tr[u],u=idx;
	if(l==r) return ++tr[u].sum,void(0);
	int mid=l+r>>1;
	if(x<=mid) modify(ls(u),l,mid,x);
	else modify(rs(u),mid+1,r,x);
	return up(u),void(0);
}
il int query(int u,int l,int r,int L,int R){
	if(L>R) return 0;
	if(l>=L&&r<=R) return tr[u].sum;
	int mid=l+r>>1,sum=0;
	if(L<=mid) sum+=query(ls(u),l,mid,L,R);
	if(mid< R) sum+=query(rs(u),mid+1,r,L,R);
	return sum;
}
il int work(int x){
	int sum=0;
	int l=1,r=n,w=-1;
	while(l<=r){
		int mid=l+r>>1;
		if(a[mid]<x) w=mid,l=mid+1;
		else r=mid-1;
	}
	if(w==-1) return 0;
	sum+=w*x-s[w]-w*(x%k)+g[w];
	int cnt=query(root[w],0,10000000001,x%k+1,10000000001);
	sum-=k*cnt;
	return sum/k;
}
```
