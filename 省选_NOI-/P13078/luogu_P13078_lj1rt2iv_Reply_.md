## 题解：P13078 \[NOISG 2019] Rigged Roads

提供一种不使用并查集，好想好写但是码量略大的做法。

参考 [P4180 \[BJWC2010\] 严格次小生成树](https://www.luogu.com.cn/problem/P4180)中的结论，这道题中，某条非树边的边权一定大于这条边在**树上的两个端点之间的边**的边权最大值。

以样例为例。![](https://cdn.luogu.com.cn/upload/image_hosting/gnao6de3.png)

红色的边为树边，蓝色的边为非树边。

定义 $w_{u,v}$ 为连接 $u$ 和 $v$ 的边的边权。那么 $w_{3,4}$ 一定大于 $\max (w_{1,3},w_{1,4})$，$w_{2,3}$ 一定大于 $\max (w_{1,2},w_{1,3})$。

证明显然，参考 Kruskal 建树的过程中，当我们枚举到一条非树边时，其两个端点在一个连通块内，那么这两个端点之间的所有边都在这条非树边都在之前被枚举过了，即这些边的边权都小于这条非树边的边权，得证。

回到这道题，要求字典序最小，由于贪心我们尽量让靠前的边的边权最小，换而言之，当我们按照编号从小到大枚举到一条边时：

- 如果这条边是树边，直接给它当前能给的最小的边权。
- 如果这条边是非树边，那么就先给它在树上的两个端点之间的边（没有被赋值过的）赋上尽可能小的值，再给这条边赋值。

接下来考虑如何实现，显然在非树边的时候无法直接暴力跑，需要数据结构优化。

注意到在非树边的时候，我们只会给一部分边赋值，考虑将这些边处理出来，将复杂度降到可以接受的范围。

将每次赋值理解为染色，每条边处理时就相当于将其两个端点之间的**没有被染过色**的边染色，树边的颜色便是将其赋值的边的编号。

直接染没染过色的边不好染，考虑倒着枚举所有边，每次都直接染，利用树剖就能实现上述操作。

具体看代码。

```cpp
#include<bits/stdc++.h>
#define ll long long
#define R1 register
#define F(i,a,b) for(int i = (a);i<=(b);i++)
using namespace std;
inline int read(){R1 int x=0,t=1;R1 char ch=getchar();while(ch<'0'||ch>'9'){if(ch=='-') t=-1;ch=getchar();}while(ch>='0'&&ch<='9'){x=(x<<1)+(x<<3)+(ch^48);ch=getchar();}return x*t;}
const int N=3e5+10;
struct edge
{
	int u,v;
}e[N];
vector<int>g[N],p[N];
void add(int ui,int vi)
{
	g[ui].push_back(vi);
	return;
}
int siz[N],fa[N],dep[N],son[N],id[N],b[N],tot,top[N],c[N];
void dfs1(int u,int Fa)
{
	siz[u]=1;
	fa[u]=Fa;
	dep[u]=dep[Fa]+1;
	for(int i = 0;i<g[u].size();i++){
		int v=g[u][i];
		if(v==Fa) continue;
		dfs1(v,u);
		siz[u]+=siz[v];
		if(siz[v]>siz[son[u]]) son[u]=v;
	}
	return;
}
void dfs2(int u,int topf)
{
	id[u]=++tot;
	top[u]=topf;
	if(son[u]) dfs2(son[u],topf);
	for(int i = 0;i<g[u].size();i++){
		int v=g[u][i];
		if(id[v]) continue;
		dfs2(v,v);
	}
	return;
}
#define ls(x) x*2
#define rs(x) x*2+1
struct node
{
	int l,r,fr,lazy,minn;
}tr[4*N];
void build(int x,int l,int r)
{
	tr[x].l=l,tr[x].r=r;
	if(l==r) return;
	int mid=l+r>>1;
	build(ls(x),l,mid);
	build(rs(x),mid+1,r);
	return;
}
void pushdown(int x)
{
	if(tr[x].lazy){
		tr[ls(x)].fr=tr[ls(x)].lazy=tr[x].lazy;
		tr[rs(x)].fr=tr[rs(x)].lazy=tr[x].lazy;
		tr[x].lazy=0;
	}
	return;
}
void update(int x,int l,int r,int k)
{
	if(tr[x].l>=l && tr[x].r<=r){
		tr[x].fr=tr[x].lazy=k;
		return;
	}
	pushdown(x);
	int mid=tr[x].l+tr[x].r>>1;
	if(mid>=l) update(ls(x),l,r,k);
	if(mid<r) update(rs(x),l,r,k);
	return;
}
int query_fr(int x,int p){
	if(tr[x].l==tr[x].r){
		return tr[x].fr;
	}
	pushdown(x);
	int mid=tr[x].l+tr[x].r>>1;
	if(mid>=p) return query_fr(ls(x),p);
	else return query_fr(rs(x),p);
}

void upRange(int x,int y,int k)
{
	while(top[x]!=top[y]){
		if(dep[top[x]]<dep[top[y]])swap(x,y);
		update(1,id[top[x]],id[x],k);
		x=fa[top[x]];
	}
	if(dep[x]>dep[y]) swap(x,y);
	if(id[x]!=id[y]) update(1,id[x]+1,id[y],k);
	return;
}
int n,E,fl[N],a[N],ans[N]; 
signed main()
{
	n=read(),E=read();
	for(int i = 1;i<=E;i++){
		e[i].u=read(),e[i].v=read();
	}
	F(i,1,n-1){	
		a[i]=read();
		add(e[a[i]].u,e[a[i]].v);
		add(e[a[i]].v,e[a[i]].u);
			fl[a[i]]=1;
	}
	dfs1(1,0);
	dfs2(1,1);
	build(1,1,n);
	for(int i = E;i>=1;i--){
		upRange(e[i].u,e[i].v,i);
	}
	F(i,1,n-1){
		if(dep[e[a[i]].u]<dep[e[a[i]].v]){
			b[e[a[i]].v]=a[i];
		}
		else b[e[a[i]].u]=a[i];
	}
	F(i,1,n){
		p[query_fr(1,id[i])].push_back(b[i]);
	}
	int tott=0;
	F(i,1,E){
		sort(p[i].begin(),p[i].end());
		for(int v:p[i]){
			ans[v]=++tott;
		}
		if(!fl[i]){
			ans[i]=++tott;
		}
	}
	F(i,1,E) cout << ans[i] << ' ';
	return 0;
}
/*

*/


```

~~成功拿下你谷最劣解。~~
