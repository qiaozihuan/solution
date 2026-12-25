### 思路分析
似乎这题并没有用到 tarjan。

拿到这题，第一眼看肯定是边双，于是想着去用 tarjan 维护，可这题是动态加边，很明显 tarjan 无法维护。再想一下，考虑怎样两点之间才能没有割边。

发现我们可以维护这样一张动态图，初始所有点之间都没有边，每加一条边，若边的两端点已经联通，便将两点路径上所有边打个标记。若两端点没有联通，则将它们之间连一条边。

那怎么判断两点之间有无割边呢？其实很简单，若两点联通且路径中所有边都被打过标记，那么无割边，否则一定有割边。

正确性显然，可以通过画图得到结论。

在考虑这张动态图如何维护，可以用 LCT，但太复杂了，~这是蓝题~，提供一种树剖的方法。

将所有边读入后先建好树，具体来说只要将不连通的两点连边即可。再次遍历边打标记，这里记得重置判联通用的并查集，具体方法上面有。

再次回到本题，本题有多个询问，显然不能每个询问都重新建树，考虑在打标记上优化，我们将一条边的标记定义为后来加入的边第一次覆盖这条边的时刻，这样就很好做了。可以发现，两点之间第一次没有割边的时刻就是这两点之间路径上标记的最大值，显然这是对的。然后就可以写代码了。

代码具体来说维护两颗线段树，第一颗线段树维护标记的最小值，第二颗线段树在标记打完后重新建树维护最大值，当然这里也可以用 ST 表。注意到第一颗线段树可以使用标记持久化，因为只有单点查询。

时间复杂度 $O(n\log^2 n)$。
### 完整代码

附注释

