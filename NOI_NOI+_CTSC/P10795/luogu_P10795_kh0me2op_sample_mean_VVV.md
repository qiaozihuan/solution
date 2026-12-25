一道练习所谓的点权多叉重构树的好题，可能这东西听起来有点奇怪，其实与 Kruskal 重构树差不多，只不过一个处理边权，一个处理点权，还有些像点分治。

## 这道题此方法的知识前置

1. Kruskal 重构树（思想）
2. 线段树合并
3. 点分治的部分思想
4. 并查集
5. 离散化

## 正式开始
看到题干，我们可以发现要对答案提供贡献要满足两个条件，而这两个条件与 $x$ 有紧密联系（~废话~），所以我们可以对 $x$ 下手，枚举 $x$ 再找到满足条件的点对，最后计算贡献，而 $x$ 是两个点路径上的 $t$ 最小的点，这样的 $x$ 我们想~不~到可以建一棵 Kruskal 重构树，这样两点的 LCA 就是它们路径上的最小值（此处和之后的最小值未说明都代表 $t$ 最小）了，然后我们减去在同一子树不应被计入答案的点，即容斥一下，再继续递归下去就可以了。这样做的原因是你并不好枚举 $i$ 或 $j$，但可以发现枚举 $x$ 有更好做的方法，然后想到此做法（~虽然不好想就是了~）。

## 方法一：
首先就是很像点分治的正常做法（虽然我最开始不是这么做的，但是题解没有多少讲这个的），构造 Kruskal 重构树后 dfs 一遍，求出每个节点的每个子树的满足条件的点对，但会有算重的部分，刚好是一颗子树大于等于 $v$ 和小于等于 $v$ 的点的乘积，最后减掉即可。维护 $v$ 可以用主席树。建树方式从 $t$ 值大到小枚举一个点，找与其相连的点，若相连的点已经访问过就让当前点成为相连点的连通块的根，那么 $t$ 最小的点就会成为整个树的根。

但是这个方法细节不少，调了我一个小时，具体细节代码中有注释。

这里具体讲解一下```ans += (size[u] - 1) * u;``` 和 ```ans += (query(root[dfn[u] + size[u] - 1], 1, len, w[dfn[u]], w[dfn[u]]) - query(root[dfn[u] - 1], 1, len, w[dfn[u]], w[dfn[u]])) * u;``` 两句，我们知道条件都有等于号，所以枚举到点 $u$ 时 $u$ 也会计入贡献，无论 $u$ 的子树的 $v_j$ 值是多少，都会有点对 $(i,j)$ 符合条件，而当 $v_j=v_i$ 时，点对 $(j,i)$ 也可以计入贡献，但是点对 $(i,i)$ 只能被计入一次，所以 $size[u]-1$ 是为了防止重复算入贡献。

