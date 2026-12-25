怎么全都是吉司机，这是历史最值板子啊。

显然可以只考虑 $x<y$ 的 $h_x-h_y$，然后 $h$ 数组全取反再做一遍即可。

我们对 $y$ 扫描线，开一棵线段树，位置 $i$ 上需要存储 $x=i$ 时考虑过的最大 $h_x-h_y$。

$x$ 的贡献直接 $x+a_x,x+b_x+1$ 时分别单点修为 $h_x$ 和负无穷。$y$ 的贡献对于区间 $[y-b_y,y-a_y]$ 先区间减 $h_y$，然后更新历史最大值，然后区间加回 $h_y$ 即可。

这样询问很简单，在 $r$ 处查询线段树 $[l,r]$ 的历史最大值即可。

时间复杂度 $O(n\operatorname{log}n)$。

:::info[code]{open}
```cpp
#include<bits/stdc++.h>
using namespace std;
int n,m,h[200010],a[200010],b[200010];
struct query{int l,r,id;};
vector<query> q[200010];
vector<int> in[400010],out[400010];
int ans[200010];
struct segt{
	int l,r,mx,hmx,laz,hlaz,flg;
}t[800010];
void pushup(int p){
	t[p].mx=max(t[p*2].mx,t[p*2+1].mx);
	t[p].hmx=max(t[p*2].hmx,t[p*2+1].hmx);
}
void upd(int p,int laz,int hlaz,int flg){
	if(flg) t[p].hmx=max(t[p].hmx,t[p].mx+hlaz);
	if(flg) t[p].hlaz=max(t[p].hlaz,t[p].laz+hlaz);
	t[p].mx+=laz,t[p].laz+=laz,t[p].flg|=flg;
}
void pushdown(int p){
	upd(p*2,t[p].laz,t[p].hlaz,t[p].flg);
	upd(p*2+1,t[p].laz,t[p].hlaz,t[p].flg);
	t[p].laz=t[p].flg=0,t[p].hlaz=-1e9;
}
void build(int p,int l,int r){
	t[p].l=l,t[p].r=r,t[p].mx=t[p].hmx=-1e9,t[p].laz=t[p].flg=0,t[p].hlaz=-1e9;
	if(l==r) return;
	int mid=l+r>>1;
	build(p*2,l,mid),build(p*2+1,mid+1,r);
}
void modi(int p,int x,int k){
	int pl=t[p].l,pr=t[p].r;
	if(pl==pr) return t[p].mx=k,void();
	int mid=pl+pr>>1;
	pushdown(p);
	if(x<=mid) modi(p*2,x,k);
	else modi(p*2+1,x,k);
	pushup(p);
}
void add(int p,int l,int r,int k){
	int pl=t[p].l,pr=t[p].r;
	if(l<=pl&&pr<=r) return upd(p,k,0,0),void();
	int mid=pl+pr>>1;
	pushdown(p);
	if(l<=mid) add(p*2,l,r,k);
	if(r>mid) add(p*2+1,l,r,k);
	pushup(p);
}
void chkh(int p,int l,int r){
	int pl=t[p].l,pr=t[p].r;
	if(l<=pl&&pr<=r) return upd(p,0,0,1),void();
	int mid=pl+pr>>1;
	pushdown(p);
	if(l<=mid) chkh(p*2,l,r);
	if(r>mid) chkh(p*2+1,l,r);
	pushup(p);
}
int queryh(int p,int l,int r){
	int pl=t[p].l,pr=t[p].r;
	if(l<=pl&&pr<=r) return t[p].hmx;
	int mid=pl+pr>>1,res=-1e9;
	pushdown(p);
	if(l<=mid) res=max(res,queryh(p*2,l,r));
	if(r>mid) res=max(res,queryh(p*2+1,l,r));
	pushup(p);
	return res;
}
void solve(){
	build(1,1,n);
	for(int i=1;i<=n;i++){
		for(int x:in[i]) modi(1,x,h[x]);
		for(int x:out[i]) modi(1,x,-1e9);
		int l=max(1,i-b[i]),r=i-a[i];
		if(l<=r) add(1,l,r,-h[i]),chkh(1,l,r),add(1,l,r,h[i]);
		for(query t:q[i]) ans[t.id]=max(ans[t.id],queryh(1,t.l,t.r));
	}
}
int main(){
	ios::sync_with_stdio(false); cin.tie(nullptr);
	cin>>n;
	for(int i=1;i<=n;i++) cin>>h[i]>>a[i]>>b[i],in[i+a[i]].push_back(i),out[i+b[i]+1].push_back(i);
	cin>>m;
	for(int i=1,x,y;i<=m;i++) cin>>x>>y,q[y].push_back({x,y,i}),ans[i]=-1;
	solve();
	for(int i=1;i<=n;i++) h[i]=-h[i];
	solve();
	for(int i=1;i<=m;i++) cout<<ans[i]<<'\n';
	return 0;
}
```
:::
