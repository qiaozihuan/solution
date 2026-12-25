$d_u$ 表示根节点到 $u$ 的距离，显然有个 $O(n^2)$ 的 dp：

$$
f_u=\min\{f_v+W_u+V_u\times(d_u-d_v)\}
$$

其中 $v$ 是 $u$ 的祖先。

展开：

$$
f_u=W_u+V_u\times d_u+\min\{f_v+V_u\times d_v\}
$$

那么括号里 $d_v\times V_u+f_v$ 是一个一次函数形式，李超线段树维护一下做完了。

但是这样会有问题，别忘了我们的 $v$ 是 $u$ 的祖先，也就是 dfs 的时候李超线段树中只能插入当前节点到根节点这条路径上的节点，容易转化为离开当前节点时需要将当前节点插入的这根线段在李超树中的影响撤销。

类似可撤销并查集，考虑用一个操作栈维护这个东西。

注意到李超线段树一次更新的是将一个节点 $id$ 对应的区间 $[l,r]$ 的答案改为 $x$，我们记修改答案之前这个节点存的答案是 $y$，那么只需要在栈中放入 $[id,y]$ 即可，表示要将节点 $id$ 的答案改回 $y$。

如何撤销呢？进入节点时记录一下当前栈的大小，离开时一直弹栈直到回到最初大小即可。

因为李超线段树一次最多更新 $\log n$ 个节点，所以直接用栈记录这个操作是对的。

:::success[Code]
```cpp line-numbers
#include<bits/stdc++.h>
using namespace std;
typedef long long ll;
const ll inf = 4e18;
const int N = 1e5 + 5;
ll W[N], V[N], dp[N];
vector<pair<int, int>> g[N];
int n, tot, cnt, top, root, d[N];
struct Line
{
    ll k, b;
    ll get(ll x)
    {
        return k * x + b;
    }
}lines[N];
struct Operation
{
    int node, field, old;
}op[N * 70];
struct Seg
{
    int ls[N * 70], rs[N * 70], minn[N * 70];
    void insert(int& rt, ll l, ll r, int now)
    {
        if(!rt) rt = ++cnt;
        ll mid = l + r >> 1;
        int id = minn[rt];
        if(lines[now].get(mid) < lines[id].get(mid)) op[++top] = {rt, 0, minn[rt]}, id = now, swap(minn[rt], now);
        if(l == r) return;
        if(lines[now].get(l) < lines[id].get(l)) op[++top] = {rt, 1, ls[rt]}, insert(ls[rt], l, mid, now);
        else if(lines[now].get(r) < lines[id].get(r)) op[++top] = {rt, 2, rs[rt]}, insert(rs[rt], mid + 1, r, now);
        return;
    }
    ll query(int rt, ll l, ll r, ll pos)
    {
        if(!rt) return inf;
        ll res = lines[minn[rt]].get(pos);
        if(l == r) return res;
        ll mid = l + r >> 1;
        if(pos <= mid) return min(res, query(ls[rt], l, mid, pos));
        else return min(res, query(rs[rt], mid + 1, r, pos));
    }
}tr;
void del(int ntop)
{
    while(top > ntop)
    {
        if(op[top].field == 0) tr.minn[op[top].node] = op[top].old;
        else if(op[top].field == 1) tr.ls[op[top].node] = op[top].old;
        else tr.rs[op[top].node] = op[top].old;
        top--;
    }
    return;
}
void dfs(int u, int fa)
{
    int ntop = top;
    if(u != 1) dp[u] = W[u] + V[u] * d[u] + tr.query(root, 0, 1e9, V[u]);
    else dp[1] = 0;
    lines[++tot] = {-d[u], dp[u]};
    tr.insert(root, 0, 1e9, tot);
    for(auto [v, w] : g[u])
    {
        if(v == fa) continue;
        d[v] = d[u] + w;
        dfs(v, u);
    }
    del(ntop);
    return;
}
int main()
{
    ios::sync_with_stdio(0);
    cin.tie(0);cout.tie(0);
    // freopen(".in", "r", stdin);
    // freopen(".out", "w", stdout);
    cin >> n;
    for(int i = 1, u, v, w; i < n; i++)
    {
        cin >> u >> v >> w;
        g[u].push_back({v, w});
        g[v].push_back({u, w});
    }
    for(int i = 2; i <= n; i++) cin >> W[i] >> V[i];
    lines[0].b = inf;
    dfs(1, 0);
    for(int i = 2; i <= n; i++) cout << dp[i] << " ";
    return 0;
}
```
:::