给出代码：
```
//Just Sayori
#include <iostream>
#include <cstdio>
#include <algorithm>
#include <queue>
#include <cstring>
#define int long long
//↑懂的都懂
#define ll long long
#define rnt register int
#define N 200005
#define M 1000000007
using namespace std;
inline ll read()
{
    ll x = 0, f = 1;
    char ch = getchar();
    while (ch < '0' || ch > '9')
    {
        if (ch == '-') f = -1;
        ch = getchar();
    }
    while (ch >= '0' && ch <= '9')
    {
        x = (x << 3) + (x << 1) + (ch ^ 48);
        ch = getchar();
    }
    return x * f;
}
struct edge
{
    int v, next;
} e[N << 1], _e[N << 2];//这里可以用别的命名，我为了好看就用了下划线
int head[N], cnt, _head[N], _cnt;
inline void tdd(int u, int v)
{
    e[++cnt] = {v, head[u]}, head[u] = cnt;
    e[++cnt] = {u, head[v]}, head[v] = cnt;
}
inline void _tdd(int u, int v)
{
    _e[++_cnt] = {v, _head[u]}, _head[u] = _cnt;
    _e[++_cnt] = {u, _head[v]}, _head[v] = _cnt;
}
struct node
{
    int t, id;//v 单独储存，不然排序后 a[i].v!=v[a[i].id]
} a[N];
int n, len, ans;
int b[N], t[N], v[N], w[N], fa[N], dfn[N], root[N], size[N];
bool vis[N];
int find(int a)
{
    return fa[a] == a ? a : fa[a] = find(fa[a]);
}
struct tree
{
    int lc, rc, num;
} s[N << 5];
inline bool cmp(node aa, node bb)
{
    return aa.t > bb.t;
}
void build(int &u, int l, int r)
{
    if (!u) u = ++cnt;
    if (l == r) return;
    int mid = (l + r) >> 1;
    build(s[u].lc, l, mid);
    build(s[u].rc, mid + 1, r);
}
void modify(int &u, int v, int l, int r, int x)
{
    u = ++cnt;//主席树每个节点都要新建
    s[u] = s[v];
    if (l == r) return s[u].num++, void();
    int mid = (l + r) >> 1;
    if (x <= mid) modify(s[u].lc, s[v].lc, l, mid, x);
    else modify(s[u].rc, s[v].rc, mid + 1, r, x);
    s[u].num = s[s[u].lc].num + s[s[u].rc].num;
}
int query(int u, int l, int r, int ls, int rs)
{
    if (ls <= l && r <= rs) return s[u].num;
    int mid = (l + r) >> 1, ans = 0;
    if (ls <= mid) ans += query(s[u].lc, l, mid, ls, rs);
    if (rs >= mid + 1) ans += query(s[u].rc, mid + 1, r, ls, rs);
    return ans;
}
void kruskal()
{
    for (rnt j = 1; j <= n; j++)
    {
        int u = a[j].id;
        for (rnt i = head[u]; i; i = e[i].next)
        {
            int v = find(e[i].v);//记得要 find
            if (!vis[v]) continue;
            fa[v] = u, _tdd(u, v);
        }
        vis[u] = 1;
    }
}
void dfs(int u, int f)
{
    dfn[u] = ++cnt;
    w[cnt] = v[u];
    size[u] = 1;
    for (rnt i = _head[u]; i; i = _e[i].next)
    {
        int v = _e[i].v;
        if (v == f) continue;
        dfs(v, u);
        size[u] += size[v];
    }
}
int q[N];
void work(int u, int f)
{
    int sum = 0;
    for (rnt i = _head[u]; i; i = _e[i].next)
    {
        int v = _e[i].v;
        if (v == f) continue;
        work(v, u);//这里的 w[dfn[u]] 可以用 v[u] 来代替前提是你要把 v[] 改成别的名字。
        int que = query(root[dfn[v] + size[v] - 1], 1, len, w[dfn[u]], len) - query(root[dfn[v] - 1], 1, len, w[dfn[u]], len);
        q[v] = query(root[dfn[v] + size[v] - 1], 1, len, 1, w[dfn[u]]) - query(root[dfn[v] - 1], 1, len, 1, w[dfn[u]]);
        ans -= q[v] * que * u;
        sum += que;
    }
    for (rnt i = _head[u]; i; i = _e[i].next)
    {
        int v = _e[i].v;
        if (v == f) continue;
        ans += q[v] * sum * u;
    }
    ans += (size[u] - 1) * u;
    ans += (query(root[dfn[u] + size[u] - 1], 1, len, w[dfn[u]], w[dfn[u]]) - query(root[dfn[u] - 1], 1, len, w[dfn[u]], w[dfn[u]])) * u;
}
signed main()
{
    n = read();
    for (rnt i = 1; i <= n; i++) a[i].t = read(), a[i].id = i;
    for (rnt i = 1; i <= n; i++) b[i] = v[i] = read(), fa[i] = i;//这里主要不要把 v 跟着去排序，不然无法找到 i 对应的 v。
    for (rnt i = 1; i < n; i++) tdd(read(), read());
    sort(b + 1, b + n + 1);//离散化和按 t 排序。
    len = unique(b + 1, b + n + 1) - b - 1;
    for (rnt i = 1; i <= n; i++)
        v[i] = lower_bound(b + 1, b + len + 1, v[i]) - b;
    sort(a + 1, a + n + 1, cmp);
    kruskal(), cnt = 0;//cnt 要清零，或者用多个变量
    int rt = a[n].id; //t 最小的点就是根
    dfs(rt, 0), cnt = 0;
    build(root[0], 1, len);
    for (rnt i = 1; i <= n; i++) modify(root[i], root[i - 1], 1, len, w[i]);
    work(rt, 0);
    cout << ans;
    return 0;
}
```

## 方法二：
但假如你不想用容斥，也不想建树，你也可以通过排序将 $t_i$ 从大到小枚举，每一次枚举当前点 $u$ 就 枚举与其相连接的点 $v$，如果点 $v$ 已经被访问过，就说明 $t_v \ge t_u$，那么 $v$ 子树上的点与 $u$ 子树上的点的路径上的 $t$ 最小的点就是 $u$，然后就可以计算贡献，这样就不会多算或者少算答案。之后将 $v$ 加入 $u$ 为根的树，使它们连通，这个可以用并查集来维护。

