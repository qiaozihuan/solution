[Ljd](https://www.luogu.com.cn/user/737575) 推荐的简单题，但是我居然挂了 3 发。

方便起见，钦定任意度数大于 $1$ 的结点为根。

若叶结点数为奇，则为 $-1$。

若叶结点数为偶，易证必定有一种合法方案。

可以贪心地清理使得：

- 对于子树内叶结点数为奇的 $u$，其与父亲的连边被清理一次。

- 对于子树内叶结点数为偶的 $u$（$u\neq \text{root}$），其与父亲的连边被清理二次。

故最小费用为边数与子树内叶结点数为偶的非根结点数量之和。

容易使用数据结构维护维护。

时间复杂度 $\mathcal{O}(n\log^2 n)$（树链剖分+线段树）或 $\mathcal{O}(n\log n)$（Link-Cut Tree）。

:::success[P6805.cpp - [CEOI 2020] 春季大扫除（树剖）]
```cpp line-numbers
#include<bits/stdc++.h>
using namespace std;
const int maxn=1e5+10;
int dfn[maxn],siz[maxn],pos[maxn],root,idx;
int fath[maxn],son[maxn],head[maxn],n,q;
int dp[maxn],leaf[maxn],deg[maxn],dep[maxn];
int vis[maxn],ver[maxn],sum[maxn<<2],tag[maxn<<2];
vector<int>edge[maxn];
inline void dfs1(int u,int dad){
	fath[u]=dad; siz[u]=1;
	dep[u]=dep[dad]+1;
	dp[u]=leaf[u]=(edge[u].size()==1);
	for(int v:edge[u]){
		if(v!=dad){
			dfs1(v,u);
			siz[u]+=siz[v],dp[u]+=dp[v];
			if(siz[v]>siz[son[u]]) son[u]=v;
		}
	}
}
inline void dfs2(int u,int hd){
	head[u]=hd;
	dfn[u]=++idx;
	pos[idx]=u;
	if(son[u]) dfs2(son[u],hd);
	for(int v:edge[u]){
		if(v!=fath[u] and v!=son[u]){
			dfs2(v,v);
		}
	}
}
inline void addtag(int p,int pl,int pr){
	tag[p]^=1; sum[p]=(pr-pl+1)-sum[p];
}
inline void pushdown(int p,int pl,int pr){
	if(tag[p]){
		int mid=(pl+pr)>>1;
		addtag(p<<1,pl,mid);
		addtag(p<<1|1,mid+1,pr);
		tag[p]=0;
	}
}
inline void build(int p,int pl,int pr){
	if(pl==pr){
		sum[p]=((dp[pos[pl]]&1^1) and pl!=1?1:0);
		return;
	}
	int mid=(pl+pr)>>1;
	build(p<<1,pl,mid); 
	build(p<<1|1,mid+1,pr);
	sum[p]=sum[p<<1]+sum[p<<1|1];
}
inline void update(int l,int r,int p,int pl,int pr){
	if(l<=pl and pr<=r){addtag(p,pl,pr);return;}
	int mid=(pl+pr)>>1;
	pushdown(p,pl,pr);
	if(l<=mid) update(l,r,p<<1,pl,mid);
	if(r>mid) update(l,r,p<<1|1,mid+1,pr);
	sum[p]=sum[p<<1]+sum[p<<1|1];
}
inline void change(int u){
	while(head[u]!=head[root]){
		update(dfn[head[u]],dfn[u],1,1,n);
		u=fath[head[u]];
	}
	if(u!=root) update(dfn[root]+1,dfn[u],1,1,n);
}
int main(){
	ios::sync_with_stdio(0);
	cin.tie(0); cout.tie(0);
	cin>>n>>q;
	int u,v;
	for(int i=1;i<n;i++){
		cin>>u>>v;
		deg[u]++,deg[v]++;
		edge[u].push_back(v);
		edge[v].push_back(u);
	}
	for(int i=1;i<=n;i++){
		if(deg[i]>1) root=i;
	}
	dfs1(root,0);
	dfs2(root,root);
	build(1,1,n);
	for(int i=1;i<=q;i++){
		int d;cin>>d;
		int cnt=dp[root]+d;
		for(int j=1;j<=d;j++){
			cin>>ver[j];
			if(leaf[ver[j]] and !vis[ver[j]]){
				cnt--,vis[ver[j]]=1;
			}
			else change(ver[j]);
		}
		cout<<(cnt&1?-1:sum[1]+n+d-1)<<"\n";
		for(int j=d;j>=1;j--){
			if(leaf[ver[j]] and vis[ver[j]]){
				vis[ver[j]]=0;
			}
			else change(ver[j]);
		}
	}
	return 0;
}
```
:::
