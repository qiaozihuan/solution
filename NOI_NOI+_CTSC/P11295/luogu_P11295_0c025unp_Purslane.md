# Solution

~~这几天每天都要写一遍主席树，感觉可以自封“主席树仙人”了。~~

首先，考虑每个节点的虫子会被哪些蜻蜓吃掉，显然可以用主席树求出**能吃到该节点虫子的蜻蜓的最大时间序**，设为 $m_u$。

对于每个节点，设 $t_u = \max_{v \text{ is } u\text{'s ancestor},s_v=s_u} m_v$，则这个节点可以给**落点在子树中**，**时间在 $(t_u,m_u]$ 中的蜻蜓提供新的食用种类**。

发现这个问题是二维偏序，直接扫描线即可。

复杂度 $O(n \log n)$。

```cpp
#include<bits/stdc++.h>
#define ffor(i,a,b) for(int i=(a);i<=(b);i++)
#define roff(i,a,b) for(int i=(a);i>=(b);i--)
using namespace std;
const int MAXN=2e5+10,MAXM=2e6+10;
int n,q,tot,sze[MAXN],ans[MAXM],b[MAXN],s[MAXN],h[MAXM],dfn[MAXN],lst[MAXN],anc[MAXN],occ[MAXN];
vector<int> G[MAXN];
vector<pair<int,pair<int,int>>> upd[MAXN];
vector<int> qr[MAXN];
void dfs(int u,int f) {
	dfn[u]=++tot,sze[u]=1;
	for(auto v:G[u]) if(v!=f) dfs(v,u),sze[u]+=sze[v];
	return ;
}
void get(int u,int f) {
	anc[u]=occ[s[u]],occ[s[u]]=u;
	if(lst[anc[u]]<lst[u]) upd[dfn[u]].push_back({1,{lst[anc[u]]+1,lst[u]}}),upd[dfn[u]+sze[u]].push_back({-1,{lst[anc[u]]+1,lst[u]}});
	else lst[u]=lst[anc[u]];
	for(auto v:G[u]) if(v!=f) get(v,u);
	occ[s[u]]=anc[u];
	return ;
}
namespace SSGT {
	#define mid (l+r>>1)
	const int MAXK=5e7+10;
	int tot,ls[MAXK],rs[MAXK],cnt[MAXK],rt[MAXN],lim;
	int copy(int u) {return ++tot,ls[tot]=ls[u],rs[tot]=rs[u],cnt[tot]=cnt[u],tot;}
	void update(int &u,int l,int r,int pos) {
		if(u<=lim) u=copy(u);
		cnt[u]++;
		if(l==r) return ;
		if(pos<=mid) update(ls[u],l,mid,pos);
		else update(rs[u],mid+1,r,pos);
		return ;
	}
	int bfind(int u1,int u2,int l,int r,int lim) {
		if(l==r) return l;
		if(cnt[ls[u2]]-cnt[ls[u1]]>=lim) return bfind(ls[u1],ls[u2],l,mid,lim);
		return bfind(rs[u1],rs[u2],mid+1,r,lim-cnt[ls[u2]]+cnt[ls[u1]]);
	}
	void init(void) {
		ffor(i,1,q) qr[dfn[h[i]]].push_back(i);
		ffor(i,1,n) {
			rt[i]=rt[i-1],lim=tot;
			for(auto id:qr[i]) update(rt[i],1,q,id);
		}
		ffor(i,1,n) if(b[i]) lst[i]=bfind(rt[dfn[i]-1],rt[dfn[i]+sze[i]-1],1,q,b[i]);
		return ;
	}
};
int tr[MAXM];
void update(int pos,int v) {
	while(pos<=q) tr[pos]+=v,pos+=pos&-pos;
	return ;	
}
int query(int pos) {
	int ans=0;
	while(pos) ans+=tr[pos],pos-=pos&-pos;
	return ans;
}
int main() {
	ios::sync_with_stdio(false),cin.tie(0),cout.tie(0);
	cin>>n>>q;
	ffor(i,1,n) cin>>b[i];
	ffor(i,1,n) cin>>s[i];
	ffor(i,1,q) cin>>h[i];
	ffor(i,1,n-1) {
		int u,v;
		cin>>u>>v,G[u].push_back(v),G[v].push_back(u);	
	}
	dfs(1,0);
	SSGT::init();
	get(1,0);
	ffor(i,1,n) {
		for(auto pr:upd[i]) {
			int v=pr.first,l=pr.second.first,r=pr.second.second;
			update(l,v),update(r+1,-v);
		}
		for(auto id:qr[i]) ans[id]=query(id);
	}
	ffor(i,1,q) cout<<ans[i]<<' ';
	return 0;
}
```
