# [P10773 [NOISG 2021 Qualification] Truck](https://www.luogu.com.cn/problem/P10773)
## Description
给定一棵 $n$ 个点的有边权树和一个常数 $g$。  
每一条边有两个边权 $(d,t)$。

有 $q$ 次操作，分为修改和查询。  
- `0 u v x` 表示一次修改，将边 $(u,v)$ 的边权 $t$ 修改为 $x$。
- `1 u v` 表示一次查询。从 $v$ 走到 $u$，有一个值 $x$，初始 $x=g$。每走一条边权为 $(d,t)$ 的边，$ans \leftarrow ans+d \cdot x$，$x \leftarrow x+t$，你需要求出 $ans \bmod 10^9+7$。

## Solution
上面是重新表述后的题意。

修改是平凡的，关心查询。

容易发现每走一条边都是一个线性变换，所以用矩阵描述一下。

状态为 $\begin{bmatrix}1&x&ans\end{bmatrix}$，初始为 $\begin{bmatrix}1&g&0\end{bmatrix}$。

每一条边 $(d,t)$ 的矩阵就是 $\begin{bmatrix}1&t&0\\0&1&d\\0&0&1\end{bmatrix}$。

把边转到点上，每个点维护到父亲边的权值，根节点不维护。  

操作变成单点修改路径矩阵积，树剖维护即可，这里上了全局平衡二叉树，不会的可以在[专栏](https://www.luogu.com.cn/article/4eqcf6n6)里面学习一下。

注意路径是有方向的，需要维护重链上矩阵的顺序积和逆序积。  
$u \rightarrow \operatorname{lca}(u,v)$ 和 $\operatorname{lca}(u,v) \rightarrow v$ 两段路径的方向分别是深度从大到小和从小到大，对应重链序上从右到左和从左到右。

注意到矩阵只需要被表示成 $\begin{bmatrix}1&a&p\\0&1&m\\0&0&1\end{bmatrix}$ 的形式，手动拆一下就可以减少常数。

时间复杂度 $O((n+q) \log n)$，空间复杂度 $O(n)$。

## Code
写的是 leafy，操作和线段树差不多，很好写。

非叶子的 `mid` 表示中点，叶子的 `mid` 表示原树节点编号。

复杂度比较优秀，加个快读就是[最优解 rk1](https://www.luogu.com.cn/record/304526656)，暴打树剖线段树了。
```cpp
#include<bits/stdc++.h>
using namespace std;
#define ll long long
#define rep(a,b,c) for(int a=(b);a<=(c);++a)
#define per(a,b,c) for(int a=(b);a>=(c);--a)
const int N=1e5+5,P=1e9+7;
int n,f,q;
int ed[N],et[N];
vector <pair<int,int>> g[N];
int fa[N],dep[N],sz[N],son[N];
int fd[N],ft[N];
void dfs1(int u,int pr){
	fa[u]=pr;
	dep[u]=dep[pr]+1;
	sz[u]=1;
	for(auto [v,i]:g[u]) if(v!=pr){
		fd[v]=ed[i],ft[v]=et[i];
		dfs1(v,u);
		sz[u]+=sz[v];
		if(sz[son[u]]<sz[v]) son[u]=v;
	}
}
struct info{
	ll a,m,p;
};
inline info operator * (const info &l,const info &r){
	return {(l.a+r.a)%P,(l.m+r.m)%P,(l.p+r.p+l.a*r.m)%P};
}
struct node{
	int lson,rson;
	int mid;
	info lv,rv;//lv l->r rv r->l
}t[N<<1];
int tot;
#define ls t[p].lson
#define rs t[p].rson
#define mi t[p].mid
inline void up(int p){
	t[p].lv=t[ls].lv*t[rs].lv;
	t[p].rv=t[rs].rv*t[ls].rv;
}
inline void upd(int p,int pl,int pr,int x){
	if(pl==pr){
		t[p].lv=t[p].rv={ft[mi],fd[mi],0};
		return;
	}
	x<=mi?upd(ls,pl,mi,x):upd(rs,mi+1,pr,x);
	up(p);
}
inline info lq(int p,int pl,int pr,int l,int r){
	if(l<=pl&&pr<=r) return t[p].lv;
	if(r<=mi) return lq(ls,pl,mi,l,r);
	if(l>mi) return lq(rs,mi+1,pr,l,r);
	return lq(ls,pl,mi,l,r)*lq(rs,mi+1,pr,l,r);
}
inline info rq(int p,int pl,int pr,int l,int r){
	if(l<=pl&&pr<=r) return t[p].rv;
	if(r<=mi) return rq(ls,pl,mi,l,r);
	if(l>mi) return rq(rs,mi+1,pr,l,r);
	return rq(rs,mi+1,pr,l,r)*rq(ls,pl,mi,l,r);
}
int top[N],rt[N],pos[N],len[N];
int nod[N],cnt;
int build(int l,int r){
	int p=++tot;
	if(l==r){
		int u=nod[l];
		t[p].mid=u;
		t[p].lv=t[p].rv={ft[u],fd[u],0};
		return p;
	}
	int L=l,R=r;
	while(L<R){
		int mid=(L+R)>>1;
		if(2*(sz[nod[l]]-sz[nod[mid+1]])<sz[nod[l]]-sz[nod[r+1]]) L=mid+1;
		else R=mid;
	}
	if(L==r) --L;
	mi=L;
	ls=build(l,L),rs=build(L+1,r);
	up(p);
	return p;
}
void dfs2(int u){
	for(int x=u;x;x=son[x]) for(auto [y,i]:g[x]) if(y!=fa[x]&&y!=son[x]) dfs2(y);
	cnt=0;
	for(int x=u;x;x=son[x]) nod[++cnt]=x,pos[x]=cnt;
	nod[cnt+1]=0;
	int root=build(1,cnt);
	for(int x=u;x;x=son[x]) rt[x]=root,top[x]=u,len[x]=cnt;
}
void query(int u,int v){//v=x u=y 
	info ures={0,0,0},vres={0,0,0};
	while(top[u]!=top[v]){
		if(dep[top[u]]>dep[top[v]]){
			ures=ures*rq(rt[u],1,len[u],1,pos[u]);
			u=fa[top[u]];
		}
		else{
			vres=lq(rt[v],1,len[v],1,pos[v])*vres;
			v=fa[top[v]];
		}
	}
	if(dep[u]>dep[v]) ures=ures*rq(rt[u],1,len[u],pos[v]+1,pos[u]);
	else if(dep[v]>dep[u]) vres=lq(rt[v],1,len[v],pos[u]+1,pos[v])*vres;
	auto [a,m,p]=ures*vres;
	cout<<(p+f*m)%P<<'\n';
}
int main(){
	ios::sync_with_stdio(0);
	cin.tie(0),cout.tie(0);
	cin>>n>>f;
	rep(i,2,n){
		int u,v;
		cin>>u>>v>>ed[i]>>et[i];
		g[u].push_back({v,i});
		g[v].push_back({u,i});
	}
	dfs1(1,0);
	dfs2(1);
	cin>>q;
	while(q--){
		int op,u,v;
		cin>>op>>u>>v;
		if(op) query(v,u);
		else{
			if(fa[u]!=v) swap(u,v);
			cin>>ft[u];
			upd(rt[u],1,len[u],pos[u]);
		}
	}
	return 0;
}

```
