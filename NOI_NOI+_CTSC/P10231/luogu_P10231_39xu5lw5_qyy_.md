### [P10231 [COCI 2023/2024 #4] Putovanje](https://www.luogu.com.cn/problem/P10231)

感觉极其聪明啊，我不会。

#### solution

暴力做法比较显然，当一个点 $k$ 可以作为酒店，当且仅当对于每一个 $d_w\neq -1$ 的 $w$（作为终点）都有 $dis_k=d_w$。（$dis$ 为以 $w$ 作为起点的最短路长度）。

但是这样不同 $w$ 对于 $k$ 的限制是不一样的。所以考虑更改 $dis$ 的定义为，初始 $dis_w=d_w$，边权为 $-1$ 的最长路。这样乍一看没什么变化，但是此时 $k$ 合法的条件就变成对于所有 $w$ 满足 $dis_k=0$。

这个东西相当于多源最短（实际上是长，但是边权为负所以都一样）路。 因为边权固定所以可以 bfs。只是注意起点的距离不一定为 $0$，所以为了保证 bfs 的正确性，需要在 bfs 搜索到第 $d_w$ 层时再插入 $w$。

但是此时的 $dis$ 并不完全等价于原来的定义，不难发现这样得出的答案（$dis_u=0$）$u$ 不能保证它到每个 $w$ 的距离恰好等于 $d_w$（可能会更大） 。所以还要对于每个 $u$ 维护一个集合 $s_u$ 表示 $u$ 在哪些点到酒店的最短路上。$u$ 能作为答案当且仅当同时满足 $d_u=0$ 和 $s_u$ 包含所有 $d_w\neq -1$ 的 $w$。

容易发现，此时 $v$ 在 $u$ 到酒店的充要条件是 $dis_v=dis_u+1$。于是转移最短路的时候直接或上去就好。（但是我犯糖了，我还写了一个拓扑。实际上不需要的。）

维护一个集合又退化成 $O(nm)$ 了，但是你发现这个集合需要的操作只有或，所以 bitset 优化做完。复杂度 $O(\frac{nm}{w})$。

#### code

```cpp
#include <bits/stdc++.h>
using namespace std;
typedef long long ll;
#define pii pair<int,int>
#define fi first
#define se second
#define mkp make_pair
const int maxn=50004,inf=maxn+5;
inline void END(){cout<<0<<'\n';exit(0);}
int n,m,a[maxn];
struct Edge{int to,nxt;}edg[maxn<<3];
int hd[maxn],tt;
inline void add(int u,int v){edg[++tt]={v,hd[u]};hd[u]=tt;}
int lim,d[maxn];
bool vis[maxn];
bitset <maxn> s[maxn];
vector <int> jiw[maxn];
inline void init(){for(int i=1;i<=n;i++){if(~a[i]){s[i].set(i);d[i]=a[i];lim++,jiw[a[i]].emplace_back(i);}else{d[i]=0;}}}
int in[maxn];
inline void bfs(){
	queue <int> pq;
	for(int D=n;D>0;D--){
		for(int u:jiw[D]) pq.push(u);
		while(!pq.empty()&&d[pq.front()]>=D){
			int u=pq.front();pq.pop();
			if(vis[u])continue;vis[u]=1;
			for(int e=hd[u],v;e;e=edg[e].nxt){
				v=edg[e].to;if(vis[v]) continue;
				if(~a[v]&&d[u]-1>a[v]) END();
				if(d[v]<d[u]-1){d[v]=d[u]-1;pq.push(v);}
			}
		}
	}
	for(int u=1;u<=n;u++) for(int e=hd[u],v;e;e=edg[e].nxt){v=edg[e].to;if(d[v]==d[u]-1)in[v]++;}
	while(!pq.empty())pq.pop();for(int u=1;u<=n;u++) if(!in[u]) pq.push(u);
	while(!pq.empty()){
		int u=pq.front();pq.pop();
		for(int e=hd[u],v;e;e=edg[e].nxt){
			v=edg[e].to;if(d[v]!=d[u]-1) continue;
			s[v]|=s[u];in[v]--;if(!in[v])pq.push(v);
		}
	}
}
vector <int> ans;
signed main(){
	ios::sync_with_stdio(0);
	cin.tie(0),cout.tie(0);
	cin>>n>>m;
	for(int i=1,u,v;i<=m;i++){cin>>u>>v;add(u,v);add(v,u);}
	for(int i=1;i<=n;i++)cin>>a[i];
	init();
	if(!lim){cout<<n<<'\n';for(int i=1;i<=n;i++)cout<<i<<' ';return 0;}
	bfs();
	for(int u=1;u<=n;u++) if(d[u]==0&&(int)s[u].count()==lim) ans.emplace_back(u);
	cout<<ans.size()<<'\n';for(int juun:ans)cout<<juun<<' ';
	return 0;
}
```

[submission。](https://www.luogu.com.cn/record/237451491)