```cpp
#include<bits/stdc++.h>
using namespace std;
#define db long double
#define F(i,k,n) for (int i=k;i<=n;i++)
#define R(i,k,n) for (int i=k;i>=n;i--)
#define mpr make_pair
#define pu push_back
inline int ls(int x){return x<<1;}
inline int rs(int x){return x<<1|1;} 
inline int read(){
	int x=0;
	bool flag=1;
	char c=getchar_unlocked();
	while(c<'0'||c>'9'){
		if(c=='-')
			flag=0;
		c=getchar_unlocked();
	}
	while(c>='0'&&c<='9'){
		x=(x<<1)+(x<<3)+c-'0';
		c=getchar_unlocked();
	}
	return (flag?x:~(x-1));
}//快读
const int N=3e5+10;
const int inf=1e9;
struct segtree{
	int l,r,num;
}tr[N<<3];
struct segtree2{
	int l,r,num;
}tr2[N<<3];
vector<int>T[N];
int p[N];
int top[N],son[N],sz[N],dfn[N],fa[N],dep[N],rdfn[N];
bool isroot[N];
int w[N];
int n,m,a[N],b[N],tot,q,l,r;
inline int find(int x){
	return p[x]==x?x:p[x]=find(p[x]);//并查集
}
inline void build(int l,int r,int p){
	tr[p].l=l;tr[p].r=r;tr[p].num=inf;
	if (l==r) return;
	int mid=(l+r)>>1;
	build(l,mid,ls(p));//第一颗线段树
	build(mid+1,r,rs(p));
}
inline void build2(int l,int r,int p){
	tr2[p].l=l;tr2[p].r=r;
	if (l==r){
		if (isroot[rdfn[l]]) tr2[p].num=0;
		else tr2[p].num=w[l];
		return;
	}
	int mid=(l+r)>>1;
	build2(l,mid,ls(p));
	build2(mid+1,r,rs(p));
	tr2[p].num=max(tr2[ls(p)].num,tr2[rs(p)].num);//第二颗线段树
}
inline void update(int l,int r,int p,int d){
	if (l<=tr[p].l && tr[p].r<=r){
		tr[p].num=min(tr[p].num,d);
		return;
	}
	int mid=(tr[p].l+tr[p].r)>>1;
	if (l<=mid) update(l,r,ls(p),d);
	if (mid+1<=r) update(l,r,rs(p),d);//区间修改+标记持久化
}
inline int query(int pos,int p){
	if (tr[p].l==tr[p].r) return tr[p].num;
	int mid=(tr[p].l+tr[p].r)>>1,ans=tr[p].num;
	if (pos<=mid) ans=min(ans,query(pos,ls(p)));
	else ans=min(ans,query(pos,rs(p)));
	return ans;//用于询问每条边最后的标记值
}
inline int query2(int l,int r,int p){
	if (l<=tr2[p].l && tr2[p].r<=r) return tr2[p].num;
	int mid=(tr2[p].l+tr2[p].r)>>1,ans=-inf;
	if (l<=mid) ans=max(ans,query2(l,r,ls(p)));
	if (mid+1<=r) ans=max(ans,query2(l,r,rs(p)));
	return ans;
}
inline void dfs1(int u){
	sz[u]=1;
	dep[u]=dep[fa[u]]+1;
	F(i,0,(int)T[u].size()-1){
		int v=T[u][i];
		if (v==fa[u]) continue;
		fa[v]=u;
		dfs1(v);
		if (sz[v]>sz[son[u]]) son[u]=v;
		sz[u]+=sz[v]; 
	}
}
inline void dfs2(int u,int h){
	top[u]=h;
	tot++;
	dfn[u]=tot;
	rdfn[tot]=u;
	if (son[u]) dfs2(son[u],h);
	F(i,0,(int)T[u].size()-1){
		int v=T[u][i];
		if (v==fa[u] || v==son[u]) continue;
		dfs2(v,v);
	}
}//以上为树剖初始化
inline void updatepath(int x,int y,int d){
	while (top[x]!=top[y]){
		if (dep[top[x]]>dep[top[y]]) swap(x,y);
		update(dfn[top[y]],dfn[y],1,d);
		y=fa[top[y]];
	}
	if (dep[x]>dep[y]) swap(x,y);
	if (x!=y) update(dfn[son[x]],dfn[y],1,d);
}//更改路径中所有边的标记
inline int querypath(int x,int y){
	int ans=-inf;
	while (top[x]!=top[y]){
		if (dep[top[x]]>dep[top[y]]) swap(x,y);
		ans=max(ans,query2(dfn[top[y]],dfn[y],1));
		y=fa[top[y]];
	}
	if (dep[x]>dep[y]) swap(x,y);
	if (x!=y) ans=max(ans,query2(dfn[son[x]],dfn[y],1));
	return ans;
}//查询路径中所有边的标记的最大值
signed main(){
	ios::sync_with_stdio(0);
	cin.tie(0);
    n=read();
    m=read();
	F(i,1,n) p[i]=i;//并查集初始化
	build(1,n,1);
	F(i,1,m){
	    a[i]=read();b[i]=read();
		if (find(a[i])==find(b[i])) continue;
		p[find(a[i])]=find(b[i]);
		T[a[i]].pu(b[i]);
		T[b[i]].pu(a[i]);
	}//先建好树
	F(i,1,n) p[i]=i;//并查集初始化
	F(i,1,n){
		if (dfn[i]) continue;
		isroot[i]=1;
		dfs1(i);
		dfs2(i,i);//注意原图不一定联通
	}
	F(i,1,m){
		if (find(a[i])==find(b[i])) updatepath(a[i],b[i],i);//修改
		else p[find(a[i])]=find(b[i]);
	}
	F(i,1,n){
		w[i]=query(i,1);
	}
	build2(1,n,1);//将修改后每条边的标记值拎出来并用于第二颗线段树建树
	q=read();
	while (q--){
    	l=read();
        r=read();
		if (find(l)!=find(r)){
			cout<<-1<<'\n';
			continue;//特判不连通
		}
		int ans=querypath(l,r);//查询
		if (ans>m) cout<<-1<<'\n';
		else cout<<ans<<'\n';
	}
	return 0;
}
```


[AC 记录](https://www.luogu.com.cn/record/230538120)
