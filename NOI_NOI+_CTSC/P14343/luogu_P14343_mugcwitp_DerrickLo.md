很久以前在校内模拟赛做过，当时只会打暴力。题目即求 $i,j$ 满足 $l\le i<j\le r\land j\in[i+a_i,i+b_i]\land i\in[j-b_j,j-a_j]$ 的 $|h_i-h_j|$ 最大值，不妨将 $|h_i-h_j|$ 换成 $\max(h_i-h_j,h_j-h_i)$，只需要分开维护即可。对 $r$ 从小到大扫描线，然后对每个 $i$ 维护 $j\in(i,r]$ 的最大值，那么可以看作维护两个序列 $a,b$，有两种操作，分别是 $a_i\leftarrow v$ 和对于 $i\in[l,r],b_i\leftarrow \max(b_i,a_i+k)$，然后查询区间 $b_i$ 的最大值。考虑使用线段树维护，每个节点维护区间 $a_i$ 最大值，区间 $b_i$ 最大值与区间被覆盖到的 $k$ 最大是多少的标记即可。时间复杂度 $\mathcal O(n\log n)$。

```cpp
#include<bits/stdc++.h>
#define int long long
using namespace std;
int n,q,l[200005],r[200005],h[200005],a[200005],b[200005],mx[200005],p1[200005],p2[200005],ans[200005];
vector<int>ve[200005],ve1[200005],ve2[200005];
class Segment_Tree{public:
	struct tree{
		int l,r,mx,tg,mx2;
	}tr[800005];
	void pushup(int u){tr[u].mx=max(tr[u<<1].mx,tr[u<<1|1].mx),tr[u].mx2=max(tr[u<<1].mx2,tr[u<<1|1].mx2);}
	void pushtag(int u,int k){tr[u].mx=max(tr[u].mx,tr[u].mx2+k),tr[u].tg=max(tr[u].tg,k);}
	void pushdown(int u){
		if(tr[u].tg==-1e18)return;
		pushtag(u<<1,tr[u].tg),pushtag(u<<1|1,tr[u].tg),tr[u].tg=-1e18;
	}
	void build(int u,int l,int r){
		tr[u]={l,r,(int)-1e18,(int)-1e18,(int)-1e18};
		if(l==r)return;int mid=l+r>>1;build(u<<1,l,mid),build(u<<1|1,mid+1,r);
	}
	void update(int u,int x,int k){
		if(tr[u].l==tr[u].r){tr[u].mx2=k;return;}
		pushdown(u);int mid=tr[u].l+tr[u].r>>1;
		if(x<=mid)update(u<<1,x,k);
		else update(u<<1|1,x,k);pushup(u);
	}
	void change(int u,int l,int r,int k){
		if(tr[u].l>=l&&tr[u].r<=r){pushtag(u,k);return;}
		pushdown(u);int mid=tr[u].l+tr[u].r>>1;
		if(l<=mid)change(u<<1,l,r,k);
		if(r>mid)change(u<<1|1,l,r,k);pushup(u);
	}
	int query(int u,int l,int r){
		if(tr[u].l>=l&&tr[u].r<=r)return tr[u].mx;
		pushdown(u);int mid=tr[u].l+tr[u].r>>1,res=-1e18;
		if(l<=mid)res=max(res,query(u<<1,l,r));
		if(r>mid)res=max(res,query(u<<1|1,l,r));return res;
	}
}t1,t2;
signed main(){
	ios::sync_with_stdio(0),cin.tie(0),cout.tie(0);
	cin>>n;
	for(int i=1;i<=n;i++)cin>>h[i]>>a[i]>>b[i];cin>>q;
	for(int i=1;i<=q;i++)cin>>l[i]>>r[i],ve[r[i]].emplace_back(i);
	for(int i=1;i<=n;i++)ve1[min(i+a[i],n+1)].emplace_back(i),ve2[min(i+b[i]+1,n+1)].emplace_back(i);
	for(int i=1;i<=n;i++)p1[i]=-1e18,p2[i]=1e18;t1.build(1,1,n),t2.build(1,1,n);
	for(int i=1;i<=q;i++)ans[i]=-1;
	for(int i=1;i<=n;i++)mx[i]=-1e18;
	for(int i=1;i<=n;i++){
		for(int v:ve1[i])t1.update(1,v,h[v]),t2.update(1,v,-h[v]);
		for(int v:ve2[i])t1.update(1,v,-1e18),t2.update(1,v,-1e18);
		int L=max(1ll,i-b[i]),R=i-a[i];if(L<=R)t1.change(1,L,R,-h[i]),t2.change(1,L,R,h[i]);
		for(int v:ve[i])ans[v]=max({ans[v],t1.query(1,l[v],r[v]),t2.query(1,l[v],r[v])});
	}
	for(int i=1;i<=q;i++)cout<<ans[i]<<"\n";
  }
```
