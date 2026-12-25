## 题意简述
给定一棵 $n$ 个节点的树，每个节点为白色（$s_u=1$）或黑色（$s_u=0$）。
从根节点 $1$ 出发，求走到每个节点最少需要经过多少个黑色节点。行走时单次移动不能超过 $k$ 条边，多组数据。

## 解题思路
首先考虑一条链的情况，可以直接贪心 $O(n)$ 求出答案。
拓展到树上，注意一次走 $k'$ 步（$1\le k'\le k$）等价于分成 $k'$ 次走一步，不影响答案。因此可以看作初始有 $k$ 的额度，每走一步消耗一个额度；额度为 $0$ 时必须落脚；额度不为 $0$ 时，可以贪心选择是否落脚。落脚后额度重置为 $k$。

记 $f_u$ 为从节点 $u$ 走到最近白色节点的距离，可以用 BFS 在 $O(n)$ 预处理得到。

接下来 DFS 遍历整棵树，贪心行走，记录**当前剩余额度**与**已经经过的黑色节点代价**。走到节点 $u$ 时：
- 若 $u$ 是白色节点，可以在此处落脚，不增加代价，剩余额度重置为 $k$。
- 若 $u$ 是黑色节点：
  1. 若当前剩余额度 $x=0$，必须在当前节点落脚，代价 $+1$，额度重置为 $k$。
  2. 若当前剩余额度 $x\ge f_u$，说明可以走到最近白色节点，在白色节点重置额度后再返回。此时额度更新为 $x=\max(x,k-f_u)$。

遍历过程中记录每个点的最小答案。

## 复杂度分析
每组数据 BFS + DFS，时间复杂度为 $O(n)$。多组数据总复杂度 $O(T\times n)$。

## 代码实现
```cpp
#include<bits/stdc++.h>
typedef long long ll;
using namespace std;
const ll maxn = 5e5 + 5, mod = 998244353, inf = 1e18;
ll n, k, f[maxn], vis[maxn], ans[maxn];
string s;
vector<ll> e[maxn];
void dfs(ll u, ll fa, ll x, ll sum){
    if (s[u] == '1'){
        x = k;
        ans[u] = min(ans[u], sum);
    }else{
        ans[u] = min(ans[u], sum + 1);
        if (x == 0) sum++, x = k;
        if (x >= f[u]) x = max(x, k - f[u]);
    }
    for (auto v : e[u]){
        if (v == fa) continue;
        dfs(v, u, x - 1, sum);
    }
}
int main(){
    ios::sync_with_stdio(false), cin.tie(0), cout.tie(0);
    int t;
    cin >> t;
    while (t--){
        memset(vis, 0, sizeof(vis));
        memset(ans, 0x3f3f3f3f, sizeof(ans));
        memset(f, 0, sizeof(f));
        cin >> n >> k >> s;
        for (ll i = 1; i <= n; i++) e[i].clear();
        s = ' ' + s;
        // s[1] = '1';
        for (ll i = 1; i < n; i++){
            ll u, v;
            cin >> u >> v;
            e[u].push_back(v);
            e[v].push_back(u);
        }
        queue<ll> q;
        for (ll i = 1; i <= n; i++)
            if (s[i] == '1')
                q.push(i), f[i] = 0, vis[i] = 1;
        while (!q.empty()){
            ll u = q.front();
            q.pop();
            for (auto v : e[u]){
                if (vis[v]) continue;
                f[v] = f[u] + 1;
                vis[v] = 1;
                q.push(v);
            }
        }
        dfs(1, 0, k, 0);
        for (ll i = 2; i <= n; i++) cout << ans[i] << " ";
        cout << "\n";
    }
    return 0;
}
```
