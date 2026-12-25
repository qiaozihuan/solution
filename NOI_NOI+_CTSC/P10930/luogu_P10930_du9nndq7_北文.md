纪念一下这一道有点难度的蓝题。  
观察询问的形式，他要我们求出在树上将所有点联通的最短距离。如果了解过**虚树**，就知道树上路径并的计算方法：  
令 $S$ 为需要计算的点集，$l$ 为集合大小，按 dfn 排序后，计算：  
$$\sum\limits_{i=0}^{l} dis[S_i] - \sum\limits_{i=0}^{l-1} dis[lca(S_i, S_{i+1})]-dis[lca(S_1, S_l)]$$  
证明与虚树的证明类似，如果不懂的建议先去学习虚树和树上路径并。  
而我们需要支持加点和删点，每次询问暴力做一遍的话肯定是不行。我们考虑每次加点和删点的时候维护增量。  
这里比较自然地想到，每次加点的时候，查看一下前驱后继，把原来的贡献退掉，再加入新的贡献。删除也是同理的。  
这需要我们用一个数据结构维护支持以下操作：  
1.加入/删除一个数  
2.查找一个数的前驱/后继  
3.二分出一个值所在的位置  
这三个条件 set 都符合，直接使用 set 维护即可。  

```cpp
#include<bits/stdc++.h>
using namespace std;
/*
树上路径并可以通过 dfn 排序然后类似构建虚树的方法解决。  
考虑这题支持加点删点，我们维护有序的当前按 dfn 排好的序列，每次序列修改，
只支持删除一个点，加入一个点，二分出某个位置，查询前驱后继。  
使用 set 维护。 
*/
#define int long long
const int N=1e5+5;
int n, q, h[N], cnt, to[N*2], c[N*2], nxt[N*2];
void add(int u, int v, int w) {
	to[++cnt]=v; 
	c[cnt]=w;
	nxt[cnt]=h[u];
	h[u]=cnt;
}
int dis[N], up[N][20], dep[N], dfn[N], rev[N], tot;
void dfs(int u, int fa) {
	dfn[u]=++tot;
	rev[tot]=u;
	up[u][0]=fa; dep[u]=dep[fa]+1;
	for(int i=1; i<=18; i++)
		up[u][i]=up[up[u][i-1]][i-1];
	for(int i=h[u]; i; i=nxt[i]) {
		int v=to[i];
		if(v==fa) continue ;
		dis[v]=dis[u]+c[i];
		dfs(v, u);
	}
}
int lca(int x, int y) {
	if(dep[x]<dep[y]) swap(x, y);
	for(int i=18; i>=0; i--)
		if(dep[up[x][i]]>=dep[y]) x=up[x][i];
	if(x==y) return x;
	for(int i=18; i>=0; i--)
		if(up[x][i]!=up[y][i])
			x=up[x][i], y=up[y][i];
	return up[x][0];
}

char op[20];
int u;
set<int> S;
int ans, l=0;
void Ins(int u) {
	auto it=S.lower_bound(dfn[u]);
	ans+=dis[u];
	if(S.empty()) l=u;
	else if(it==S.end()) {
		auto it2=prev(it);
		ans-=dis[lca(rev[*it2], u)];
	} else if(it==S.begin()) {
		ans-=dis[lca(rev[*it], u)];
	} else {
		auto it2=prev(it);
		ans+=dis[lca(rev[*it], rev[*it2])];
		ans-=dis[lca(rev[*it], u)];
		ans-=dis[lca(u, rev[*it2])];
	}
	S.insert(dfn[u]);
}
void Del(int u) {
	auto it=S.lower_bound(dfn[u]);
	ans-=dis[u];
	auto it2=prev(it), it3=next(it);
	if(it!=S.begin()) ans+=dis[lca(rev[*it2], rev[*it])];
	if(it3!=S.end())   ans+=dis[lca(rev[*it3], rev[*it])];
	if(it!=S.begin()&&it3!=S.end()) ans-=dis[lca(rev[*it2], rev[*it3])];
	S.erase(it);
}
signed main() {
	scanf("%lld", &n);
	for(int i=1; i<n; i++) {
		int u, v, w;
		scanf("%lld %lld %lld", &u, &v, &w);
		add(u, v, w);
		add(v, u, w);
	}
	dfs(1, 0);
	scanf("%lld", &q);
	for(; q--; ) {
		scanf("%s", op+1);
		if(op[1]=='+') {
			scanf("%lld", &u);
			Ins(u); 
		} else if(op[1]=='-') {
			scanf("%lld", &u);
			Del(u);
		} else {
			if(S.empty()) {
				printf("0\n");
				continue ;
			}
			int l=lca(rev[(*S.begin())], rev[(*(--S.end()))]);
			printf("%lld\n", ans-dis[l]);
		}
	}
	return 0;
}
```
