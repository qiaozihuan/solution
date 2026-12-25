嘟嘟嘟，大脑旋转。

### 思路：

显然 $T_1$ 一条链在另外一条树 $T_2$ 上是一个连通块的限制有些难做看起来，但是实际上在另外一棵树上也是一棵子树，也满足 $|E| = |V| - 1$，于是考虑维护点减边的值，为 $1$ 的话就合法。

考虑怎么优化暴力，钦定以 $1$ 为根，假设现在依旧维护了对于每个 $i$ 到当前根 $u$ 的点减边的值，考虑将根换到 $v$ 了后（从 $1$ 换下去的），每个点会怎么变化：

- 首先 $v$ 子树内点数减少 $1$，$v$ 外面点数增加 $1$。

- 考虑 $v$ 在 $T_2$ 中向 $v$ 子树外连的边 $(v, uu)$，那么会将以 $v$ 为根时 $uu$ 的子树内的点的边值增加 $1$。

- 考虑 $u$ 在 $T_2$ 中向 $v$ 子树内连的边 $(u, vv)$，那么会使得 $vv$ 子树内的点的边值减少 $1$。

这些东西都容易维护，对于以 $v$ 为根时 $u$ 的子树，是好处理的，如果 $u$ 是 $v$ 祖先，找到 $v \to u$ 路径上 $u$ 下面那个点 $k$，那么此时 $u$ 子树就是 $k$ 子树内外的点；只需要求树上 $k$ 级祖先，直接倍增就行。

使用线段树维护区间加减，全局最小值和最小值个数即可，可以开个栈来维护 dfs 完撤销的操作。

对于枚举 $u$ 在 $T_2$ 中向 $v$ 子树内连的边，你可以提前预处理出来挂在每个边上开个 `vector`，也可以将边的另一个端点按照 dfn 序排序，然后走指针；枚举 $v$ 在 $T_2$ 中向 $v$ 子树外连的边也是可以预处理出来的。

时间复杂度为 $O(n \log n)$。

### 完整代码：

