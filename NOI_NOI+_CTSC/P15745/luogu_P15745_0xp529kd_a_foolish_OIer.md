限制 $f_{g_i}=g_{f_i}$ 太抽象了，考虑固定 $g_i$，此时我们发现若固定了 $g_i$ 则 $g_{f_i}=f_{g_i}$，也就是位置 $i$ 确定之后位置 $f_i$ 也确定了，于是连边 $i \to f_i$。

由于每一个点出度至多为 $1$，所以除去环剩下的边一定构成一个内向树，考虑一棵树的方案数。

记 $F_{u,i}$ 表示子树 $u$ 满足 $g_u=i$ 下的方案数，转移是平凡的，有 $F_{u,i}=\prod \limits_{fa_v=u} (\sum \limits_{f_j=i} F_{v,j})$，辅助记录一个 $G_{u,i}=\sum \limits_{f_j=i} F_{u,j}$ 即可做到 $O(n^2)$ 转移。

环上的方案数只需要枚举一个起点，然后跑一遍把树的方案乘起来即可，时间复杂度 $O(n^2)$。

```cpp
#include <bits/stdc++.h>
using namespace std;
#define LL long long
#define endl '\n'

const int N = 5e3 + 10;
const int mod = 998244353;

int n;
int a[N],vis[N],vis2[N],deg[N];
int f[N][N],g[N][N];
vector <int> G[N];

void add (int &x,int y){ x += y; if (x >= mod) x -= mod; }
void dfs (int u,int ff){
    for (int i = 1 ; i <= n ; i++) f[u][i] = 1;
    for (auto v : G[u]){
        if (v == ff || vis2[v]) continue;
        dfs(v,u); 
        for (int i = 1 ; i <= n ; i++)
            f[u][i] = (LL)f[u][i] * g[v][i] % mod;
    }
    for (int i = 1 ; i <= n ; i++) add(g[u][a[i]],f[u][i]);
}
void solve(){
    cin >> n;
    for (int i = 1 ; i <= n ; i++){
        cin >> a[i];
        G[i].push_back(a[i]);
        G[a[i]].push_back(i);
        deg[a[i]]++;
    }
    queue <int> q;
    for (int i = 1 ; i <= n ; i++)
        if (!deg[i]) q.push(i);
    while (!q.empty()){
        int u = q.front(); q.pop();
        deg[a[u]]--; vis[u] = 1;
        if (!deg[a[u]]) q.push(a[u]);
    }
    int ans = 1;
    for (int i = 1 ; i <= n ; i++){
        if (vis[i]) continue;
        int now = i;
        vector <int> cyc;
        while(1){
            vis[now] = vis2[now] = 1;
            cyc.push_back(now);
            now = a[now];
            if (now == i) break;
        }
        for (auto j : cyc) dfs(j,0);
        int res = 0;
        for (int k = 1 ; k <= n ; k++){
            int now = k,mul = 1;
            for (auto j : cyc){
                mul = (LL)mul * f[j][now] % mod;
                now = a[now];
            }
            if (now == k) add(res,mul);
        }
        ans = (LL)ans * res % mod;
    }
    cout << ans << endl;
}
int main(){
    #ifndef ONLINE_JUDGE
        freopen("test.in","r",stdin);
        freopen("test.out","w",stdout);
    #endif
    ios::sync_with_stdio(false);
    cin.tie(0); cout.tie(0);
    int T = 1; //cin >> T;
    while (T--) solve();
    return 0;
}
```
