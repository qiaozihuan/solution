给一个和官方题解不太一样的做法。

节点 $1$ 的自环可以轻松处理。不考虑 $1$ 自环的情况下，若问题有解，则存在一组解使得路径经过 $1$ 与任意点 $x$ 之间的边时，方向均为 $1$ 指向 $x$。我们不妨构造满足这个条件的方案。

证明：如果存在一条路径经过 $1$ 多次，意味着其包含一个含有 $1$ 的环，此时可以将环上 $1$ 的入边反向，拆成两个以 $1$ 为起点的路径。所以一定存在一组解使得 $1$ 仅在每条路径的开头出现，这意味着原图上 $1$ 的所有边都是向外指的。

设 $d_i$ 表示 $i$ 与 $1$ 之间连边的条数，$deg_i$ 为 $i$ 作为两端均非 $1$ 边端点的次数（自环算两次）。问题等价于将所有两端均非 $1$ 的边定向，使得原图任意添加任意条非 $1$ 点 $i$ 到 $1$ 的有向边后存在欧拉回路。由于每个点的出度可以通过添加与 $1$ 之间的有向边而增加，因此只需要保证每个点的入度 $in_i$ 不小于出度 $out_i$，即 $out_i \le \lfloor \frac{deg_i +d_i}{2} \rfloor$。

对每条端点均非 $1$ 的边，其可以选择给任意一个端点贡献一个出度，于是问题有一个简单的网络流建模，此时判断是否有解以及解的构造都是简单的，$n, m$ 同阶时时间复杂度 $O(n \sqrt n)$。

::::success[代码]
```cpp
#include <bits/stdc++.h>
using namespace std;
 
#define int long long
#define ld long double

const int inf = 1e18, mod = 998244353;
#define MAXN 1000005
const long double eps = 1e-6;

int n, k, s, t, cnt = 1, nxt[MAXN], head[MAXN];
int val[MAXN], dep[MAXN], to[MAXN];

void Add_Edge(int u, int v, int w){
	val[++cnt] = w, to[cnt] = v, nxt[cnt] = head[u], head[u] = cnt;
	val[++cnt] = 0, to[cnt] = u, nxt[cnt] = head[v], head[v] = cnt;
}

bool bfs(){
	for(int i = 1; i <= t; i++)
        dep[i] = 0;
	dep[s] = 1;
	queue<int> q; q.push(s);
	while(!q.empty()){
		int u = q.front(); q.pop();
		for(int i = head[u]; i; i = nxt[i]){
			int v = to[i];
			if(dep[v] || !val[i]) continue;
			dep[v] = dep[u] + 1;
			q.push(v);
		}
	}
	return dep[t] != 0;
}

int dfs(int u, int mxflow){
	if(u == t) return mxflow;
	int ret = 0;
	for(int i = head[u]; i; i = nxt[i]){
		int v = to[i];
		if(dep[v] == dep[u] + 1 && val[i]){
			int tmp = dfs(v, min(mxflow, val[i]));
			val[i] -= tmp;
			val[i ^ 1] += tmp;
			mxflow -= tmp, ret += tmp;
		}
	}
	if(!ret) dep[u] = 0;
	return ret;
}

vector<int> edge[MAXN];
int st[MAXN];

vector<int> stk;

void Euler(int x){
    for(int i = st[x]; i < (int)edge[x].size(); i = st[x]){
        st[x] = i + 1;
        Euler(edge[x][i]);
    }
    stk.push_back(x);
}

void solve(){
    int n, m;
    cin >> n >> m;
    vector<int> u(m + 1, 0), v(m + 1, 0), d(n + 1, 0), deg(n + 1, 0);
    int sr_of1 = 0;
    s = n + m + 1, t = n + m + 2;
    for(int i = 1; i <= m; i++){
        cin >> u[i] >> v[i];
        if(u[i] == 1 && v[i] == 1){
            sr_of1++;
            continue;
        }
        if(u[i] == 1 || v[i] == 1){
            d[u[i] + v[i] - 1]++;
            continue;
        }
        deg[u[i]]++, deg[v[i]]++;
    }
    for(int i = 2; i <= n; i++){
        Add_Edge(i + m, t, (deg[i] + d[i]) / 2);
    }
    int c = 0;
    vector<int> outu(m + 1, 0), outv(m + 1, 0);
    for(int i = 1; i <= m; i++){
        if(u[i] == 1 || v[i] == 1) continue;
        Add_Edge(s, i, 1);
        Add_Edge(i, u[i] + m, 1);
        outu[i] = cnt - 1;
        Add_Edge(i, v[i] + m, 1);
        outv[i] = cnt - 1;
        c++;
    }
    int mxflow = 0;
    while(bfs()) mxflow += dfs(s, inf);
    if(mxflow != c){
        cout << "No\n";
        return;
    }
    vector<int> I(n + 1, 0), O(n + 1, 0);
    for(int i = 1; i <= m; i++){
        if(u[i] == 1 && v[i] == 1) continue;
        if(u[i] == 1 || v[i] == 1){
            edge[1].push_back(u[i] + v[i] - 1);
            O[1]++;
            I[u[i] + v[i] - 1]++;
            continue;
        }
        if(!val[outu[i]]){
            edge[u[i]].push_back(v[i]);
            O[u[i]]++;
            I[v[i]]++;
        }
        else{
            edge[v[i]].push_back(u[i]);
            O[v[i]]++;
            I[u[i]]++;
        }
    }
    for(int i = 2; i <= n; i++){
        while(O[i] < I[i]){
            O[i]++;
            edge[i].push_back(1);
            I[1]++;
        }
    }
    for(int i = 1; i <= n; i++)
        assert(O[i] == I[i]);
    cout << "Yes";
    Euler(1);
    for(int i = (int)stk.size() - 1; i > 0; i--){
        cout << " \n"[stk[i] == 1] << stk[i];
    }
    cout << '\n';
    for(int i = 1; i <= sr_of1; i++)
        cout << "1 1\n";
}

signed main(){
    ios :: sync_with_stdio(false);
    cin.tie(nullptr);
    int t = 1;
    //cin >> t;
    while(t--) solve();
    return 0;
}
```

::::