```cpp
#include<bits/stdc++.h>
#define fi first
#define se second
#define lowbit(x) x & (-x)
#define popcnt(x) __builtin_popcountll(x)
typedef long long ll;
using namespace std;
const int N = 1e5 + 10, M = 18;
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
ll ans;
int T, n, cnt;
int dfn[N], id[N], siz[N], w[N], dep[N], fa[M][N], hd[N];
vector<int> E[2][N], V[2][N];
inline void add(bool f, int u, int v){
    E[f][u].push_back(v);
    E[f][v].push_back(u);
}
inline void dfs1(int u, int f){
    for(int i = 1; i < M; ++i)
      fa[i][u] = fa[i - 1][fa[i - 1][u]];
    dfn[u] = ++cnt;
    id[cnt] = u;
    siz[u] = 1;
    for(auto v : E[0][u]){
        if(v == f)
          continue;
        dep[v] = dep[u] + 1;
        fa[0][v] = u;
        dfs1(v, u);
        siz[u] += siz[v];
    }
}
inline bool check(int u, int v){ // u \in sub(v)
    if(dfn[v] <= dfn[u] && dfn[u] <= dfn[v] + siz[v] - 1)
      return 1;
    return 0;
}
inline void dfs2(int u){
    w[u] = w[fa[0][u]] + 1;
    for(auto v : E[1][u]){
        if(!check(u, v))
          continue;
        --w[u];
    }
    for(auto v : E[0][u]){
        if(v == fa[0][u])
          continue;
        dfs2(v);
    }
}
inline int getk(int u, int k){
    for(int i = M - 1; i >= 0; --i)
      if((k >> i) & 1)
        u = fa[i][u];
    return u;
}
inline vector<pair<int, int>> get(int u, int v){ // when v is root, sub u' dfn segments
    if(check(v, u)){
        int k = getk(v, dep[v] - dep[u] - 1);
        vector<pair<int, int>> V;
        if(dfn[k] > 1)
          V.push_back({1, dfn[k] - 1});
        if(dfn[k] + siz[k] <= n)
          V.push_back({dfn[k] + siz[k], n});
        return V;
    }
    return {{dfn[u], dfn[u] + siz[u] - 1}};
}
struct Node{
    int l, r;
    int mn, cnt, tag;
}X[N << 2];
inline void pushup(int k){
    X[k].cnt = 0;
    X[k].mn = min(X[k << 1].mn, X[k << 1 | 1].mn);
    if(X[k].mn == X[k << 1].mn)
      X[k].cnt += X[k << 1].cnt;
    if(X[k].mn == X[k << 1 | 1].mn)
      X[k].cnt += X[k << 1 | 1].cnt;
}
inline void add(int k, int v){
    X[k].mn += v;
    X[k].tag += v;
}
inline void push_down(int k){
    if(X[k].tag){
        add(k << 1, X[k].tag);
        add(k << 1 | 1, X[k].tag);
        X[k].tag = 0;
    }
}
inline void build(int k, int l, int r){
    X[k].l = l, X[k].r = r;
    X[k].tag = 0;
    if(l == r){
        X[k].mn = w[id[l]];
        X[k].cnt = 1;
        return ;
    }
    int mid = (l + r) >> 1;
    build(k << 1, l, mid);
    build(k << 1 | 1, mid + 1, r);
    pushup(k);
}
inline void update(int k, int l, int r, int v){
    if(X[k].l == l && r == X[k].r){
        add(k, v);
        return ;
    }
    push_down(k);
    int mid = (X[k].l + X[k].r) >> 1;
    if(r <= mid)
      update(k << 1, l, r, v);
    else if(l > mid)
      update(k << 1 | 1, l, r, v);
    else{
        update(k << 1, l, mid, v);
        update(k << 1 | 1, mid + 1, r, v);
    }
    pushup(k);
}
struct messg{
    int l, r, v;
}stk[N << 2];
int top = 0;
inline void upd(int l, int r, int v){
    update(1, l, r, v);
    stk[++top] = {l, r, v};
}
inline void dfs3(int u){
    // cerr << u << ' ' << X[1].mn << ' ' << X[1].cnt << '\n';
    if(X[1].mn == 1)
      ans += X[1].cnt;
    for(auto v : E[0][u]){
        if(v == fa[0][u])
          continue;
        int now = top;
        while(hd[u] < (int)V[1][u].size() && check(V[1][u][hd[u]], v)){
            int vv = V[1][u][hd[u]];
            upd(dfn[vv], dfn[vv] + siz[vv] - 1, 1);
            ++hd[u];
        }
        for(auto uu : V[0][v]){
            auto seg = get(uu, v);
            for(auto t : seg)
              upd(t.fi, t.se, -1);
        }
        upd(1, n, 1);
        upd(dfn[v], dfn[v] + siz[v] - 1, -2);
        dfs3(v);
        while(top > now){
            auto t = stk[top--];
            update(1, t.l, t.r, -t.v);
        }
    }
}
inline bool cmp(int x, int y){
    return dfn[x] < dfn[y];
}
inline void solve(){
    ans = 0;
    cnt = 0;
    n = read();
    for(int i = 1; i <= n; ++i)
      E[0][i].clear(), E[1][i].clear(), V[0][i].clear(), V[1][i].clear(), hd[i] = 0;
    for(int u, v, i = 1; i < n; ++i){
        u = read(), v = read();
        add(1, u, v);
    }
    for(int u, v, i = 1; i < n; ++i){
        u = read(), v = read();
        add(0, u, v);
    }
    dep[1] = 0;
    dfs1(1, 1);
    dfs2(1);
    build(1, 1, n);
    for(int u = 1; u <= n; ++u){
        sort(E[1][u].begin(), E[1][u].end(), cmp);
        for(auto v : E[1][u]){
            if(dfn[v] < dfn[u] || dfn[v] >= dfn[u] + siz[u])
              V[0][u].push_back(v);
            else
              V[1][u].push_back(v);
        }
    }
    dfs3(1);
    write(((ans - n) >> 1) + n);
    putchar('\n');
}
int main(){
    T = read();
    while(T--)
      solve();
    return 0;
}
```
