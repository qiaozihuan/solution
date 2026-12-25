比较好奇这个题是怎么到紫的，难道有任何关于 DFA 的东西吗？纯在诈骗。

> 题意：给定一个 $n$ 点的有向图，其中有 $m$ 个制指定的终点，每个节点两条出边分别标记为字符 `A,C`，现称一条路径合法当且仅当从节点 $1$ 出发并在任意一个终点结束，且路径边数大于等于 $k$（可以重复经过边和节点）。
>
> 现在需要在所有的合法路径当中，找到由经过的边上依次拼接的字符串中，字典序最小的一个，由于可能很长我们仅关注最后 $\min(len,n)$ 个字符。
>
> 如果找不到一条合法路径或是没有字典序最小的路径，输出 `WA`。

我们将题目看作在图上游走，由于字典序要求最小，可以贪心考虑边 `A`。

那么我们对于到达了点 $u$，仅仅关心从它通过走边权为 `A` 的边是否能存在一条合法路径。

发现我们目前对于合法路径的要求仅仅是让长度 $\ge k$，所以我们令 $f_u$ 为从 $u$ 开始游走，最远能走多远且终点为一个指定的点。

显然我们最开始需要处理每个点 $u$ 从它开始走是否能到终点，这个建返图 BFS 就行。

现在考虑处理 $f$ 怎么求，同样对于一个终点 $x$，如果从其再走一步就不能走到一个合法的点了，那么其就必须作为终止态，$f_x = 0$ 并且放进队列里面跑拓扑序 BFS。

跑完一遍拓扑后会有一些节点既没有被更新到且其也可以往下走到大终点，那么这些点必定处在环中，让 $f_u = +\infty$ 即可。

此时若 $f_1 < k$ 那么一定无解，输出 `WA`。

现在对于一个长度为 $l$，目前到达了点 $u$ 的路径来说，如果此时 $l \ge k$ 并且 $u$ 也为终止点，那么直接结束，否则可以走向 $v$ 当且仅当 $l + 1 + f_v \ge k$，这个贪心顺序考虑 `A,C` 的边就行。

但是我们注意到 $k$ 很大的时候会 TL，我们此时仅管处 $k > n$ 的情况。但是对于一个点，其如果不处于环上，其不论怎么走最多只能往下走 $n - 1$ 次，所以我们对于前面 $k - n$ 次操作，一定是要在环上面走才行。

那这个也是简单的，同样顺次考虑边权为 `A,C` 的边，然后如果 $f_v = +\infty$ 那么就走过去。

接下来我们可以唯一确定行走了 $k - n$ 次后从哪个点 $u$ 开始再走 $n$ 次。

这个过程同上 $k \le n$ 的情况。

但是我们注意到可能不会存在一个最小的字典序，这是因为存在一个边权全是 `A` 的环，并且这上面的所有点都不是终止点。

那如果我们一直在贪心选然后重复走到一个节点，那么说明再从这个节点绕一圈肯定是更小的，所以无解。

本质上就是一个模拟贪心题，好像没有那么难。

:::success[]
```cpp
/*
一个模拟题，我们考虑给定一个有向图贪心找边
然后对于点 i 判断是否合法就在于其最多走多少步可以到达一个终点
然后返图跑拓扑序就行
现在我们可以对于点 u，下一步走到点 v 合法当且仅当 curl + 1 + ml[v] >= k
如果说 k <= n 直接模拟就行
否则我们注意到，k 会有很大，这种情况只能是在环里面
那么我们对于前 $k - n$ 步也是确定的，每次贪心取 A 边看是否能到环
否则走 C 看是否能到环。
后面 n 步同理贪心模拟即可，赛时本来要切的，但是上晚自习去了
怎么到的紫的/yiw，最难的也就是定义吧
*/

#include<iostream>
#include<queue>
#define int long long
using namespace std;

const int N = 1e6 + 5,inf = 2e18;
int son[N][2],head[N],to[N << 1],nxt[N << 1],ecnt;
void adde(int u,int v){ to[++ecnt] = v; nxt[ecnt] = head[u]; head[u] = ecnt; }
bool vis[N],rea[N],ed[N];
int n,m,k,out[N],ml[N],t[N],pth[N];

void solve(){
    cin >> n >> m >> k;
    memset(head,0,sizeof(int) * (n + 5)); ecnt = 0;
    memset(rea,0,sizeof(bool) * (n + 5)); memset(ed,0,sizeof(bool) * (n + 5));
    memset(out,0,sizeof(int) * (n + 5)); memset(ml,-1,sizeof(int) * (n + 5));
    memset(t,-1,sizeof(int) * (n + 5)); memset(vis,0,sizeof(bool) * (n + 5));
    queue <int> q;
    for (int i = 1,x;i <= m;++i) cin >> x, ed[x] = rea[x] = 1, q.emplace(x);
    for (int i = 1;i <= n;++i) cin >> son[i][0] >> son[i][1], adde(son[i][0],i), adde(son[i][1],i);
    while (!q.empty()){
        int now = q.front(); q.pop();
        for (int i = head[now];i;i = nxt[i]) if (!rea[to[i]])
            q.emplace(to[i]), rea[to[i]] = 1;
    } if (!rea[1]) return cout << "WA\n", void();
    for (int i = 1;i <= n;++i) if (rea[i]){
        out[i] = rea[son[i][0]] + rea[son[i][1]];
        if (!out[i]) q.emplace(i);
    } while (!q.empty()){
        int now = q.front(); q.pop();
        if (ed[now]) ml[now] = max(ml[now],0ll);
        for (int i = head[now];i;i = nxt[i]) if (rea[to[i]]){
            --out[to[i]]; ml[to[i]] = max(ml[to[i]],ml[now] + 1);
            if (!out[to[i]]) q.emplace(to[i]);
        }
    } for (int i = 1;i <= n;++i) if (rea[i] && out[i] > 0) ml[i] = inf;
    if (ml[1] < k) return cout << "WA\n", void();
    int r,u = 1;
    if (k > n){
        int delta = k - n,tm = 0;
        while (tm < delta){
            if (t[u] != -1){ u = pth[t[u] + (delta - tm) % (tm - t[u])]; break; }
            t[u] = tm; pth[tm] = u;
            u = (ml[son[u][0]] == inf ? son[u][0] : son[u][1]);
            ++tm;
        } r = n;
    } else r = k;
    string s = "";
    while (1){
        if (r <= 0 && ed[u]) break;
        if (r <= 0){ if (vis[u]) return cout << "WA\n", void(); vis[u] = 1; }
        if (ml[son[u][0]] >= max(0ll,r - 1)) s += 'A', u = son[u][0];
        else if (ml[son[u][1]] >= max(0ll,r - 1)) s += 'C', u = son[u][1];
        else return cout << "WA\n", void();
        --r;
    } if (s.size() > n) s = s.substr(s.size() - n);
    cout << s << '\n';
} signed main(){ int T; cin >> T; while (T--) solve(); }
```
:::
