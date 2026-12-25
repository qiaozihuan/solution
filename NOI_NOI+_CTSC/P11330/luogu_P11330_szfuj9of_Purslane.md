# Solution

本题即维护一棵树，可以加减关键点，改变边权，求一个点到最近的关键点的距离。

有一个比较显然的点分树 + 线段树 + `multiset` 的做法，但是看起来常数巨大且无脑，复杂度是 $O(n \log^2 n)$ 但是……难写。

**如果强制限制关键点必须在查询点的子树中**，比较简单，开一棵线段树维护**所有关键点的深度**，修改边权的时候区间加减，查询的时候询问区间最小值即可。

对于子树外的点，考虑枚举它和询问点 $u$ 的 LCA，同时进行轻重链剖分，得到下图结构：

![](https://s21.ax1x.com/2024/12/23/pAXRtn1.png)

发现我们需要维护一个点所有轻子树中关键点距离的最小值 $v_i$。（修改一条边，只会对 $O(\log n)$ 个 $v$ 产生修改。）

用线段树维护 $v_i - dep_i$，发现只有单点修改和区间加减，询问区间最小值，能做！

复杂度 $O(n \log^2 n)$。

```cpp
#include<bits/stdc++.h>
#define int long long
#define ffor(i,a,b) for(int i=(a);i<=(b);i++)
#define roff(i,a,b) for(int i=(a);i>=(b);i--)
using namespace std;
const int MAXN=100000+10,INF=0x3f3f3f3f3f3f3f3f;
int n,q,sze[MAXN],son[MAXN],rev[MAXN],fa[MAXN],dep[MAXN],top[MAXN],dfn[MAXN],tot,fval[MAXN];
vector<pair<int,int>> G[MAXN];
void dfs1(int u,int f) {
	fa[u]=f,sze[u]=1;
	for(auto pr:G[u]) {
		int v=pr.first,w=pr.second;
		if(v==f) continue ;
		fval[v]=w,dep[v]=dep[u]+w,dfs1(v,u),sze[u]+=sze[v];
		if(sze[v]>sze[son[u]]) son[u]=v;
	}
	return ;
}
void dfs2(int u) {
	dfn[u]=++tot,rev[tot]=u;
	if(son[u]) top[son[u]]=top[u],dfs2(son[u]);
	for(auto pr:G[u]) {
		int v=pr.first,w=pr.second;
		if(v==fa[u]||v==son[u]) continue ;
		top[v]=v,dfs2(v);
	}
	return ;
}
int tr[MAXN];
void update(int pos,int v) {while(pos<=n) tr[pos]+=v,pos+=pos&-pos;return ;}
int query(int pos) {int ans=0;while(pos) ans+=tr[pos],pos-=pos&-pos;return ans;}
struct SEG {
	vector<int> mn,tag;
	void init(void) {
		return mn.resize(4*n+5),tag.resize(4*n+5),void();
	}
	#define lson (k<<1)
	#define rson (k<<1|1)
	#define mid (l+r>>1)
	void push_down(int k,int l,int r) {
		return tag[lson]+=tag[k],tag[rson]+=tag[k],mn[lson]+=tag[k],mn[rson]+=tag[k],tag[k]=0,void();	
	}
	void modify(int k,int l,int r,int pos,int v) {
		if(l==r) return mn[k]=v,void();
		push_down(k,l,r);
		if(pos<=mid) modify(lson,l,mid,pos,v);
		else modify(rson,mid+1,r,pos,v);
		return mn[k]=min(mn[lson],mn[rson]),void();
	}
	void update(int k,int l,int r,int x,int y,int v) {
		if(x<=l&&r<=y) return mn[k]+=v,tag[k]+=v,void();
		push_down(k,l,r);
		if(x<=mid) update(lson,l,mid,x,y,v);
		if(y>mid) update(rson,mid+1,r,x,y,v);	
		return mn[k]=min(mn[lson],mn[rson]),void();
	}
	int query(int k,int l,int r,int x,int y) {
		if(x>y) return INF;
		if(x<=l&&r<=y) return mn[k];
		push_down(k,l,r);
		if(y<=mid) return query(lson,l,mid,x,y);
		if(x>mid) return query(rson,mid+1,r,x,y);
		return min(query(lson,l,mid,x,y),query(rson,mid+1,r,x,y));	
	}
}s1,s2;
int cnt,flg[MAXN];
int cdep(int u) {return dep[u]+query(dfn[u]);}
int calc(int u,int fbd) {
	if(fbd==0) return s1.query(1,1,n,dfn[u],dfn[u]+sze[u]-1)-cdep(u);
	return min(s1.query(1,1,n,dfn[u],dfn[fbd]-1),s1.query(1,1,n,dfn[fbd]+sze[fbd],dfn[u]+sze[u]-1))-cdep(u);	
}
int Query(int u) {
	if(!cnt) return -1;
	int ou=u,ans=calc(u,0),val=cdep(u);
	while(u) {
		ans=min(ans,s2.query(1,1,n,dfn[top[u]],dfn[u])+val);
		u=top[u];
		if(u!=1) ans=min(ans,calc(fa[u],u)+val-cdep(fa[u])),u=fa[u];
		else break ;
	}
	return ans;
}
void renew(int u) {
	if(!u) return ;
	return s2.modify(1,1,n,dfn[u],calc(u,son[u])-cdep(u)),renew(fa[top[u]]),void();
}
signed main() {
	ios::sync_with_stdio(false),cin.tie(0),cout.tie(0);
	cin>>n>>q;
	ffor(i,1,n-1) {
		int u,v,w;
		cin>>u>>v>>w;
		G[u].push_back({v,w}),G[v].push_back({u,w});
	}
	dfs1(1,0),top[1]=1,dfs2(1);
	s1.init(),s2.init();
	ffor(i,1,n) s1.modify(1,1,n,i,INF),s2.modify(1,1,n,i,INF);
	ffor(i,1,q) {
		int op;
		cin>>op;
		if(op==2) {
			int u;
			cin>>u;
			if(flg[u]) cnt--,flg[u]=0,s1.modify(1,1,n,dfn[u],INF);
			else cnt++,flg[u]=1,s1.modify(1,1,n,dfn[u],cdep(u));
			renew(u);
		}
		else if(op==1) {
			int u;
			cin>>u,cout<<Query(u)<<'\n';
		}
		else {
			int a,b,w;
			cin>>a>>b>>w;
			if(fa[a]==b) swap(a,b);
			s2.update(1,1,n,dfn[b],dfn[b]+sze[b]-1,fval[b]-w);
			update(dfn[b],w-fval[b]),update(dfn[b]+sze[b],fval[b]-w);
			s1.update(1,1,n,dfn[b],dfn[b]+sze[b]-1,w-fval[b]),fval[b]=w;
			renew(a);
		}
	}
	return 0;
}
```
