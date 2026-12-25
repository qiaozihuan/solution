求割边，但是 16 MB。

我们不能将图建出用 Tarjan 算法了。

那怎么办呢。

首先，求割边不建生成树就是找~~粑粑~~。

就连 $O(m)$ 空间的 Tarjan 也是变相的有个生成树。

建树空间是 $O(n)$ 的。

接着对于每条非树边 $(u,v)$，我们发现在原树上路径 $(u,v)$ 上的边一定不是割边，可以标记舍去。

那怎么维护这个操作呢，现在分为了三种方法。

## 法一，读入查找，树上差分

我们建好树后，对标准输入进行查找，就可以二次读入。

这样直接树上差分即可。

但我并不会对标准输入进行查找，并且这样有点卡常。

只能用在线 LCA。

时间复杂度 $O(n+m\log n)$。

## 法二，排除状态，树上差分

我们建好树后，发现我们对非树边，也只有任意生成树的非树边有用。

具体可以这样解释。

可以证明一个有 $k$ 条边环上的 $k-1$ 条边的贡献能够覆盖剩下 $1$ 条边的贡献。

于是代码就简单了。

可以用离线 LCA。

用树剖 LCA，时间复杂度 $O(n\log n+m)$。

用离线的 Tarjan LCA，时间复杂度 $O(n+m)$。

```cpp
#include<bits/stdc++.h>
using namespace std;
int n,m;
int head[100010],to[200010],nxt[200010],tot;
inline void add(int u,int v){
	to[++tot]=v;
	nxt[tot]=head[u];
	head[u]=tot;
}
int fa[100010];
inline int find(int x){
	if(fa[x]==x) return x;
	return fa[x]=find(fa[x]);
}
int Fa[100010];
inline int Find(int x){
	if(Fa[x]==x) return x;
	return Fa[x]=Find(Fa[x]);
}
pair<int,int>t[100010];
int tt;
int c[100010];
int fA[100010],son[100010],siz[100010],dep[100010];
void dfs(int x,int f){
	fA[x]=f,siz[x]=1;
	for(int i=head[x];i;i=nxt[i]){
		if(to[i]==f) continue;
		dep[to[i]]=dep[x]+1;
		dfs(to[i],x);
		siz[x]+=siz[to[i]];
		if(siz[son[x]]<siz[to[i]]) son[x]=to[i];
	}
}
int top[100010];
void dfs2(int x,int t){
	top[x]=t;
	if(!son[x]) return;
	dfs2(son[x],t);
	for(int i=head[x];i;i=nxt[i]){
		if(to[i]==son[x] || to[i]==fA[x]) continue;
		dfs2(to[i],to[i]);
	}
}
inline int lca(int u,int v){
	while(top[u]!=top[v]){
		if(dep[top[u]]<dep[top[v]]) swap(u,v);
		u=fA[top[u]];
	}
	return dep[u]<dep[v] ? u : v;
}
void dfs3(int x,int fa){
	for(int i=head[x];i;i=nxt[i]){
		if(to[i]==fa) continue;
		dfs3(to[i],x);
		c[x]+=c[to[i]];
	}
}
int main() {
	ios::sync_with_stdio(0);
	cin>>n>>m;
	for(int i=1;i<=n;i++) fa[i]=Fa[i]=i;
	for(int i=1;i<=m;i++){
		int u,v;
		cin>>u>>v;
		if(find(u)==find(v)){if(Find(u)!=Find(v)) Fa[Find(u)]=Find(v),t[++tt]={u,v};}
		else add(u,v),add(v,u),fa[find(u)]=find(v);
	}
	for(int i=1;i<=n;i++) if(find(i)==i) dfs(i,0),dfs2(i,i);
	for(int i=1;i<=tt;i++) c[t[i].first]++,c[t[i].second]++,c[lca(t[i].first,t[i].second)]-=2;
	for(int i=1;i<=n;i++) if(find(i)==i) dfs3(i,0);
	for(int i=1;i<=n;i++) if(fA[i] && !c[i]) cout<<i<<" "<<fA[i]<<"\n";
	return 0;
}
```

## 法三，随机化

我们建好树后，还是在树上标记。

平常就得用树上差分，但是这边直接尝试**和哈希**。

建立一个权值数组 $w$。

对于非树边 $(u,v)$，我们随机一个值 $R$，使 $w_u$ 加上 $R$，$w_v$ 减去 $R$。

这样，这条边的贡献会在 $(u,v)$ 的 LCA 的地方变为 $0$。

并且因为用了随机化，所以在 $(u,v)$ 的 LCA 的子树里，只要被作多次贡献的权值基本不会为 $0$。

所以说最后将每个节点的 $w$ 的子树和统计。

如果 $x$ 子树和为 $0$，说明没有作用于 $(x,fa_x)$ 这条边的非树边，所以可以直接统计。

时间复杂度 $O(n+m)$ 与 Tarjan 求割边一样。

代码也比前两种短了很多。

代码。

```cpp
#include<bits/stdc++.h>
using namespace std;
int n,m;
int head[100010],to[200010],nxt[200010],tot;
inline void add(int u,int v){
	to[++tot]=v;
	nxt[tot]=head[u];
	head[u]=tot;
}
int fa[100010];
inline int find(int x){
	if(fa[x]==x) return x;
	return fa[x]=find(fa[x]);
}
long long c[100010];
int f[100010];
void dfs3(int x,int fa){
	f[x]=fa;
	for(int i=head[x];i;i=nxt[i]){
		if(to[i]==fa) continue;
		dfs3(to[i],x);
		c[x]+=c[to[i]];
	}
}
int main() {
	ios::sync_with_stdio(0);
	cin>>n>>m;
	for(int i=1;i<=n;i++) fa[i]=i;
	for(int i=1;i<=m;i++){
		int u,v,w=rand();
		cin>>u>>v;
		if(find(u)==find(v)) c[u]+=w,c[v]-=w;
		else add(u,v),add(v,u),fa[find(u)]=find(v);
	}
	for(int i=1;i<=n;i++) if(find(i)==i) dfs3(i,0);
	for(int i=1;i<=n;i++) if(f[i] && !c[i]) cout<<i<<" "<<f[i]<<"\n";
	return 0;
}
```
