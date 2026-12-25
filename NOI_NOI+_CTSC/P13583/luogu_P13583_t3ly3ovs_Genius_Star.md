简单题，场切了但是没清空两倍炸了。

### 思路：

发现是二选一模型，想到 2-SAT，对于同一颜色的两个点 $u, v$，有如下限制：

- 如果 $u$ 选了则一定不选 $v$。

- 如果 $u$ 没选则一定选 $v$。

- 如果 $v$ 选了则一定不选 $u$。

- 如果 $v$ 没选则一定选 $u$。

然后再来考虑连通块的限制，有一种想法是枚举这个连通块中的一个点，那么以它为根的树有如下限制：

- 对于 $u$ 和它的父亲 $fa$。

- 不选 $fa$ 则一定不选 $u$。

- 选了 $u$ 则一定也要选 $fa$。

于是暴力枚举所有点作为根然后跑 2-SAT 即可 $O(n^2)$；优化是容易的，你发现，对于一种颜色的两个点，一定有一个点在最终连通块中，于是枚举这两个点分别当根即可。

时间复杂度为 $O(n)$。

### 完整代码：

```cpp
#include<bits/stdc++.h>
#define fi first
#define se second
#define lowbit(x) ((x) & (-(x)))
using namespace std;
typedef long long ll;
const int N = 4e5 + 10;
inline ll read(){
    ll x = 0, f = 1;
    char c = getchar();
    while(c < '0' || c > '9'){
        if(c == '-')
          f = -1;
        c = getchar();
    }
    while(c >= '0' && c <= '9'){
        x = (x << 1) + (x << 3) + (c ^ 48);
        c = getchar();
    }
    return x * f;
}
inline void write(ll x){
    if(x < 0){
        putchar('-');
        x = -x;
    } 
    if(x > 9)
      write(x / 10);
    putchar(x % 10 + '0');
}
int n;
int col[N], pos[N][2];
vector<int> E[N];
inline void add(int u, int v){
    E[u].push_back(v);
    E[v].push_back(u);
}
vector<int> G[N];
inline void addg(int u, int v){
    G[u].push_back(v);
}
inline void dfs(int u, int fa){
    for(auto v : E[u]){
        if(v == fa)
          continue;
        addg(u + (n << 1), v + (n << 1));
        addg(v, u);
        dfs(v, u);
    }
}
int top, cnt, ccnt;
int dfn[N], low[N], stk[N], scc[N];
bool vis[N];
inline void tarjan(int u){
    dfn[u] = low[u] = ++cnt;
    stk[++top] = u;
    vis[u] = 1;
    for(auto v : G[u]){
        if(!dfn[v]){
            tarjan(v);
            low[u] = min(low[u], low[v]);
        }
        else if(vis[v])
          low[u] = min(low[u], dfn[v]);
    }
    if(low[u] == dfn[u]){
        ++ccnt;
        while(1){
            int x = stk[top--];
            scc[x] = ccnt;
            vis[x] = 0;
            if(x == u)
              break;
        }
    }
}
inline bool solve(int rt){
    ccnt = cnt = top = 0;
    for(int i = 1; i <= (n << 2); ++i){
        dfn[i] = low[i] = stk[i] = scc[i] = vis[i] = 0;
        G[i].clear();
    }
    for(int i = 1; i <= n; ++i){
        int u = pos[i][0], v = pos[i][1];
        addg(u, v + (n << 1));
        addg(u + (n << 1), v);
        addg(v, u + (n << 1));
        addg(v + (n << 1), u);
    }
    dfs(rt, 0);
    for(int u = 1; u <= (n << 2); ++u){
        if(dfn[u])
          continue;
        tarjan(u);
    }
    for(int u = 1; u <= (n << 1); ++u)
      if(scc[u] == scc[u + (n << 1)])
        return 0;
    // cerr << "Yes\n";
    // cerr << rt << ' ' << scc[1] << ' ' << scc[3] << '\n';
    for(int u = 1; u <= (n << 1); ++u){
        // cerr << scc[u] << ' ' << scc[u + (n << 1)] << '\n';
        if(scc[u] < scc[u + (n << 1)]){
            write(u);
            putchar(' ');
        }
    }
    putchar('\n');
    return 1;
}
int T;
inline void solve(){
    n = read();
    for(int i = 1; i <= (n << 1); ++i){
        pos[i][0] = pos[i][1] = 0;
        E[i].clear();
    }
    for(int i = 1; i <= (n << 1); ++i){
        col[i] = read();
        pos[col[i]][pos[col[i]][0] > 0] = i;
    }
    for(int u, v, i = 1; i < (n << 1); ++i){
        u = read(), v = read();
        add(u, v);
    }
    for(int i = 0; i < 2; ++i)
      if(solve(pos[1][i]))
        return ;
    puts("-1");
}
int main(){
    // freopen("panibaru.in", "r", stdin);
    // freopen("panibaru.out", "w", stdout);
    T = read();
    while(T--)
      solve();
    return 0;
}
```
