脑子抽了导致没看懂题解。

我们建出最短路树。然后答案肯定只有走最短路加权和不走最短路。

我们枚举每条非树边 $(u, v)$，容易发现 $(u, v)$ 可以替换最短路上的一段。我们记其在最短路上的祖先与最短路第一次相交的节点为 $b_u, b_v$，容易发现路径 $1 \to u \to v \to n$ 与最短路不同的段只有 $b_u \to u \to v \to b_v$。于是我们在 $b_u$ 标记一下有一条距离为距离为 $dis_{1,u}+len_{(u, v)}+dis_{v, n}$ 的路径可以替换 $b_u$ 到以后某点的路径，在 $b_v$ 删除标记。

然后我们枚举最短路上的边，该边被伸长后的最短路即为 $\min\{ dis_{1, n}+w_i, \min_{k \in s_i} k \}$，其中 $k$ 为可替换该边的路径长度，$w_i$ 为可对该边加权的边的最大权。

然后对所有东西取 $\max$ 即可。

复杂度 $\mathrm O(n \log n)$。

Tip：其实 multiset 可以当可删堆用。

```cpp
#include <bits/stdc++.h>
#define llong long long
#define N 300005
#define M 300005
using namespace std;

#define bs (1<<20)
char buf[bs], *p1, *p2;
#define gc() (p1==p2&&(p2=(p1=buf)+fread(buf,1,bs,stdin),p1==p2)?EOF:*p1++)
template<typename T>
inline void read(T& x){
	x = 0; int w = 1;
	char ch = gc();
	while(ch < '0' || ch > '9'){
		if(ch == '-') w = -w;
		ch = gc();
	}
	while(ch >= '0' && ch <= '9')
		x = (x<<3)+(x<<1)+(ch^48), ch = gc();
	x *= w;
}
template<typename T, typename ...Args>
inline void read(T& x, Args& ...y){
	return read(x), read(y...);
}

int n, m, l;
int to[M<<1], nxt[M<<1], id[M<<1], tag[M<<1], head[N], gsiz; llong val[M<<1];
#define mkarc(u,v,w1,w2) (++gsiz, to[gsiz]=v, val[gsiz]=w1, id[gsiz]=w2, nxt[gsiz]=head[u], head[u]=gsiz)
int fa[N], bel[N], vis[N], sta[N], nid[N], eid[N], top;
llong eval[N], dis1[N], dis2[N], ans;

typedef pair<llong, int> Node;
priority_queue<Node, vector<Node>, greater<Node> > pq;

vector<llong> tmp1[N], tmp2[N];
multiset<llong> tmp;

int main(){
	freopen("in.txt", "r", stdin);
	read(n, m);
	for(int i = 1; i <= m; ++i){
		int u, v; llong w; read(u, v, w);
		mkarc(u, v, w, i), mkarc(v, u, w, i);
		eval[i] = w;
	}
	for(int i = m; i >= 1; --i) eval[i] = max(eval[i], eval[i+1]);
	for(int i = 1; i <= n; ++i) dis1[i] = dis2[i] = (llong)1e18+3;
	dis1[1] = 0, pq.emplace(0, 1);
	while(pq.size()){
		int u = pq.top().second; pq.pop();
		if(vis[u]) continue;
		vis[u] = true;
		for(int i = head[u]; i; i = nxt[i]){
			int v = to[i];
			if(dis1[u]+val[i] < dis1[v]){
				dis1[v] = dis1[u]+val[i], fa[v] = u;
				pq.emplace(dis1[v], v);
			}
		}
	}
	for(int i = 1; i <= n; ++i) vis[i] = false;
	dis2[n] = 0, pq.emplace(0, n);
	while(pq.size()){
		int u = pq.top().second; pq.pop();
		if(vis[u]) continue;
		vis[u] = true;
		for(int i = head[u]; i; i = nxt[i]){
			int v = to[i];
			if(dis2[u]+val[i] < dis2[v]){
				dis2[v] = dis2[u]+val[i];
				pq.emplace(dis2[v], v);
			}
		}
	}
	for(int i = 1; i <= n; ++i) vis[i] = false;
	int now = n;
	while(now != 0) bel[now] = now, vis[now] = true, now = fa[now];
	for(int i = 2; i <= n; ++i){
		int j = i;
		while(!bel[j]) sta[++top] = j, j = fa[j];
		while(top) bel[sta[top]] = bel[j], --top;
	}
	now = n;
	while(now != 0) sta[++l] = now, now = fa[now];
	reverse(sta+1, sta+l+1);
	nid[n] = l;
	for(int u = n; u != 1; u = fa[u]){
		for(int i = head[u]; i; i = nxt[i]){
			int v = to[i];
			if(v != fa[u]) continue;
			eid[v] = id[i], nid[v] = nid[u]-1;
			break;
		}
	}
	for(int u = 1; u <= n; ++u){
		for(int i = head[u]; i; i = nxt[i]){
			int v = to[i];
			if(fa[u] == v || fa[v] == u) continue;
			if(bel[u] == bel[v]) continue;
			if(nid[bel[u]] > nid[bel[v]]) continue;
			tmp1[nid[bel[u]]].push_back(dis1[u]+val[i]+dis2[v]);
			tmp2[nid[bel[v]]].push_back(dis1[u]+val[i]+dis2[v]);
		}
	}
	for(int i = 1; i < l; ++i){
		for(llong val : tmp1[i]) tmp.insert(val);
		for(llong val : tmp2[i]) tmp.erase(tmp.lower_bound(val));
		ans = max(ans, min(dis1[n]+eval[eid[sta[i]]+1], tmp.size() ? *tmp.begin() : (llong)1e18+3));
	}
	printf("%lld", ans);
	return 0;
}

```
