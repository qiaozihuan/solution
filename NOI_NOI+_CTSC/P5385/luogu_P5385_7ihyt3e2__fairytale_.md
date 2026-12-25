## 前置芝士：

### 1.LCT、可持久化线段树的板子。

### 2.LCT 维护带边权的边（边权转点权）的方法：

设边由 $u$ 连向 $v$，边权为 $w$，边的编号为 $i$。

建一个虚点 $i+n$，使 $p$ 的点权为 $w$，然后连 $u$ 到 $i+n$，$i+n$ 到 $v$ 的边即可。

注意这里 $u,v$ 的点权需要根据题目初始化为特定的值，不一定是 $0$。

### 3.一个简单结论：

**对于一张图，我们维护它的任意一个生成树森林，总点数 $-$ 森林中的边数即为这张图的连通块个数。**

证明就是每棵生成树代表一个连通块，那么它的边数应该是连通块点数 $-1$。

也就是说，有多少个连通块，点数 $-$ 边数就是多少。

## 约定

$n$ 为点数，即 $|V|$，$m$ 为边数，即 $|E|$。

## 主要思路

对于询问 $(l,r)$，我们考虑只加 $A_l - A_r$ 这些边时的生成树森林，只要知道森林中的边数，就可以回答询问了。

所以我们现在只有两个问题：

1.怎么统计森林中的边数。

2.怎么快速求出只加 $A_l - A_r$ 这些边时的生成树森林。

### 问题 1

用一棵可持久化线段树维护加入边 $A_r$ 时每条边是否被选入生成树森林即可。

但是这里会出现一个问题，即有时候 $A_l$ 之前的边被选入生成树森林，导致 $A_l-A_r$ 中的边在统计答案时偏少，进而导致答案偏大。

这个问题我们马上解决。
### 问题 2

首先用 LCT 往生成树森林里**顺序**加边 $A_1-A_m$。

我们考虑用 LCT 往生成树森林加边 $(u,v)$ 时会出现两种情况：

1.$(u,v)$ 不连通，此时直接 $link(u,v)$ 即可。

2.$(u,v)$ 连通，此时加边会成环，就先断掉环中加入时间最早的边再 $link(u,v)$。

注意到这样的策略可以完美解决上述的问题。我们尽量加入出现较晚的边，这样就不会因为 $A_l$ 之前的边影响 $A_l-A_r$ 之间边的统计。 

怎么找加入时间最早的边呢？把边的边权赋值成它的编号，然后边权转点权，每次在 LCT 里 query 点权最小的点即可。

具体细节可看代码。

代码里附赠了一组很弱的小样例。

本题有自环要判，难绷。
## code

