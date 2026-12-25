# [P10795](https://www.luogu.com.cn/problem/P10795)

## 题目大意

- 给定 $n$ 个点，每个点都有两个值 $t_u,v_u$。
- 定义 $f_{i,j}$：路径 $i\to j$ 上 $t_u$ 最小点 $u$，若 $u$ 满足 $v_j\leq v_x\leq v_i$，那么 $f_{i,j} = u$，否则为 $0$。
- 求 $\sum\limits_{i=1}^n\sum\limits_{j=1}^n f_{i,j}$。

## 解：

看到 $t_u$ 互不相同，那么大小的限制很好解决，将 $t_u$ 降序排序后依次加入树中即可。

关于 $v_u$ 的限制，我们考虑开一颗单点修改区间查询的权值线段树，用于记录 $l\leq v_u\leq r$ 的点 $u$ 的个数。

随后我们可以将贡献拆到当前点 $u$ 上。\
具体的，维护一个并查集，将已经处理过的点按连通性合并。对于当前点 $u$，它通过树边与若干已处理的连通块相邻。这些连通块中的点与 $u$ 构成的路径，最小 $t$ 点都是 $u$。

对于当前点 $u$，考虑一个相邻的已处理连通块 $S$，代表元为 $y$。该连通块内的点与 $u$ 之间的所有路径都经过 $u$。现在需要统计：

- 从 $S$ 中的点 $i$ 到 $u$ 的有向路径：条件为 $v_u \le v_i$。这样的 $i$ 的数量等于 $S$ 中 $v\ge v_u$ 的点数。
- 从 $u$ 到 $S$ 中的点 $j$ 的有向路径：条件为 $v_j \le v_u$（因为 $v_i=v_u$，$v_x=v_u$，要求 $v_j\le v_u\le v_u$，即 $v_j\le v_u$）。这样的 $j$ 的数量等于 $S$ 中 $v\le v_u$ 的点数。
- $u$ 自身到自身的路径贡献为 $u$。

每次统计完成后，将 $u$ 置为集合 $S$ 的代表元，并将 线段树 $u$ 与线段树 $y$ 合并。

时间 $O(n \log V)$，空间 $O(n \log V)$。

代码矢分简单：

```cpp
#include <bits/stdc++.h>
using namespace std;
#define int long long
#define N 100010
inline int read() {
	int x = 0;
	char ch = getchar();
	while (ch > '9' || ch < '0') ch = getchar();
	while (ch <= '9' && ch >= '0') x = (x << 1) + (x << 3) + (ch ^ 48), ch = getchar();
	return x;
}
int n,t[N],b[N],id[N];
struct node {
	int l,r,v;
} w[N<<5];
int tot,rt[N];
int change(int u,int l,int r,int k) {
	if(!u) u=++tot;
	w[u].v++;
	if(l==r) return u;
	int mid=l+r>>1;
	if(k<=mid) w[u].l=change(w[u].l,l,mid,k);
	else w[u].r=change(w[u].r,mid+1,r,k);
	return u;
}
int query(int u,int l,int r,int L,int R) {
	if(!u) return 0;
	if(L<=l&&r<=R) return w[u].v;
	int mid=l+r>>1,ans=0;
	if(L<=mid) ans+=query(w[u].l,l,mid,L,R);
	if(mid<R) ans+=query(w[u].r,mid+1,r,L,R);
	return ans;
}
int merge(int p,int q,int l,int r) {
	if(!p||!q) return p+q;
	if(l==r) {
		w[p].v+=w[q].v;
		return p;
	}
	int mid=l+r>>1;
	w[p].l=merge(w[p].l,w[q].l,l,mid);
	w[p].r=merge(w[p].r,w[q].r,mid+1,r);
	w[p].v=w[w[p].l].v+w[w[p].r].v;
	return p;
}
int fa[N];
int find(int x) {
	while(x!=fa[x]) x=fa[x]=fa[fa[x]];
	return x;
}
bool cmp(int i,int j) {
	return t[i]>t[j];
}
vector<int>G[N];
signed main() {
	n=read();
	int V=0,ans=0;
	for(int i=1; i<=n; i++) {
		t[i]=read();
		fa[i]=id[i]=i;
	}
	for(int i=1; i<=n; i++) V=max(V,b[i]=read());
	sort(id+1,id+1+n,cmp);
	for(int i=1; i<n; i++) {
		int u=read(),v=read();
		G[u].emplace_back(v);
		G[v].emplace_back(u);
	}
	for(int i=1; i<=n; i++) {
		int u=id[i];
		rt[u]=change(rt[u],1,V,b[u]);
		for(int v:G[u]) {
			int y=find(v);
			if(t[y]>t[u]) {
				ans+=u*query(rt[y],1,V,1,b[u])*query(rt[u],1,V,b[u],V);
				ans+=u*query(rt[u],1,V,1,b[u])*query(rt[y],1,V,b[u],V);
				fa[y]=u;
				rt[u]=merge(rt[u],rt[y],1,V);
			}
		}
		ans+=u;
	}
	cout<<ans;
}
```
