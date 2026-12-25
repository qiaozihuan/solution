分享一个硬维护的做法。

朴素 dp 是设 $dp_{u,v}$ 表示 $u$ 到 $v$ 最短回文路径的长度，然后 bfs 转移，枚举 $u$ 的前驱 $x$ 和与 $v$ 的后继 $y$。这样是 $\Omicron(n^2m)$ 的。

::::info[什么是前驱和后继]
对于有向边 $(u,v)$，称 $u$ 是 $v$ 的前驱，$v$ 是 $u$ 的后继。
::::

::::info[朴素 dp]
```cpp
void solve(){
	F(i,1,n) F(j,1,n) dp[i][j] = -1;
	queue<pii> q;
	F(i,1,n) dp[i][i] = 0, q.push({i,i});
	F(u,1,n) for (auto [v,w]:go[u]) dp[u][v] = 1, q.push({u,v});
	while (q.size()){
		int u = q.front().fr, v = q.front().sc;
		q.pop();
		for (auto [x,wx]:_go[u]) for (auto [y,wy]:go[v]){
			if (wx == wy && dp[x][y] == -1){
				dp[x][y] = dp[u][v]+2;
                fm[x][y] = {u,v};
				q.push({x,y});
			}
		}
	}
}
```
::::

考虑优化，一个显然的想法是保证每次枚举的 $x,y$ 都是当前 bfs 没有遍历到的，即 $dp_{x,y} = -1$。这里我们简便一些，暴力枚举 $x$，找没有被遍历到的 $y$，时间复杂度为 $\Omicron(nm)$，可以通过。

那么我们相当于维护一个集合 $S_{u,v,c}$，若 $x\in S_{u,v,c}$，则 $x$ 是 $v$ 的后继，$dp_{u,x} = -1$，边 $(v,x)$ 的字母为 $c$。

那么 bfs 中由 $dp_{u,v}$ 更新完 $dp_{x,y}$ 后，我们需要删去一些集合中的数。具体地，对于 $v$ 的所有前驱 $a$，设边 $(a,v)$ 的字母为 $c$，则 $S_{x,a,c}$ 中应删去 $y$，这个可以使用链表维护。

实现上，使用动态的链表会方便很多，但静态链表也可以实现，把 $S$ 的后两维合并一下即可。

时间复杂度 $\Omicron(nm + \Sigma n^2)$，其中 $|\Sigma| = 26$，具体细节看代码，用的静态链表，但是跑出了最劣解 (?)。
::::success[AC 代码]
```cpp
#include <bits/stdc++.h>
using namespace std;
#define F(i,a,b) for(int i=a; i<=b; ++i)
#define pii pair<int,int>
#define fr first
#define sc second
#define pb push_back
const int N = 4e2+10, M = 6e4+10;
int n,m,q,que[N];
char ch[N][N];
vector<pii> go[N],_go[N];
int id[N][N],pre[N][M],nxt[N][M],head[N][N][26];
int dp[N][N];
pii fm[N][N];
void add(int x,int z,int lst,int y){
	nxt[x][id[z][lst]] = y, pre[x][id[z][y]] = lst;
}
void del(int x,int z,int y,int w){
	int a = pre[x][id[z][y]], b = nxt[x][id[z][y]];
	if (a) nxt[x][id[z][a]] = b;
    else head[x][z][w] = b;
    if (b) pre[x][id[z][b]] = a;
}
void solve(){
	F(x,1,n) F(z,1,n){
		vector<int> lst(26,-1);
		for (auto [y,w]:go[z]){
			if (lst[w] == -1) head[x][z][w] = y;
			else add(x,z,lst[w],y);
			lst[w] = y;
		}
	}
	F(i,1,n) F(j,1,n) dp[i][j] = -1;
	queue<pii> q;
	F(u,1,n){
        for (auto [v,w]:_go[u]) del(u,v,u,w);
        dp[u][u] = 0, q.push({u,u});
    }
	F(u,1,n) for (auto [v,_]:go[u]){
        for (auto [a,w]:_go[v]) del(u,a,v,w);
        dp[u][v] = 1, q.push({u,v});
    }
	while (q.size()){
		int u = q.front().fr, v = q.front().sc;
		q.pop();
        int cnt = 0;
		for (auto [x,wx]:_go[u]){
			for (int y = head[x][v][wx]; y; y = nxt[x][id[v][y]]){
				for (auto [z,wz]:_go[y]) del(x,z,y,wz);
				dp[x][y] = dp[u][v]+2;
				fm[x][y] = {u,v};
				q.push({x,y});
			}
		}
	}
}
void getpath(int x,int y){
	int len = dp[x][y], i = 1, j = len;
	vector<char> path(len+1,0);
	while (i < j){
		auto tmp = fm[x][y];
        path[i++] = ch[x][tmp.fr], path[j--] = ch[tmp.sc][y];
		x = tmp.fr, y = tmp.sc;
	}
    if (i == j) path[i] = ch[x][y];
	F(i,1,len) cout << path[i];
}
int main(){
	ios::sync_with_stdio(false); cin.tie(0); cout.tie(0);
	cin >> n >> m;
	F(i,1,m){
		int u,v; char c;
		cin >> u >> v >> c;
        ch[u][v] = c, id[u][v] = i;
		go[u].pb({v,c-'a'}), _go[v].pb({u,c-'a'});
	}
	solve();
	cin >> q;
	F(i,1,q) cin >> que[i];
	F(i,2,q){
		cout << dp[que[i-1]][que[i]] << " ";
		if (dp[que[i-1]][que[i]] != -1) getpath(que[i-1],que[i]);
		cout << "\n";
	}
	return 0;
}
```
::::
