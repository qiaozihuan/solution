我不会线性做法。

### 思路

首先考虑所有可能出现在某条直径上的点，只保留这些点及其之间的边，然后求出直径的中点，由直径的性质，所有直径的中点是一样的。直径点数为奇数的有一个中点，为偶数的有两个中点，注意这里定义的直径长度是按点来算的。

先假设直径长度为奇数，我们以中点为根重新建树，考虑每个点被多少条直径经过，设 $c_u$ 表示子树 $u$ 有多少个叶子，也就是直径的端点数，$b_u$ 表示节点 $u$ 属于第几个分支，也就是属于中点的哪个孩子子树。直径两端间的路径必须经过中点，故 $b$ 值相同的两点不可能作为直径。我们想知道节点 $u$ 经过了多少条直径，已知一端的端点数为 $c_u$，其所在的分支的叶子数为 $c_{b_u}$，设总叶子数为 $x$，那么其经过的直径数就为 $c_u\times(x-c_{b_u})$。

而如果直径长度为偶数的话，就有两棵独立的树，属于第一棵树的端点必须和第二棵树的端点配对。若 $u$ 在第二棵树，设第一棵树的叶子个数为 $x$，其经过的直径数就为 $c_u\times x$；若 $u$ 在第一棵树，设第二棵树的叶子个数为 $y$，其经过的直径数就为 $c_u\times y$。

然后考虑单独计算每个颜色的贡献，需要计算包含该颜色节点的直径数。

如果子树 $u$ 内有节点 $v$ 的颜色与 $u$ 相同，那么经过 $v$ 的直径必定经过 $u$，故这种 $v$ 不管，换句话来说，就是我们只在意每个颜色在每条中点到端点的路径上第一次出现的位置，我们把这些位置记录下来，设 $S_i$ 表示颜色 $i$ 的位置集合。

然后按集合大小根号分治，若 $|S_i|\le T$，考虑容斥，枚举每个位置 $u\in S_i$，先加上其经过的直径数，然后再枚举其它与其颜色相同且属于不同分支的位置 $v$，减去经过 $u,v$ 的直径数即可。这里单次的复杂度是 $O(|S_i|^2)$，由于 $|S_i|\le T$，所以 $|S_i|^2\le T|S_i|$，因此：$\sum |S_i|^2\le T\sum |S_i|\le nT$，故该部分的复杂度为 $O(nT)$。

对于 $|S_i|>T$，直接跑 DFS 求出不经过该颜色的点的直径个数，拿总直径数减去就得到了包含该颜色的直径数。单次的复杂度为 $O(n)$，总数 $O(\frac{n}{T})$，该部分的复杂度为 $O(\frac{n^2}{T})$。

取 $T=\sqrt{n}$，总复杂度为 $O(n\sqrt{n})$，常数较小且时限宽松，实测可以通过。

### 代码

