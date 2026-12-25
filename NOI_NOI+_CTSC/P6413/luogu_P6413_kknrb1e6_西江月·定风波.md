不错的题。

本题 dp 本身大约只有橙到黄题难度，不是那么难，所以就不讲了。

注意到 $n,m$ 比较小，我们考虑对于每一个 $i \in [1,n]$，以 $i$ 为起点跑一次 spfa 最短路。然后就能得到一个 DAG。

下面讲几个重点。

### 为什么一定能得到 DAG？

我们可以想一想，如果一个节点到其余节点的最短路上存在一个环，这说明什么？说明出现了负环，而这个图是正权图，所以一定不会存在最短路上有环的情况，于是就得到 DAG。

得到 DAG 后，跑一遍拓扑排序进行 dp 即可。

### 为什么要取模，感觉点数那么少，最短路数目不会很多啊？

我们考虑一下，一共有 $2n-2$ 条边，$i$ 号节点到 $i+1$ 号节点有两条边权相同的边，那么这个时候最短路径数目会指数“爆炸”，就是一个可怕的数目了。

```cpp
#include<bits/stdc++.h>
#define int long long
using namespace std;
const int mod = 1000000007;
int n, m, dis[5141], in[5141];
long long f[5141], ff[5141], ans[5141];
int tpx[5141], js;
bool inq[5141], olw[5141];
struct node{
	int v, c, id;
};
struct edge{
	int u, v, c;
};
vector<node> G[5141];//图
vector<edge> E;//边集
queue<int> q;
queue<int> qq;
void spfa(int s){//对每个节点跑 spfa
    memset(dis, 0x3f, sizeof dis);
    memset(olw, 0, sizeof(olw));
    q.push(s);
    dis[s] = 0;
    while (!q.empty()){
    	int u = q.front();
    	q.pop();
    	inq[u] = 0;
        for (auto vv : G[u]){
			int v = vv.v, c = vv.c;
            if (dis[v] == -1 || dis[u] + c < dis[v]){
                dis[v] = dis[u] + c;
                if (!inq[v]){
                	inq[v] = 1;
                	q.push(v);
				}
            }
		}
    }
    for (int i = 0; i < m; i++)//记录最短路图
        if (dis[E[i].u] + E[i].c == dis[E[i].v])
            olw[i] = 1;
}
void topo_sort(int s) {//拓扑排序 dp
    memset(in, 0, sizeof in);
    memset(f, 0, sizeof f);
    memset(ff, 0, sizeof ff);
    qq.push(s);
    f[s] = 1;
    js = 0;
    for (int i = 0; i < m; i++) 
		if (olw[i])
			in[E[i].v]++;
    while (!qq.empty()) {//拓扑排序主体
    	int u = qq.front();
    	qq.pop();
    	tpx[++js] = u;
        for (auto vv : G[u]){
            if (!olw[vv.id])
				continue;
			int v = vv.v;
            in[v]--;
            if (!in[v])
            	qq.push(v);
            f[v] = (f[v] + f[u]) % mod;
        }
    }
  //  cerr <<"qwq\n"; 
    for (int i = js; i; i--) {
        int u = tpx[i];
		ff[u]++;
        for (auto vv : G[u]){
            if (!olw[vv.id])
				continue;
            ff[u] = (ff[u] + ff[vv.v]) % mod;
        }
    }
}
void solve(int s) {
    spfa(s);
    topo_sort(s);
    for (int i = 0; i < m; i++){
	//	cerr << i << "\n";
		if (olw[i])
			ans[i] = (ans[i] + (long long) 1 * f[E[i].u] * ff[E[i].v] % mod) % mod;//对于每条边进行计数
	}
}
signed main() {
	ios::sync_with_stdio(false);
	cin.tie(0);cout.tie(0);
    cin >> n >> m;
    for (int i = 0; i < m; i++){
    	int u, v, c;
    	cin >> u >> v >> c;
    	G[u].push_back({v, c, i});
    	E.push_back({u, v, c});
	}
    for (int i = 1; i <= n; i++)
		solve(i);
    for (int i = 0; i < m; i++)
    	cout << ans[i] << "\n";
}
```