```cpp
#include<bits/stdc++.h>
#define inf 0x3f3f3f3f
#define re register
#define mid ((l+r)>>1)
#define maxn 300010
#define maxm 200010
using namespace std;
int n,m,q,t;
int val[maxn];
struct Link_Cut_Tree {
	struct tree {
		int son[2],fa;
		int mn;
		bool tag;
	} spl[maxn];
	inline void chmin(int x,int y) {
		if(val[spl[x].mn]>val[spl[y].mn])spl[x].mn=spl[y].mn;
	}
	inline void pushup(int x) {
		spl[x].mn=x;
		chmin(x,spl[x].son[0]);
		chmin(x,spl[x].son[1]);
	}
	inline bool ident(int x,int f) {
		return x==spl[f].son[1];
	}
	inline bool isroot(int x) {
		return spl[spl[x].fa].son[0]!=x&&spl[spl[x].fa].son[1]!=x;
	}
	inline void connect(int x,int f,int k) {
		spl[f].son[k]=x;
		spl[x].fa=f;
	}
	inline void rotate(int x) {
		int f=spl[x].fa,ff=spl[f].fa,k=ident(x,f);
		if(!isroot(f)) {
			connect(x,ff,ident(f,ff));
		} else spl[x].fa=ff;
		connect(spl[x].son[k^1],f,k);
		connect(f,x,k^1);
		pushup(f),pushup(x);
	}
	inline void rev(int x) {
		swap(spl[x].son[0],spl[x].son[1]);
		spl[x].tag^=1;
	}
	inline void pushdown(int x) {
		if(spl[x].tag) {
			rev(spl[x].son[0]);
			rev(spl[x].son[1]);
			spl[x].tag=0;
		}
	}
	inline void pushall(int x) {
		if(!isroot(x))pushall(spl[x].fa);
		pushdown(x);
	}
	inline void splay(int x) {
		pushall(x);
		while(!isroot(x)) {
			int f=spl[x].fa,ff=spl[f].fa;
			if(!isroot(f))(ident(x,f)==ident(f,ff)?rotate(f):rotate(x));
			rotate(x);
		}
	}
	inline void access(int x) {
		for(re int p=0; x; p=x,x=spl[x].fa) {
			splay(x);
			spl[x].son[1]=p;
			pushup(x);
		}
	}
	inline int findroot(int x) {
		access(x);
		splay(x);
		while(spl[x].son[0]) {
			pushdown(x);
			x=spl[x].son[0];
		}
		splay(x);
		return x;
	}
	inline void makeroot(int x) {
		access(x);
		splay(x);
		rev(x);
	}
	inline bool linked(int x,int y) {
		makeroot(x);
		return findroot(y)==x;
	}
	inline void link(int x,int y) {
		if(!linked(x,y))spl[x].fa=y;
	}
	inline void cut(int x,int y) {
		if(linked(x,y)&&spl[x].son[1]==y&&!spl[y].son[0])spl[x].son[1]=spl[y].fa=0;
	}
	inline void split(int x,int y) {
		makeroot(x);
		access(y);
		splay(y);
	}
	inline int query(int x,int y) {
		split(x,y);
		return spl[y].mn;
	}
} LCT;
struct edge {
	int u,v;
} e[maxm];
int root[maxm];
struct Segment_Tree {
	struct tree {
		int ls,rs,sum;
	} t[maxm<<5];
	int cnt;
	void insert(int &p,int lsp,int l,int r,int pos,int v) {
		if(!p)p=++cnt,t[p].sum=t[lsp].sum;
		t[p].sum+=v;
		if(l==r)return;
		if(mid>=pos) {
			if(!t[p].rs)t[p].rs=t[lsp].rs;
			insert(t[p].ls,t[lsp].ls,l,mid,pos,v);
		} else {
			if(!t[p].ls)t[p].ls=t[lsp].ls;
			insert(t[p].rs,t[lsp].rs,mid+1,r,pos,v);
		}
	}
	int query(int p,int l,int r,int L,int R) {
		if(L<=l&&r<=R)return t[p].sum;
		int res=0;
		if(mid>=L)res+=query(t[p].ls,l,mid,L,R);
		if(mid<R)res+=query(t[p].rs,mid+1,r,L,R);
		return res;
	}
} ST;
int ql,qr;
int lans;
inline void decode() {
	if(t>0) {
		ql=(ql+t*lans)%m+1;
		qr=(qr+t*lans)%m+1;
	}
	if(ql>qr)swap(ql,qr);
}
signed main() {
	ios::sync_with_stdio(false);
	cin.tie(0),cout.tie(0);
	memset(val,0x3f,sizeof(val));
	cin>>n>>m>>q>>t;
	for(re int i=1; i<=m; ++i) {
		cin>>e[i].u>>e[i].v;
		if(e[i].u==e[i].v){
			root[i]=root[i-1];
			continue;
		}
		val[i+n]=i;
		if(LCT.linked(e[i].u,e[i].v)) {
			re int p=LCT.query(e[i].u,e[i].v);
			LCT.cut(e[p-n].u,p);
			LCT.cut(p,e[p-n].v);
			ST.insert(root[i],root[i-1],1,m,p-n,-1);
		}
		LCT.link(e[i].u,i+n);
		LCT.link(i+n,e[i].v);
		ST.insert(root[i],root[i-1],1,m,i,1);
	}
	while(q--) {
		cin>>ql>>qr;
		decode();
		lans=n-ST.query(root[qr],1,m,ql,qr);
		cout<<lans<<'\n';
	}
	return 0;
}
/*
input:
5 6 8 0
1 2
2 3
1 3
1 4
2 5
1 5
1 3
4 5
3 5
2 5
1 2
1 6
1 1
6 6
output:
3
3
2
1
3
1
4
4
*/

```