```cpp
#include<bits/stdc++.h>
using namespace std;
typedef long long ll;
const int N = 1e6 + 5;
struct Edge{
    int n , v;
} edge[N << 1];
int head[N] , eid;
inline void eadd(int u , int v) {
    edge[++ eid].n = head[u] , edge[head[u] = eid].v = v;
}
int w[N] , dp[N] , dp2[N] , blo[N] , rt , rt2 , len;
bool vis[N];
ll cnt[N];
basic_string<int>g[N] , vs[N];
void dfs(int u , int fa) {
    for(int i = head[u] ; i ; i = edge[i].n) {
        int v = edge[i].v;
        if(v == fa) continue;
        dfs(v , u);
        if(dp[v] + 1 > dp[u]) dp2[u] = dp[u] , dp[u] = dp[v] + 1;
        else if(dp[v] + 1 > dp2[u]) dp2[u] = dp[v] + 1;
    }
    dp[u] = max(dp[u] , 1);
}
void dfs2(int u , int fa , int dep) {
    if(dep + 1 > dp[u]) dp2[u] = dp[u] , dp[u] = dep + 1;
    else if(dep + 1 > dp2[u]) dp2[u] = dep + 1;
    if(fa && (dep + 1 == dp[u] || dep + 1 == dp2[u])) g[u].push_back(fa);
    if(dp[u] + dp2[u] - 1 > len) len = dp[u] + dp2[u] - 1 , rt = rt2 = 0;
    if(dp[u] + dp2[u] - 1 == len) {
        if(len & 1) {
            if(dp[u] == dp2[u]) rt = u;
        } else if(abs(dp[u] - dp2[u]) == 1) {
            if(!rt) rt = u;
            else rt2 = u;
        }
    }
    for(int i = head[u] ; i ; i = edge[i].n) {
        int v = edge[i].v;
        if(v == fa) continue;
        if(dp[v] + 1 == dp2[u] || dp[v] + 1 == dp[u]) g[u].push_back(v);
        if(dp[v] + 1 == dp[u]) dfs2(v , u , dp2[u]);
        else dfs2(v , u , dp[u]);
    }   
}
void dfs3(int u , int fa , int id) {
    bool fl = 0;
    if(!vis[w[u]]) vs[w[u]].push_back(u) , vis[w[u]] = fl = 1 , blo[u] = id; 
    int lf = 1;
    for(auto v : g[u]) {
        if(v == fa) continue;
        dfs3(v , u , id);
        cnt[u] += cnt[v] , lf = 0;
    }
    if(lf) cnt[u] = 1;
    if(fl) vis[w[u]] = 0;
}
ll dfs4(int u , int fa , int del) {
    if(w[u] == del) return 0;
    ll now = 0;
    bool lf = 1;
    for(auto v : g[u]) {
        if(v == fa) continue;
        now += dfs4(v , u , del);
        lf = 0;
    }
    if(lf) return 1;
    return now;
}
ll teamfulness(int n , int k , vector<int>a , vector<int>u , vector<int>v) {
    for(int i = 0 ; i < n - 1 ; i ++) eadd(u[i] + 1 , v[i] + 1) , eadd(v[i] + 1 , u[i] + 1);
    for(int i = 0 ; i < n ; i ++) w[i + 1] = a[i] + 1;
    dfs(1 , 0) , dfs2(1 , 0 , 0);
    int T = min(n * 1.0 , sqrt(n) * 3.0) , c0 = 0 , c1 = 0;
    ll all = 0 , ans = 0;
    if(len & 1) {
        c0 = w[rt];
        for(auto v : g[rt]) {
            dfs3(v , rt , v);
            all += cnt[rt] * cnt[v];
            cnt[rt] += cnt[v];
        }
    } else {
        c0 = w[rt] , c1 = w[rt2];
        for(auto v : g[rt]) {
            if(v == rt2) continue;
            dfs3(v , rt , rt);
            cnt[rt] += cnt[v];
        }
        for(auto v : g[rt2]) {
            if(v == rt) continue;
            dfs3(v , rt2 , rt2);
            all += cnt[v] * cnt[rt];
            cnt[rt2] += cnt[v];
        }
    }
    for(int o = 1 ; o <= k ; o ++) {
        if(o == c0 || o == c1) {
            ans += all;
            continue;
        }
        int m = vs[o].size();
        if(m <= T) {
            for(int i = 0 ; i < m ; i ++) {
                int u = vs[o][i];
                if(len & 1) ans += cnt[u] * (cnt[rt] - cnt[blo[u]]);
                else if(blo[u] == rt2) ans += cnt[u] * cnt[rt];
                else ans += cnt[u] * cnt[rt2];
                for(int j = i + 1 ; j < m ; j ++) {
                    int v = vs[o][j];
                    if(blo[u] == blo[v]) continue;
                    ans -= cnt[u] * cnt[v];
                }
            }        
        } else {
            ans += all;
            ll h = 0;
            if(len & 1) {
                for(auto v : g[rt]) {
                    ll w = dfs4(v , rt , o);
                    ans -= h * w , h += w;
                }
            } else {
                for(auto v : g[rt]) {
                    if(v == rt2) continue;
                    h += dfs4(v , rt , o);
                }
                for(auto v : g[rt2]) {
                    if(v == rt) continue;
                    ans -= dfs4(v , rt2 , o) * h;
                }
            }
        }
    }
    return ans;
}
```
