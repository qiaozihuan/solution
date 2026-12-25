## [zbo](https://www.luogu.com.cn/problem/P9808)

考虑每条边会给答案贡献多少次。

不难发现只有这条边连接的儿子节点的子树内部与子树外交通时它才会贡献答案，把边权下放到点权。

故此，令 $n$ 为所有点数，$k$ 为城堡个数，$siz$ 为子树大小，$a$ 为下放的点权。

答案为：$$\sum_{x=1}^{n}(k-siz_x)\times siz_x\times a_x$$

> $siz_x$ 就是子树内的点，$k-siz_x$ 就是子树外的点，两两分别交通，总共需要经过 $siz_x\times (k-siz_x)$ 次 $x$ 点，贡献了这么多次 $a_x$ 。

把里面拆开，得到：$$k\times siz_x \times a_x -{siz_x}^2\times a_x$$

因为 k 是定值，所以我们需要维护 $siz_x\times a_x$ 与 ${siz_x}^2\times a_x$。

考虑每次新增城堡的操作就是从 $1$ 到 $x$ 的路径上所有的 $siz_i+1$。

> 原式子就变成 $(k-siz_i+1)\times (siz_i+1)\times a_i$ 给它全拆开得到 $(k-siz_i)\times siz_i \times a_i+(k+1)\times a_i$ 。前面的是原式，后面的就是新增的贡献。新增一个城堡贡献增加的路径就是 $1$ 到 $x$ ，每条路径增加 $(k+1)\times a_i$ 的贡献。（可能有点抽象，推荐画画图比划一下。）

令 $siz+l$ 看看情况。

$$(siz_x+l) \times a_x=siz_x\times a_x+l\times a_x$$ 
$${(siz_x+l)}^2\times a_x={siz_x}^2\times a_x+l^2\times a_x+2\times siz_x\times l \times a_x$$
两个式子告诉我们需要维护的三个信息是 $val1=siz_x\times a_x ,val2={siz_x}^2\times a_x, vala=a_x$，然后直接树剖完后上线段树维护就行了。
code：
```cpp
#include<iostream>
#define rep(x,y,z) for(int x=(y);x<=(z);x++) 
#define ls u*2
#define rs u*2+1
#define int long long
using namespace std;
const int N=1e5+10;
int n,k,q[N];
struct Edge{
	int to,nxt,w;
}e[2*N];
int head[N],tot;
void add(int u,int v,int w){
	e[++tot].to=v;
	e[tot].nxt=head[u];
	e[tot].w=w;
	head[u]=tot;
}
int dfn[N],top[N],dfx,dep[N],siz[N],hson[N],f[N],w[N],rnk[N];
struct Tree{
	int vala,val1,val2;
	int tag;
}tr[4*N];
void dfs1(int u,int fa){
	f[u]=fa;
	dep[u]=dep[fa]+1;
	siz[u]=1;
	for(int i=head[u];i;i=e[i].nxt){
		int v=e[i].to;
		if(v==fa) continue;
		w[v]=e[i].w;
		dfs1(v,u);
		siz[u]+=siz[v];
		if(siz[v]>siz[hson[u]]) hson[u]=v;
	}
	return ;
}
void dfs2(int u,int tp){
	top[u]=tp;
	dfn[u]=++dfx;
	rnk[dfx]=u;
	if(!hson[u]) return ;
	dfs2(hson[u],tp);
	for(int i=head[u];i;i=e[i].nxt){
		int v=e[i].to;
		if(v==f[u] || v==hson[u]) continue;
		dfs2(v,v);
	}
}
void pushup(int u){
	tr[u].val1=tr[ls].val1+tr[rs].val1;
	tr[u].val2=tr[ls].val2+tr[rs].val2;
	tr[u].vala=tr[ls].vala+tr[rs].vala;
}
void upd(int u,int k){
	tr[u].val2+=2*k*tr[u].val1+k*k*tr[u].vala;
	tr[u].val1+=k*tr[u].vala;
	tr[u].tag+=k;
}
void pushdown(int u){
	if(!tr[u].tag) return ;
	upd(ls,tr[u].tag);
	upd(rs,tr[u].tag);
	tr[u].tag=0;
}
void build(int u,int l,int r){
	if(l==r){
		tr[u].vala=w[rnk[l]];
		return ;
	}
	int mid=(l+r)>>1;
	build(ls,l,mid);
	build(rs,mid+1,r);
	pushup(u);
}
void modify(int u,int l,int r,int x,int y,int k){
	if(l>=x && r<=y){
		upd(u,k);
		return ;
	}
	pushdown(u);
	int mid=(l+r)>>1;
	if(x<=mid) modify(ls,l,mid,x,y,k);
	if(mid<y) modify(rs,mid+1,r,x,y,k);
	pushup(u);
}
void mdf(int x,int y,int k){
	while(top[x]!=top[y]){
		if(dep[top[x]]<dep[top[y]]) swap(x,y);
		modify(1,1,n,dfn[top[x]],dfn[x],k);
		x=f[top[x]];
	}
	if(dfn[x]>dfn[y]) swap(x,y);
	modify(1,1,n,dfn[x],dfn[y],k);
}
signed main(){
	ios::sync_with_stdio(0);
	cin.tie(0);cout.tie(0);
	cin>>n>>k;
	rep(i,1,n-1){
		int u,v,w;
		cin>>u>>v>>w;
		add(u,v,w);add(v,u,w);
	}
	dfs1(1,0);
	dfs2(1,1);
	build(1,1,n);
	mdf(1,1,1);
	rep(i,1,k){
		int x;cin>>x;
		mdf(1,x,1);
		cout<<2*(tr[1].val1*(i+1)-tr[1].val2)<<'\n';
	}
	return 0;
}
```
