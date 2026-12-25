:::info[题意]{open}

给定一棵 $n$ 个节点的树，树上每个节点都有一个字符 `(` 或 `)`，现在要从树上选出一个连通块，使得以连通块深度最浅的节点为根，其到每一个叶子路径上的字符组成的字符串构成合法括号序列。

$n \leq 5\times 10^5$，1.2s，512MB。

:::

刷题赛时考到了，会了，corner case 导致 100 -> 25，没救了。刷题赛挂的分 205pts，实际得分 195pts，没救了。

经典 Trick，`(` 转 $1$，`)` 转 $-1$，然后做一下根到每个节点的前缀和，记为 $s$。

考虑一条路径 $rt \to l$ 是合法的：

* $s_{fa_{rt}} = s_l$。
* 对于路径上每一个点 $u$，$s_{u} \geq s_{fa_{rt}}$。

那么考虑按 $s$ 从大往小加点。

注意到计入答案的 $s_{fa_{rt}} = s_l$ 肯定都是当前全图加入的点的最小值，也就是这一轮新加进来的点。

从大到小枚举 $V$，考虑把所有 $s_x = V$ 加入后，考虑每一个当前的连通块。

如果这个连通块中新加入的点大于等于两个，那么就有机会组成一条路径，则我们可以把**这个连通块中**新加入的点拿出来建虚树。

遍历虚树，考虑 $u = fa_{rt}$ 的情况，那么枚举一个子树，算一下这个子树内的虚树在原图上对应的点数即可。

复杂度 $O(n \log n)$。

:::success[Code]
```c++
#include<bits/stdc++.h>
using namespace std;
const int N = 5e5+5; 
int n, a[N], s[N], cnt, dfn[N];
vector<int> g[N];
int f[N][20], dep[N];
void dfs(int u, int fa){
    dep[u] = dep[fa]+1;
    f[u][0] = fa; for(int i = 1; i <= 19; i++) f[u][i] = f[f[u][i-1]][i-1];
    s[u] = s[fa]+a[u], dfn[u] = ++cnt;
    for(auto v:g[u]) if(v != fa) dfs(v, u);
}
int lg[N];
int lca(int a, int b){
    if(dep[a] > dep[b]) swap(a, b);
    while(dep[a] < dep[b]) b = f[b][lg[dep[b]-dep[a]]];
    if(a == b) return a;
    for(int i = 19; i >= 0; i--) if(f[a][i] != f[b][i]){
        a = f[a][i], b = f[b][i];
    } return f[a][0];
}
struct DSU{
    int f[N];
    vector<int> l[N];
    void init(int n){ for(int i = 1; i <= n; i++) f[i] = i; }
    int finds(int x){ return f[x] == x? x: f[x] = finds(f[x]); }
    void merge(int x, int y){
        int fx = finds(x), fy = finds(y);
        if(fx == fy) return ;
        f[fx] = fy;
    }
} tr;
int tg[N];
vector<int> l[N*2];
set<int> tmp;
vector<int> pt;
void uniq(){
    int k = unique(pt.begin(), pt.end())-pt.begin();
    while(pt.size() > k) pt.pop_back();
}
vector<int> g2[N];
int dp[N], ans, nowV;
void dfs2(int u){
    dp[u] = 0;
    for(auto v:g2[u]){
        dfs2(v);
        dp[u] += dp[v]+dep[v]-dep[u];
        if(s[u] == nowV){
            ans = max(ans, dp[v]+dep[v]-dep[u]+1);
        }
    }
    // if(s[u] == nowV){
    //     ans = max(ans, dp[u]+1);
    // }
}
int main(){
    ios::sync_with_stdio(0);
    cin.tie(0), cout.tie(0);
    cin >> n;
    for(int i = 2; i <= n; i++) lg[i] = lg[i/2]+1;
    for(int i = 1; i <= n; i++){
        char ch; cin >> ch;
        if(ch == '(') a[i] = 1;
        else a[i] = -1;
    }
    for(int i = 1; i < n; i++){
        int u, v; cin >> u >> v;
        g[u].push_back(v), g[v].push_back(u);
    } 
    g[0].push_back(1), g[1].push_back(0);
    dfs(1, 0);
    for(int i = 1; i <= n; i++) l[s[i]+n].push_back(i);
    tr.init(n);
    l[n].push_back(0);
    for(int i = n+n; i >= 0; i--){
        nowV = i-n;
        for(auto x:l[i]) tg[x] = 1;
        for(auto x:l[i]){
            for(auto v:g[x]) if(tg[v]){
                tr.merge(x, v);
            }
        } tmp.clear();
        for(auto x:l[i]) tmp.insert(tr.finds(x));
        for(auto x:l[i]){
            tr.l[tr.finds(x)].push_back(x);
        }
        for(auto rt:tmp){
            // cerr << nowV << " " << rt << '\n';
            if(tr.l[rt].size() <= 1){
                tr.l[rt].clear();
                continue;
            }
            pt.clear();
            for(auto x:tr.l[rt]) pt.push_back(x); //, cerr << x << ' '; cerr << '\n';
            auto cmp = [&](int x, int y){ return dfn[x] < dfn[y]; };
            sort(pt.begin(), pt.end(), cmp), uniq();
            int nowsiz = pt.size();
            for(int i = 1; i < nowsiz; i++){
                pt.push_back(lca(pt[i-1], pt[i]));
            }
            sort(pt.begin(), pt.end(), cmp), uniq();
            for(int i = 1; i < pt.size(); i++){
                int x = lca(pt[i-1], pt[i]), y = pt[i];
                g2[x].push_back(y);
            } dfs2(pt[0]);

            tr.l[rt].clear();
            for(auto x:pt) g2[x].clear(); 
        }
    }
    ans--;
    if(ans < 2) ans = 0;
    cout << ans << '\n';
    return 0;
}
```
:::
