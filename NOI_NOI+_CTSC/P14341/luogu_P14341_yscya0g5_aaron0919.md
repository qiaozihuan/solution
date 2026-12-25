开荒。

这是一个很烂的做法（做其他题做傻了），结果被随机化爆了。

## 17 分

简单，就是如果有一条边 $(u,v)$，那么 $\forall w\in[0,n)\setminus\{u,v\},\operatorname{Query}(u,v,w)\in\{u,v\}$。

直接 $O(N^3)$。

其实是测试用的，一直没发现 `void Bridge(int u, int v)` 中 $u<v$。

:::info[Code]
```cpp
#include <bits/stdc++.h>
using namespace std;

int Query(int u, int v, int w);
void Bridge(int u, int v);

using it3 = array<int, 3>;

map<it3, int> mp;
int ask(int u, int v, int w)
{
    u < v && (swap(u, v), 1);
    v < w && (swap(v, w), 1);
    u < v && (swap(u, v), 1);
    if (mp.count({u, v, w}))
    {
        return mp[{u, v, w}];
    }
    else
    {
        return mp[{u, v, w}] = Query(u, v, w);
    }
}
void link(int u, int v)
{
    // cerr << "link: " << u << ' ' << v << '\n';
    if (u > v)
    {
        Bridge(v, u);
    }
    else
    {
        Bridge(u, v);
    }
}

void Solve(int N)
{
    int cnt = 0;
    for (int i = 0; i < N; ++i)
    {
        for (int j = 0; j < i; ++j)
        {
            int res = 0;
            for (int k = 0; k < N; ++k)
            {
                if (k != i && k != j)
                {
                    res += ask(i, j, k) == i || ask(i, j, k) == j;
                }
            }
            if (res == N - 2)
            {
                link(i, j);
                if (++cnt == N - 1)
                {
                    return;
                }
            }
        }
    }
}

#ifndef ONLINE_JUDGE
#include <cstdio>
#include <cstdlib>
#include <algorithm>
#include <set>
#include <utility>
#include <vector>

namespace
{
    const int MAX_N = 2000;
    const int MAX_CALLS = 100000;

    void WrongAnswer(int code)
    {
        printf("Wrong Answer [%d]\n", code);
        exit(0);
    }

    int N, num_calls;
    std::vector<int> graph[MAX_N];
    std::set<std::pair<int, int>> edges, edges_reported;

    int weight[MAX_N];

    bool Visit(int p, int e, int rt = -1)
    {
        if (p == e)
        {
            ++weight[p];
            return true;
        }
        for (int q : graph[p])
        {
            if (q != rt)
            {
                if (Visit(q, e, p))
                {
                    ++weight[p];
                    return true;
                }
            }
        }
        return false;
    }

} // namespace

int Query(int u, int v, int w)
{
    if (!(0 <= u && u <= N - 1 && 0 <= v && v <= N - 1 && 0 <= w && w <= N - 1 &&
          u != v && u != w && v != w))
    {
        WrongAnswer(1);
    }
    if (++num_calls > MAX_CALLS)
    {
        WrongAnswer(2);
    }
    std::fill(weight, weight + N, 0);
    Visit(u, v);
    Visit(u, w);
    Visit(v, w);
    for (int x = 0; x < N; ++x)
    {
        if (weight[x] == 3)
        {
            return x;
        }
    }
    printf("Error: the input may be invalid\n");
    exit(0);
}

void Bridge(int u, int v)
{
    if (!(0 <= u && u < v && v <= N - 1))
    {
        WrongAnswer(3);
    }
    if (!(edges.count(std::make_pair(u, v)) >= 1))
    {
        WrongAnswer(4);
    }
    if (!(edges_reported.count(std::make_pair(u, v)) == 0))
    {
        WrongAnswer(5);
    }
    edges_reported.insert(std::make_pair(u, v));
}

int main()
{
    if (scanf("%d", &N) != 1)
    {
        fprintf(stderr, "Error while reading input\n");
        exit(1);
    }
    for (int i = 0; i < N - 1; ++i)
    {
        int u, v;
        if (scanf("%d%d", &u, &v) != 2)
        {
            fprintf(stderr, "Error while reading input\n");
            exit(1);
        }
        graph[u].push_back(v);
        graph[v].push_back(u);
        edges.insert(std::make_pair(u, v));
    }

    num_calls = 0;
    Solve(N);
    if (edges_reported.size() != static_cast<size_t>(N - 1))
    {
        WrongAnswer(6);
    }
    printf("Accepted: %d\n", num_calls);
    return 0;
}
#endif
```
:::

## 100 分

以下讲解默认你知道 $\operatorname{query}(u,v,w)$ 为 $u,v,w$ 路径的两两交汇处。

---

