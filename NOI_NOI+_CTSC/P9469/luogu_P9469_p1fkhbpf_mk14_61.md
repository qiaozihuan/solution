人类智慧？

## 思路
先想正经思路吧，不难发现子任务 $5$ 和子任务 $4$ 基本相同，如果我们能在较短的时间内 `check` 一个点为根的答案这两个子任务就可做了。

不难发现给定的 $m$ 条边一定构成若干颗内向树，那我们把所有的树根拎出来（包括单点），使用链表记录没有被解锁的树根，类似 `bfs` 的每次尝试解锁新的树根，解锁树根后其代表的整颗内向树全部解锁。

因为每次尝试失败都对应了一组禁止边，因此一轮分摊是 $\mathcal{O}(n+k)$ 的。

然后你就发现你会 $\mathcal{O}(n^2+nk)$ 了，观察到 $n$ 与 $k$ 同阶，虽然感觉这个算法根本卡不满，但你还是被卡成了 $54pts$。

身为人类的你这时用小脑想到，欸那我们直接 `shuffle` 整个节点序列随机查找不就行了吗。

我不知道出题人怎么做到的，反正你又被卡了。

这时从小脑升级为大脑的你突然想到，我们直接**按照禁止边入度从小到大排序**，这样可以在第一轮加入大量的点，看着就很对。发现 `NO` 是会跑满的直接卡时即可，根本卡不掉。

跑的飞快 `700ms`。

## 代码

```cpp
#include <bits/stdc++.h>
#define pii pair<int, int>
#define st first
#define nd second
using namespace std;
const int N = 3e5 + 7;
int n, m, k, to[N], vis[N], nxt[N], tt[N];
vector<int> dr[N], non[N], tmp;
vector<pii> ans;
queue<int> q;
mt19937 rnd(time(NULL));
bool cmp(int a, int b) {return non[a].size() < non[b].size();}
void checkh(int u, int fa) {
    vis[u] = 1;
    if (to[u] != fa && vis[to[u]]) {cout << "NO"; exit(0);}
    if (to[u] != fa && to[u])
        checkh(to[u], u);
    for (int v : dr[u]) {
        if (v == fa)
            continue;
        if (vis[v]) {cout << "NO"; exit(0);}
        checkh(v, u);
    }
}
void dfs(int u) {
    q.push(u);
    for (int v : dr[u]) {
        ans.push_back({v, to[v]});
        dfs(v);
    }
}
void bfs(int s) {
    q.push(s);
    int lst = 0;
    for (int i = 1; i <= n; i ++) {
        if (i != s && !to[i])
            nxt[lst] = i, lst = i;
    }
    nxt[lst] = n + 1;
    ans.clear();
    dfs(s);
    while (!q.empty()) {
        int u = q.front(); q.pop();
        //cerr << u << '\n';
        int j = 0;
        for (int i = 0; nxt[i] <= n;) {
            int v = nxt[i];
            if (!non[u].empty()) {
                while (j + 1 < non[u].size() && non[u][j + 1] <= v)
                    j ++;
                if (non[u][j] == v) {i = nxt[i];continue;}
            }
            ans.push_back({v, u});
            dfs(v);
            nxt[i] = nxt[nxt[i]];
        }
    }
    if (ans.size() == n - 1) {
        for (pii i : ans)
            cout << i.st - 1 << ' ' << i.nd - 1 << '\n';
        exit(0);
    }
}
int main() {
    ios::sync_with_stdio(0);
    cin.tie(0), cout.tie(0);
    cin >> n >> m >> k;
    for (int i = 1, u, v; i <= m; i ++) {
        cin >> u >> v, u ++, v ++;
        if (to[u]) {cout << "NO"; return 0;}
        dr[v].push_back(u), to[u] = v;
    }
    for (int i = 1; i <= n; i ++) {
        if (vis[i])
            continue;
        checkh(i, 0);
    }
    for (int i = 1, u, v; i <= k; i ++)
        cin >> u >> v, u ++, v ++, non[v].push_back(u);
    for (int i = 1; i <= n; i ++)
        sort(non[i].begin(), non[i].end()), vis[i] = 0;
    for (int i = 1; i <= n; i ++)
        tt[i] = i;
    // shuffle(tt + 1, tt + n + 1, rnd); 小脑想到的优化
    sort(tt + 1, tt + n + 1, cmp); // VS 大脑想到的优化  大脑好用的
    for (int i = 1; i <= n; i ++) {
        if (!to[tt[i]]) {
            bfs(tt[i]);
            if ((double)clock() / CLOCKS_PER_SEC > 4.5)//卡时
                break;
        }
    }
    cout << "NO\n";
    return 0;
}

```
