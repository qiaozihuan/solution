考虑依次给 $i=1,2,\cdots,n$ 填上数，每次尽量填最大的。考虑什么时候 $i$ 填上 $x$ 是合法的。考虑 Hall 定理，发现左部点约束最严的时候肯定是找一个已经填过的点 $u$，然后对所有 $d_v\ge d_u$ 的 $v$，选出 $v$ 的子树内的所有点，也就是说我们会选一个后缀的子树的并。形式化地，对每个已经填过的点 $u$，所有 $d_v\ge d_u$ 的 $v$ 的子树内未填的点并起来的大小不能超过 $\ge d_u$ 且尚未被填入的格子个数。

维护 $w_i$ 表示如果在判定中选择分界点为 $i$，$\ge i$ 的剩余空位数减去所有 $d_u\ge i$ 的子树并中未填点数的差，那么当前状态合法当且仅当 $w_i\ge 0$ 对所有 $i$ 成立。

考虑给 $u$ 填入 $x$ 有什么影响，发现对前一项的影响是所有 $i\le x$ 的 $w_i\leftarrow w_i-1$。考虑后一项会发生什么变化，我们发现由于树的 BFS 序就是 $1,2,\cdots,n$，因此 $u$ 的子树内一定完全是空的，祖先一定是满的。因此，设 $v$ 是 $u$ 的父亲，显然只有 $i\le x$ 的 $w_i$ 会发生改变，具体地：

- 当 $i \le d_v$ 时这个子树并中未填的点的个数会 $-1$，导致实际的 $w_i$ 不改变；
- 当 $d_v<i\le x$ 时，子树并会多出 $\text{size}_u-1$，导致实际的 $w_i$ 的变化为 $w_i\leftarrow w_i-\text{size}_u$。

因此，实际的影响就是：对所有 $d_v<i\le d_u$，令 $w_i\leftarrow w_i-\text{size}_u$。那么要想维持 $w_i\ge 0$，就只需要找到 $d_v$ 后面的最大的 $x$，使得对 $i\in (d_v,x]$，均有 $w_i\ge \text{size}_u$，然后将这个区间都减去 $\text{size}_u$。线段树维护即可，时间复杂度 $O(n\log n)$。

```cpp
#include<bits/stdc++.h>

#define ll long long

using namespace std;

const int N=5e5+5;
int n;double k;
int fa[N],val[N],lsh[N],cnt[N],sz[N];

struct SegTree{
	int d[N<<2],lz[N<<2];
	#define ls(p) (p<<1)
	#define rs(p) (p<<1|1)
	void pushup(int p){d[p]=min(d[ls(p)],d[rs(p)]);}
	void pushdown(int p){d[ls(p)]+=lz[p],d[rs(p)]+=lz[p],lz[ls(p)]+=lz[p],lz[rs(p)]+=lz[p],lz[p]=0;}
	void add(int l,int r,int k,int ql,int qr,int p){
		if(l<=ql&&qr<=r){lz[p]+=k,d[p]+=k;return ;}
		int mid=(ql+qr)>>1;pushdown(p);
		if(l<=mid)add(l,r,k,ql,mid,ls(p));
		if(r>mid)add(l,r,k,mid+1,qr,rs(p));
		pushup(p);
	}
	int query(int l,int r,int lim,int ql,int qr,int p){
		if(l<=ql&&qr<=r&&d[p]>=lim)return -1;
		if(ql==qr)return ql;
		int mid=(ql+qr)>>1;pushdown(p);
		if(r<=mid)return query(l,r,lim,ql,mid,ls(p));
		if(l>mid)return query(l,r,lim,mid+1,qr,rs(p));
		int res=query(l,r,lim,ql,mid,ls(p));
		if(res!=-1)return res;
		return query(l,r,lim,mid+1,qr,rs(p));
	}
	void build(int l,int r,int p){
		lz[p]=0;
		if(l==r)return d[p]=cnt[l],void();
		int mid=(l+r)>>1;build(l,mid,ls(p)),build(mid+1,r,rs(p)),pushup(p);
	}
}T;

int ans[N];

signed main(void){
	
	ios::sync_with_stdio(0);cin>>n>>k;
	for(int i=1;i<=n;i++)fa[i]=(int)((double)(i)/k);
	for(int i=1;i<=n;i++)cin>>val[i],lsh[i]=val[i];
	sort(lsh+1,lsh+n+1);int m=unique(lsh+1,lsh+n+1)-lsh-1;
	for(int i=1;i<=n;i++)val[i]=lower_bound(lsh+1,lsh+m+1,val[i])-lsh;
	m++;for(int i=1;i<=n;i++)cnt[val[i]]++;
	for(int i=m-1;i>=1;i--)cnt[i]+=cnt[i+1];
	
	for(int i=n;i>=1;i--)sz[i]++,sz[fa[i]]+=sz[i];
	
	T.build(1,m,1);
	for(int i=1;i<=n;i++){
		ans[i]=T.query(ans[fa[i]]+1,m,sz[i],1,m,1)-1;
		T.add(ans[fa[i]]+1,ans[i],-sz[i],1,m,1);
	}
	
	for(int i=1;i<=n;i++)cout<<lsh[ans[i]]<<" ";puts("");
	
	return 0;
}
```