你发现这道题和某道题非常像，就是 [P12447 [COTS 2025] 砍树 / Stablo](https://www.luogu.com.cn/problem/P12447)，同样是询问三个点，但是查询不一样。

思路就是考虑加点，我们希望先亲自指定 $0$ 为根，然后将所有点按照深度排序，依次加点，这是 P12447 的做法。

具体的，假设要加入 $w$，我们可以找到一条边 $u,v$ 查询一次 $x=\operatorname{query}(u,v,w)$，通过观察 $x$ 在子树 $u$ 还是子树 $v$ 判定 $w$ 在哪个子树，直接

但是怎么排序？排序很困难，因为 $\operatorname{query}(0,u,v)$ 只能得到 $u,v$ 的 $lca$，根本不支持排序，如果要打分治排序，那还不如打正解。

一个天才般的想法出来了，为什么不直接建虚边，假设现在有一条 $(u,v)$ 的虚边，我们查询 $x=\operatorname{query}(u,v,w)$，如果 $x$ 在 $(u,v)$ 上，那么断开 $(u,v)$，连接 $(u,x),(x,v),(x,w)$ 的边。

具体的，假设我要往 $rt$ 这颗子树里插 $w$，设为 $\operatorname{insert}(rt,w)$：

- 如果 $siz_{rt}=1$，直接连接即可；
- 如果 $siz_{rt}=2$，设 $rt$ 和另一个点为 $u,v$：
  - 如果 $\operatorname{query}(u,v,w)\in\{u,v\}$，直接挂，
  - 否则令结果为 $x$，断开 $(u,v)$，连接 $(u,x),(x,v),(x,w)$。
- 否则找到重心 $ct$，重定为根，单独列出来。

---

考虑怎么判断 $w$ 在 $ct$ 的哪颗子树内，每次可以检查 $w$ 是否位于两颗子树中，把 $ct$ 的所有子树拎出来，每次对两个儿子 $u,v$ 询问 $\operatorname{query}(u,v,w)$，记结果为 $x$。

我先画出来当前情况。

```
     ct ----+
    /  \     \
   u    v    oth
```

### 情况 1

如果 $x\in\{u,v\}$，那么一定是如下情况，交汇处位于 $x$。

```
     ct ----+
    /  \     \
   u(x) v    oth
   |
   w(maybe)
```

直接递归插入 $\operatorname{insert}(x,w)$ 即可。

### 情况 2

如果 $x=ct$，那么一定是如下情况，交汇处位于 $ct$，即 $w$ 在子树 $u,v$ 外。

```
  (x)ct ----+----- w(maybe)
    /  \     \
   u    v    oth
```

把这两颗子树扣掉，继续判。

### 情况 3

$x\not\in\{u,v,ct\}$，那么 $(u,ct)-(ct,v)$ 中肯定漏了个 $x$。

也就例如这样。

```
     ct ----+----- w(maybe)
    /  \     \
   /    x     \
  /    / \     \
 u    w   v    oth

```

我们随便问一下 $\operatorname{query}(u,ct,w)$，结果是 $ct$ 表明交汇处不在 $u$ 子树，直接断开 $(ct,v)$ 插入即可，否则就断开 $(u,ct)$。

### 情况 4

只剩一颗子树了，递归即可。

### 情况 5

不在所有子树内，直接连接 $(ct,w)$ 即可。

### 优化

你发现这样直接打是过不了的，考虑小剪枝，每次判断最大的两颗子树，这样 $w$ 更大概率在这两颗子树内（假设数据随机），否在也可以扣掉尽可能多的点。

---

然后注意一下实现（比如不要把 $rt,ct$ 打反）就行了。

:::info[Code]
```cpp
#include <bits/stdc++.h>
using namespace std;

int Query(int u, int v, int w);
void Bridge(int u, int v);

using it2 = array<int, 2>;
using it3 = array<int, 3>;

int n, used[2048], vis[2048], siz[2048];
vector<int> g[2048];
void link(int u, int v)
{
    g[u].push_back(v), g[v].push_back(u);
}
void unlink(int u, int v)
{
    g[u].erase(find(g[u].begin(), g[u].end(), v)), g[v].erase(find(g[v].begin(), g[v].end(), u));
}
map<it3, int> mp;
int ask(int u, int v, int w)
{
    u < v && (swap(u, v), 1);
    v < w && (swap(v, w), 1);
    u < v && (swap(u, v), 1);
    if (mp.count({u, v, w}))
    {
        return mp[{u, v, w}];
    }
    else
    {
        return mp[{u, v, w}] = Query(u, v, w);
    }
}
int size(int u, int ft)
{
    if (vis[u])
    {
        return 0;
    }
    siz[u] = 1;
    for (int v : g[u])
    {
        if (v != ft)
        {
            siz[u] += size(v, u);
        }
    }
    return siz[u];
}
int center(int u, int sz, int ft)
{
    if (vis[u])
    {
        return -1;
    }
    int rem = sz - 1;
    bool ok = 1;
    for (int v : g[u])
    {
        if (v != ft && !vis[v])
        {
            int res = center(v, sz, u);
            if (res != -1)
            {
                return res;
            }
            rem -= siz[v];
            if (siz[v] > sz / 2)
            {
                ok = 0;
            }
        }
    }
    if (ok && rem <= sz / 2)
    {
        return u;
    }
    return -1;
}
void insert(int rt, int w)
{
    if (size(rt, rt) == 1)
    {
        used[w] = 1;
        return link(rt, w);
    }
    if (siz[rt] == 2)
    {
        int s = rt, t;
        for (int v : g[s])
        {
            if (!vis[v])
            {
                t = v;
            }
        }
        int x = ask(s, t, w);
        if (x == s || x == t)
        {
            used[w] = 1;
            link(x, w);
        }
        else
        {
            // 要拆虚边
            unlink(s, t), link(s, x), link(x, t);
            used[w] = used[x] = 1;
            if (x != w)
            {
                link(x, w);
            }
        }
        return;
    }
    // siz >= 3
    int ct = center(rt, siz[rt], rt);
    size(ct, ct);
    vector<it2> son;
    for (int v : g[ct])
    {
        if (!vis[v])
        {
            son.push_back({siz[v], v});
        }
    }
    // sort(son.begin(), son.end(), greater<>());
    int len = son.size();
    for (int i = 0; i + 1 < len; i += 2)
    {
        int u = son[i][1], v = son[i + 1][1];
        int x = ask(u, v, w);
        if (x == u || x == v)
        {
            vis[ct] = 1, used[w] = 1;
            return insert(x, w);
        }
        if (x == ct)
        {
            vis[u] = vis[v] = 1;
        }
        else
        {
            // 要拆虚边
            int y = ask(u, ct, w);
            if (y == ct) // (u,ct)-(ct,x)-(x,v)
            {
                unlink(ct, v), link(ct, x), link(x, v);
            }
            else // (u,x)-(x,ct)-(ct,v)
            {
                unlink(u, ct), link(u, x), link(x, ct);
            }
            used[w] = used[x] = 1;
            if (x != w)
            {
                link(x, w);
            }
            return;
        }
    }
    if (len & 1)
    {
        return insert(son.back()[1], w);
    }
    else
    {
        return link(ct, w);
    }
}
void Solve(int N)
{
    n = N, used[0] = used[1] = 1, link(0, 1);
    for (int i = 2; i < n; ++i)
    {
        if (!used[i])
        {
            fill(vis, vis + n, 0);
            insert(0, i);
        }
    }
    for (int u = 0; u < n; ++u)
    {
        for (int v : g[u])
        {
            if (u < v)
            {
                Bridge(u, v);
            }
        }
    }
}

#ifndef ONLINE_JUDGE
#include <cstdio>
#include <cstdlib>
#include <algorithm>
#include <set>
#include <utility>
#include <vector>

namespace
{
    const int MAX_N = 2000;
    const int MAX_CALLS = 100000;

    void WrongAnswer(int code)
    {
        printf("Wrong Answer [%d]\n", code);
        exit(0);
    }

    int N, num_calls;
    std::vector<int> graph[MAX_N];
    std::set<std::pair<int, int>> edges, edges_reported;

    int weight[MAX_N];

    bool Visit(int p, int e, int rt = -1)
    {
        if (p == e)
        {
            ++weight[p];
            return true;
        }
        for (int q : graph[p])
        {
            if (q != rt)
            {
                if (Visit(q, e, p))
                {
                    ++weight[p];
                    return true;
                }
            }
        }
        return false;
    }

} // namespace

int Query(int u, int v, int w)
{
    if (!(0 <= u && u <= N - 1 && 0 <= v && v <= N - 1 && 0 <= w && w <= N - 1 &&
          u != v && u != w && v != w))
    {
        WrongAnswer(1);
    }
    if (++num_calls > MAX_CALLS)
    {
        WrongAnswer(2);
    }
    std::fill(weight, weight + N, 0);
    Visit(u, v);
    Visit(u, w);
    Visit(v, w);
    for (int x = 0; x < N; ++x)
    {
        if (weight[x] == 3)
        {
            return x;
        }
    }
    printf("Error: the input may be invalid\n");
    exit(0);
}

void Bridge(int u, int v)
{
    if (!(0 <= u && u < v && v <= N - 1))
    {
        WrongAnswer(3);
    }
    if (!(edges.count(std::make_pair(u, v)) >= 1))
    {
        WrongAnswer(4);
    }
    if (!(edges_reported.count(std::make_pair(u, v)) == 0))
    {
        WrongAnswer(5);
    }
    edges_reported.insert(std::make_pair(u, v));
}

int main()
{
    if (scanf("%d", &N) != 1)
    {
        fprintf(stderr, "Error while reading input\n");
        exit(1);
    }
    for (int i = 0; i < N - 1; ++i)
    {
        int u, v;
        if (scanf("%d%d", &u, &v) != 2)
        {
            fprintf(stderr, "Error while reading input\n");
            exit(1);
        }
        graph[u].push_back(v);
        graph[v].push_back(u);
        edges.insert(std::make_pair(u, v));
    }

    num_calls = 0;
    Solve(N);
    if (edges_reported.size() != static_cast<size_t>(N - 1))
    {
        WrongAnswer(6);
    }
    printf("Accepted: %d\n", num_calls);
    return 0;
}
#endif
```
:::
