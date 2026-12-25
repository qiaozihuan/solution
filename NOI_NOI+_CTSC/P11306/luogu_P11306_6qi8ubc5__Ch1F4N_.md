考虑一下判定一个子树 $u$ 合法的充要条件。

首先 $u$ 子树内所有点都应该合法。

然后 $a_u$ 应该大于等于 $u$ 左子树内最大值，小于等于 $u$ 右子树内最小值。这里的最大最小是理论上的，也就是从左子树根一直向右走走到的点与从右子树根一直向左走走到的点。

结合两个判定法则，我们给出 $vis_u$ 在 $a_u$ 满足其大于等于 $u$ 左子树内最大值，小于等于 $u$ 右子树内最小值时为 $1$，否则为 $0$。那么一个子树合法等价于 $\sum_{v \in sub_u} vis_v = sz_u$。

再次注意到，一个点 $v$ 至多作为两个 $u$ 的左子树最大值或右子树最小值，因为一个点只会贡献到其父亲与其向上的极长同向链顶的父亲。

剩下的是简单的，不妨 $val_u = sz_u - \sum_{v \in sub_u} vis_v$，那么一个点 $u$ 合法（$vis_u = 1$）产生的影响就是其到祖先链上所有点 $val_u \gets val_u - 1$，修改时把会影响到的点（根据上文的分析至多只有 $3$ 个）的贡献暴力踢掉修改完再加回来，查询就是查询最小值是否为 $0$ 以及最小值个数，容易在树剖结构上维护以上信息，于是做到了 $O((n+m) \log^2 n)$。


```cpp
#include<bits/stdc++.h>
using namespace std;
const int maxn = 2e5+115;
int n,m;
int lsmx[maxn],rsmi[maxn];
vector<int> jump[maxn];
int ls[maxn],rs[maxn];
int fa[maxn];
int dfn[maxn],dfncnt,node[maxn];
int sz[maxn],son[maxn];
int top[maxn];
int a[maxn];
pair<int,int> tr[maxn<<2];//(val,cnt)
int tag[maxn<<2];
bool chk(int u){
	if(lsmx[u]!=0){
		if(a[lsmx[u]]>a[u]) return false;
	}
	if(rsmi[u]!=0){
		if(a[rsmi[u]]<a[u]) return false;
	}
	return true;
}
void pushdown(int cur){
	if(tag[cur]!=0){
		tr[cur<<1].first+=tag[cur];
		tag[cur<<1]+=tag[cur];
		tr[cur<<1|1].first+=tag[cur];
		tag[cur<<1|1]+=tag[cur];
		tag[cur]=0;	
	}
}
void pushup(int cur){
	if(tr[cur<<1].first!=tr[cur<<1|1].first) tr[cur]=min(tr[cur<<1],tr[cur<<1|1]);
	else{
		tr[cur].first=tr[cur<<1].first;
		tr[cur].second=tr[cur<<1].second+tr[cur<<1|1].second;
	}
}
void build(int cur,int lt,int rt){
	if(lt==rt){
		tr[cur]=make_pair(sz[node[lt]],1);
		return ;
	}
	int mid=(lt+rt)>>1;
	build(cur<<1,lt,mid);
	build(cur<<1|1,mid+1,rt);
	pushup(cur);
}
void add(int cur,int lt,int rt,int l,int r,int c){
	if(rt<l||r<lt) return ;
	if(l<=lt&&rt<=r){
		tr[cur].first+=c;
		tag[cur]+=c;
		return ;
	}
	int mid=(lt+rt)>>1;
	pushdown(cur);
	add(cur<<1,lt,mid,l,r,c);
	add(cur<<1|1,mid+1,rt,l,r,c);
	pushup(cur);
}
void addlist(int u,int c){
	while(top[u]!=0){
		add(1,1,n,dfn[top[u]],dfn[u],c);
		u=fa[top[u]];
	}
}
void dfs1(int u){
	sz[u]=1;
	if(ls[u]!=0){
		dfs1(ls[u]);
		fa[ls[u]]=u;
		if(sz[ls[u]]>sz[son[u]]) son[u]=ls[u];
		sz[u]+=sz[ls[u]];
	}
	if(rs[u]!=0){
		dfs1(rs[u]);
		fa[rs[u]]=u;
		if(sz[rs[u]]>sz[son[u]]) son[u]=rs[u];
		sz[u]+=sz[rs[u]];
	}
	if(ls[u]!=0){
		lsmx[u]=ls[u];
		while(rs[lsmx[u]]!=0) lsmx[u]=rs[lsmx[u]];
		jump[lsmx[u]].push_back(u);
	}	
	if(rs[u]!=0){
		rsmi[u]=rs[u];
		while(ls[rsmi[u]]!=0) rsmi[u]=ls[rsmi[u]];
		jump[rsmi[u]].push_back(u);
	}
}
void dfs2(int u,int tp){
	top[u]=tp;
	dfn[u]=++dfncnt;
	node[dfncnt]=u;
	if(son[u]!=0) dfs2(son[u],tp);
	if(ls[u]!=0&&ls[u]!=son[u]) dfs2(ls[u],ls[u]);
	if(rs[u]!=0&&rs[u]!=son[u]) dfs2(rs[u],rs[u]);
}
void Ins(int u){
	if(chk(u)==true) addlist(u,-1);
}
void Del(int u){
	if(chk(u)==true) addlist(u,1);
}
int main(){
	ios::sync_with_stdio(0);
	cin.tie(0),cout.tie(0);
	cin>>n>>m;
	for(int i=1;i<=n;i++) cin>>ls[i]>>rs[i];
	for(int i=1;i<=n;i++) cin>>a[i];
	dfs1(1);
	dfs2(1,1);
	build(1,1,n);
	for(int i=1;i<=n;i++) Ins(i);
	while(m--){
		int x,v;
		cin>>x>>v;
		Del(x);
		for(int y:jump[x]) Del(y);
		a[x]=v;
		Ins(x);
		for(int y:jump[x]) Ins(y);
		cout<<(tr[1].first!=0?0:tr[1].second)<<'\n';
	}
	return 0;
}
```
