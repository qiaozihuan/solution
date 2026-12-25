来个抛弃大脑的 `dp` 做法。

## 思路分析：

首先非常显然的性质：从 $1$ 一路从上往下跳到 $u$，要么直接往 $u$ 所在的子树跳，要么跳到 $u$ 的某个祖先 $v$ 的最近白色后代再跳回 $u$ 所在子树。因为在别的子树中跳多次无意义，而跳到黑色点或更深的白色点不优于上述方式。

因此我们的过程只跟深度相关联，而跳到最近白色后代的情况通过求等效距离可以归类到某个深度的祖先上，于是记 $f_u$ 为 $u$ 的答案，$g_d$ 为深度（或等效深度）为 $d$ 的点的最小答案，直接转移是 $O(nk)$ 的，显然可以线段树优化到 $O(n\log n)$，同时在回溯时记得复原。

## AC Code：

```cpp
#include<bits/stdc++.h>
#define pb push_back
#define pii pair<int,int>
#define fi first
#define se second
using namespace std;
const int N=5e5+10,inf=1e9;
void Min(int&x,int y){y<x&&(x=y,0);}
int n,m,k,d[N],dp[N];
string s;
vector<int>e[N];
pii mn[N][2];
void dfs1(int u,int fa){
	mn[u][0]=mn[u][1]={inf,0};
	if(s[u]=='1')mn[u][0]={d[u],u};
	for(int i=0;i<e[u].size();i++){
		int v=e[u][i];if(v==fa)continue;
		d[v]=d[u]+1,dfs1(v,u);
		m=max(d[v],m);
		if(mn[v][0]<mn[u][1])mn[u][1]=mn[v][0];
		if(mn[u][1]<mn[u][0])swap(mn[u][1],mn[u][0]);
	}
}
#define mid ((l+r)>>1)
#define ls (p<<1)
#define rs (ls|1)
int tr[N<<2];
void build(int p,int l,int r){
	tr[p]=inf;if(l==r)return;
	build(ls,l,mid),build(rs,mid+1,r);
}
void upd(int p,int l,int r,int x,int y){
	if(x<0||x>m)return;
	if(l==r)return tr[p]=y,void();
	if(x<=mid)upd(ls,l,mid,x,y);
	else upd(rs,mid+1,r,x,y);
	tr[p]=min(tr[ls],tr[rs]);
}
int qry(int p,int l,int r,int L,int R){
	if(r<L||l>R)return inf;
	if(L<=l&&r<=R)return tr[p];
	return min(qry(ls,l,mid,L,R),qry(rs,mid+1,r,L,R));
}
void dfs2(int u,int fa){
	if(d[u]==0)dp[u]=0;
    else dp[u]=qry(1,0,m,d[u]-k,d[u]-1)+'1'-s[u];
	upd(1,0,m,d[u],dp[u]);
	for(int i=0;i<e[u].size();i++){
		int v=e[u][i];if(v==fa)continue;
		int h=(mn[u][0].se==v?mn[u][1].fi:mn[u][0].fi);
		int w=qry(1,0,m,h-k,h-1);
		int lst=qry(1,0,m,2*d[u]-h,2*d[u]-h);
		if(lst>w)upd(1,0,m,2*d[u]-h,w);
		dfs2(v,u);
		if(lst>w)upd(1,0,m,2*d[u]-h,lst);
	}
	upd(1,0,m,d[u],inf);
}
void solve(){
	cin>>n>>k>>s,s=' '+s,s[1]='1';
	for(int i=1;i<=n;i++)e[i].clear();
	for(int i=1,u,v;i<n;i++)
		cin>>u>>v,e[u].pb(v),e[v].pb(u);
	m=0;
	dfs1(1,0);
	build(1,0,m);
	dfs2(1,0);
	for(int i=2;i<=n;i++)
		cout<<dp[i]<<" \n"[i==n];
}
signed main(){
	ios::sync_with_stdio(0);
	cin.tie(0);cout.tie(0);
	int T;cin>>T;while(T--)solve();
	return 0;
}

```
