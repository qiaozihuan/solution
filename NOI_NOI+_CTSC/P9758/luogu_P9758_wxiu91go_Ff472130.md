提供一种较为简单~~但是我不会证明正确性~~的做法。

## 思路

题目要求有哪些边，满足将其边权加 $2$ 后使从 $1$ 到 $n$ 的最短路增加 $1$。

容易发现满足条件的边一定是从 $1$ 号节点跑最短路所形成的最短路树上的边，因为对于任意非树边，将其边权增加 $2$，$1$ 到 $n$ 的最短路必然不变。

于是我们建出最短路树后，考虑每一条非树边对于答案造成的影响。

首先对于两个节点，如果他们之间的最短路不止一条，那么这两个点之间的树边一定不会是答案。

具体地说，对于一条非树边 $(u,v,w)$，不妨令 $dis_u \le dis_v$，那么如果满足 $dis_u + w = dis_v$ 并且从 $v$ 到 $n$ 存在一条长度为 $d$ 路径使 $dis_v + d = dis_n$，即节点 $v$ 在 $1$ 到 $n$ 的最短路上，那么 $\operatorname{lca} (u,v)$ 到 $v$ 的最短路径就不止一条，即从树边经过或到达节点 $u$ 再从非树边经过，所以对于这种情况，就要将 $\operatorname{lca} (u,v)$ 到 $v$ 和 $\operatorname{lca} (u,v)$ 到 $u$ 的路径经过的所有树边都标记为一定不为答案的边。

继续考虑哪些边是满足条件的边。

对于一条非树边 $(u,v,w)$，令 $dis_u \le dis_v$，有两种情况可能可以更新答案。

第一种情况是 $dis_u + w = dis_v + 1$ 并且从 $v$ 到 $n$ 存在一条长度为 $d$ 路径使 $dis_v + d = dis_n$。

第二种情况是 $dis_u + w = dis_v$ 并且从 $v$ 到 $n$ 存在一条长度为 $d$ 路径使 $dis_v + d = dis_n + 1$。

这两种情况我们都可以经过路径 $1→\operatorname{lca} (u,v)→v→n$，满足从 $1$ 到 $n$ 的最短路增加 $1$。

所以对于这两种情况，我们更新 $\operatorname{lca} (u,v)$ 到 $v$ 的路径经过的所有树边为答案边，当然是在去掉一定不为答案边的前提下进行。

到这里思路已经很清晰了，先从 $n$ 跑一遍最短路，记录每个点到 $n$ 的最短路径长度，然后在从 $1$ 跑最短路并建立最短路树，最后对于每一条非树边进行上述的操作即可。

关于如何对一条链上的边设为答案或设为一定不为答案，可以发现一条边最多更新一次，所以可以使用并查集维护，类似于[这题](https://www.luogu.com.cn/problem/P2934)
，当然你想写树剖也可以。

代码写起来并不长，但是细节有点多。~~我是不会告诉你其实我调了两天的。~~

时间复杂度 $O(n \log n)$，实测跑到了最优解。

## AC Code

```cpp
#include<cstdio>
#include<algorithm>
#include<queue>
using namespace std;
#define ll long long
#define qwq Ff472130
#define f(i,l,r) for (int i=l;i<=r;i++)
#define F(i,l,r) for (int i=l;i>=r;i--)
const int N=3e5+10;
const ll inf=1e16+10;

inline void read(int &x) {
    x=0;
    char ch=getchar();
    while (ch<48) ch=getchar();
    while (ch>=48) x=(x<<3)+(x<<1)+(ch^48),ch=getchar();
}

int n,m,ans;
struct Edge_q{int u,v,w;}a[N];
int st[N],fa[N],f[N],dep[N],id[N];

int head[N],vis[N],tot;
struct Edge{int next,to,w,id;}e[N<<1];

inline void add(int u,int v,int w,int id) {
	e[++tot]={head[u],v,w,id};
	head[u]=tot;
}

ll dis[N],d2[N];
struct Node {
	int id;
	ll val;
	inline bool operator <(const Node &x)const {return val>x.val;}
};

inline void dij(int s) {
	f(i,1,n) dis[i]=inf,vis[i]=0;
	priority_queue<Node> q;
	dis[s]=0;dep[s]=0;
	q.push({s,0});
	while (!q.empty()) {
		int u=q.top().id;
		q.pop();
		if (vis[u]) continue;
		vis[u]=1;
		for (int i=head[u];i;i=e[i].next) {
			int v=e[i].to;
			if (dis[v]<=dis[u]+e[i].w) continue;
			//建立最短路树 
			fa[v]=u;
			dep[v]=dep[u]+1;
			id[v]=e[i].id;
			dis[v]=dis[u]+e[i].w;
			q.push({v,dis[v]});
		}
	}
}

inline int find(int x) {
	if (f[x]==x) return x;
	return f[x]=find(f[x]);
}

inline void calc(int u,int v) {
	//更新lca(u,v)到v之间的树边为答案边 
	u=find(u);v=find(v);
	while (u!=v) {
		if (dep[u]<dep[v]) swap(u,v);
		if (dis[u]+d2[u]==dis[n]&&id[u]) st[++ans]=id[u];
		f[u]=fa[u];
		u=find(u);
	}
}

inline void solve() {
	ans=0;
	read(n);read(m);
	f(i,1,n) f[i]=i;
	f(i,1,m) {
		int u,v,w;
		read(u),read(v),read(w);
		a[i]={u,v,w};
		add(u,v,w,i),add(v,u,w,i);
	}
	dij(n);
	f(i,1,n) d2[i]=dis[i];
	dij(1);
	f(i,1,m) {
		int u=a[i].u,v=a[i].v,w=a[i].w;
		if (fa[u]==v||fa[v]==u) continue;
		if (dis[u]>dis[v]) swap(u,v);
		//更新lca(u,v)到v和lca(u,v)到u之间的树边为非答案边 
		if (dis[u]+w==dis[v]&&d2[v]+dis[v]==dis[n]) {
			u=find(u);v=find(v);
			while (u!=v) {
				if (dep[u]<dep[v]) swap(u,v);
				id[u]=0;
				f[u]=fa[u];
				u=find(u);
			}
		}
	}
	f(i,1,m) {
		int u=a[i].u,v=a[i].v,w=a[i].w;
		if (fa[u]==v||fa[v]==u) continue;
		if (dis[u]>dis[v]) swap(u,v);
		//第一种情况 
		if (dis[u]+w==dis[v]+1&&dis[v]+d2[v]==dis[n]) calc(u,v);
		if (dis[u]==dis[v]) {
			swap(u,v);
			if (dis[u]+w==dis[v]+1&&dis[v]+d2[v]==dis[n]) calc(v,u);
		}
		//第二种情况 
		if (dis[u]+w==dis[v]&&dis[v]+d2[v]==dis[n]+1) calc(u,v);
	}
	sort(st+1,st+1+ans);
	printf("%d\n",ans);
	f(i,1,ans) printf("%d ",st[i]);
	putchar(10);
	tot=0;
	f(i,1,n) head[i]=0;
}

int main() {
    int T;
    read(T);
    while (T--) solve();
    return 0;
}
```