实际上我们是访问与 $u$ 相连的**连通块**，而寻找满足条件的点对就是从与 $u$ 相连且**已经访问过的**的连通块的点和 $v$ 所在的**未访问**连通块的点中分别寻找，设 $l1$ 是已经枚举过的与 $u$ 相连的连通块中 $v\le v_u$ 的个数， $l2$ 是 $v\ge v_u$ 的个数， $n1$ 和 $n2$ 是当前访问的连通块，即 $v$ 所在的连通块的满足条件的点的个数，那么 $ans+=(l1\times n2+l2\times n1)\times u$，然后建一条边使这两个连通块连通，然后 $n1$ 加入 $l1$， $n2$ 加入 $l2$。维护和查询每个点 $v$ 值可以用线段树，这样连通连通块就可以直接使用线段树合并且不需要动态开点，而且要记得离散化。

这个方法的正确性就如图所示：
![](https://cdn.luogu.com.cn/upload/image_hosting/hvqt9t6a.png)

最后给出代码
```
//Just Sayori
#include <iostream>
#include <cstdio>
#include <algorithm>
#include <queue>
#include <cstring>
#define int long long
#define ll long long
#define rnt register int
#define N 200005
#define M 1000000007
using namespace std;
inline ll read()
{
    ll x = 0, f = 1;
    char ch = getchar();
    while (ch < '0' || ch > '9')
    {
        if (ch == '-') f = -1;
        ch = getchar();
    }
    while (ch >= '0' && ch <= '9')
    {
        x = (x << 3) + (x << 1) + (ch ^ 48);
        ch = getchar();
    }
    return x * f;
}
struct edge
{
    int v, next;
} e[N << 1];
int head[N], cnt;
void tdd(int u, int v)
{
    e[++cnt] = {v, head[u]}, head[u] = cnt;
    e[++cnt] = {u, head[v]}, head[v] = cnt;
}
struct node
{
    int t, v, id;
} a[N];
int n, len，ans;
int b[N], t[N], v[N], fa[N], root[N];
bool vis[N];
int find(int a)
{
    return fa[a] == a ? a : fa[a] = find(fa[a]);
}
struct tree
{
    int lc, rc, num;
} s[N << 4];//开八倍空间会 RE。
inline bool cmp(node aa, node bb)
{
    return aa.t > bb.t;
}
void modify(int &u, int l, int r, int x)
{
    if (!u) u = ++cnt;
    if (l == r) return s[u].num++, void();
    int mid = (l + r) >> 1;
    if (x <= mid) modify(s[u].lc, l, mid, x);
    else modify(s[u].rc, mid + 1, r, x);
    s[u].num = s[s[u].lc].num + s[s[u].rc].num;
}
void merge(int &u, int v, int l, int r)
{
    if (!u || !v) return u |= v, void();
    if (l == r) return s[u].num += s[v].num, void();
    int mid = (l + r) >> 1;
    merge(s[u].lc, s[v].lc, l, mid);
    merge(s[u].rc, s[v].rc, mid + 1, r);
    s[u].num = s[s[u].lc].num + s[s[u].rc].num;
}
int query(int u, int l, int r, int ls, int rs)
{
    if (ls <= l && r <= rs) return s[u].num;
    int mid = (l + r) >> 1, ans = 0;
    if (ls <= mid) ans += query(s[u].lc, l, mid, ls, rs);
    if (rs >= mid + 1) ans += query(s[u].rc, mid + 1, r, ls, rs);
    return ans;
}
signed main()
{
    n = read();
    for (rnt i = 1; i <= n; i++) a[i].t = read(), a[i].id = i;
    for (rnt i = 1; i <= n; i++) b[i] = a[i].v = read(), fa[i] = i;
    for (rnt i = 1; i < n; i++) tdd(read(), read());
    sort(b + 1, b + n + 1), sort(a + 1, a + n + 1, cmp);//离散化和按 t 排序。
    len = unique(b + 1, b + n + 1) - b - 1, cnt = 0;
    for (rnt i = 1; i <= n; i++)
        a[i].v = lower_bound(b + 1, b + len + 1, a[i].v) - b, modify(root[a[i].id], 1, len, a[i].v);
    for (rnt i = 1; i <= n; i++)
    {
        int u = a[i].id, l1 = 1, l2 = 1;
        ans += u, vis[u] = 1;
        for (rnt j = head[u]; j; j = e[j].next)//注意 i 和 j 不要写混淆了。
        {
            int v = find(e[j].v);
            if (!vis[v]) continue;
            int n1 = query(root[v], 1, len, 1, a[i].v);
            int n2 = query(root[v], 1, len, a[i].v, len);
            ans += (l1 *n2 + l2 *n1) * u, l1 += n1, l2 += n2;
            fa[v] = u, merge(root[u], root[v], 1, len);//线段树合并与并查集相通。
        }
    }
    cout << ans;
    return 0;
}
```

#### 十年OI一场空，不开```long long```见祖宗！

### 感谢您的观看！

#### 审核辛苦了
