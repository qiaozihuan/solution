首先 $\text{dis}(i,j)=dep_{i}+dep_{j}-2dep_{\text{lca}(i,j)}$。

考虑新添加一个点的贡献。首先有基础贡献 $pre$（即之前所有点的深度和）和 $dep_x\times cnt$（即该点深度与之前点数的乘积）。接着考虑 $dep_{\text{lca}(i,j)}$，不难发现本质上就是 $x$ 到根的路径上每个点目前子树中点数之和。

问题转化为链加链查询，可以使用树剖在 $O(n\log^2n)$ 的时间内解决。（也可以线段树维护前缀和差分标记做到 $O(n\log n)$）

```cpp
#include <bits/stdc++.h>
#define int long long
#define mid ((l+r)>>1)
using namespace std;
int a[1000005];
struct sgt{
	int f[1000005],lzt[1000005],siz[1000005];
	void pushdown(int i){
		f[i*2]+=lzt[i]*siz[i*2];
		f[i*2+1]+=lzt[i]*siz[i*2+1];
		lzt[i*2]+=lzt[i];
		lzt[i*2+1]+=lzt[i];
		lzt[i]=0;
	}
	void build(int i,int l,int r){
		if(l==r){
			siz[i]=a[l];
			return ;
		}
		build(i*2,l,mid),build(i*2+1,mid+1,r);
		siz[i]=siz[i*2]+siz[i*2+1];
	}
	void change(int i,int l,int r,int ql,int qr,int cg){
		if(ql<=l&&r<=qr){
			f[i]+=siz[i]*cg;
			lzt[i]+=cg;
			return ;
		}
		pushdown(i);
		if(ql<=mid) change(i*2,l,mid,ql,qr,cg);
		if(qr>mid) change(i*2+1,mid+1,r,ql,qr,cg);
		f[i]=f[i*2]+f[i*2+1]; 
	}
	int qry(int i,int l,int r,int ql,int qr){
		if(ql<=l&&r<=qr) return f[i];
		if(ql>r||qr<l) return 0;
		pushdown(i);
		return qry(i*2,l,mid,ql,qr)+qry(i*2+1,mid+1,r,ql,qr);
	}
}tree;
vector<int> chain[100005];
vector<pair<int,int>> vc[100005];
int dep[100005],cnt,tot,hson[100005],siz[100005],f[100005],bel[100005],dfn[100005],up[100005],n;
void dfs(int now,int fa){
	f[now]=fa;
	siz[now]=1;
	for(auto v:vc[now]){
		if(v.first==fa) continue;
		dep[v.first]=dep[now]+v.second;
		up[v.first]=v.second;
		dfs(v.first,now);
		if(siz[v.first]>siz[hson[now]]) hson[now]=v.first;
		siz[now]+=siz[v.first];
	}
}
void getchain(int now,int fa,int tp){
	if(!tp){
		tot++;
		bel[now]=tot;
	}
	else bel[now]=bel[fa];
	chain[bel[now]].push_back(now);
	dfn[now]=++cnt;
	a[dfn[now]]=up[now];
	if(hson[now]) getchain(hson[now],now,1);
	for(auto v:vc[now]){
		if(v.first==fa||v.first==hson[now]) continue;
		getchain(v.first,now,0);
	}
}
void Change(int now,int cg){
	while(now!=0){
		tree.change(1,1,n,dfn[chain[bel[now]][0]],dfn[now],cg);
		now=f[chain[bel[now]][0]];
	}
}
int Qry(int now){
	int ans=0;
	while(now!=0){
		ans+=tree.qry(1,1,n,dfn[chain[bel[now]][0]],dfn[now]);
		now=f[chain[bel[now]][0]];
	}
	return ans;
}
signed main(){
	int q; cin>>n>>q;
	for(int i=1;i<n;i++){
		int a,b,c; cin>>a>>b>>c;
		vc[a].push_back(make_pair(b,c));
		vc[b].push_back(make_pair(a,c));
	}
	dfs(1,0);
	getchain(1,0,0);
	tree.build(1,1,n);
	Change(1,1);
	int totdep=0,ans=0;
	for(int i=1;i<=q;i++){
		int k; cin>>k;
		ans+=totdep+i*dep[k];
		ans-=2*Qry(k);
		Change(k,1);
		totdep+=dep[k];
		cout<<ans*2<<"\n";
	}
	return 0;
}
```
