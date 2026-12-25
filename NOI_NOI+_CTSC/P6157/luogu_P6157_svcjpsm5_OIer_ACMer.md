# 题目解析：

本题我们一开始肯定会从概率论下手，所以，我们要在处理每次输入的两点开始前设置随机数种子，原因的话，每个学过概率论的人都知道这是为了什么。

接着，我们从题目条件下手，如果 $x$ 的点权小于 $y$ 的点权，则最终取余的结果就是 $x$ 的权值，最终结果注定小于 $y$ 的权值。所以如果要让所选出来的数相互取模之后尽可能的大，就要让两数中较小的那一个数作为 $x$ 点，较大的数作为 $y$。所以只需要知道**每一次链中的最大值和严格次大值**，以及剩下的**整棵树**，注意，不是子树中的最大值和严格次大值就行了。这部分，我们想到了什么，对，树链剖分和线段树，代码有点长，不过还好，都是板子。

我们先用第一次深度优先搜索计算每个子树的大小，接着，我们再在 $son$ 数组里记录每个节点的重儿子，注意，我们同时还要记录每个点的父节点是什么以及当前节点的深度，这是树链剖分必不可少的。

第二次深度优先搜索时，我们要连接重链，同时标记每个点的深度优先搜索序号同时，我们还要保证每条重链的点的深度优先搜索序都是连续的毕竟我们之后要用线段树进行维护。

唯一要注意的是线段树二分时要保证每次恰好把一段数分完，不要有空的，而且在更新树链剖分的子树大小时注意加减关系。

# 代码如下：

```

#include <bits/stdc++.h>
using namespace std;
#define N 4000009
#define int long long
inline int read()
{
    register int x = 0, f = 1;
    char ch = getchar();
    while (ch < '0' || ch > '9')
    {
        if (ch == '-')
        {
            f = -1;
        }
        ch = getchar();
    }
    while (ch >= '0' && ch <= '9')
    {
        x = x * 10 + ch - '0';
        ch = getchar();
    }
    return x * f;
}
const int inf = INT_MAX;
struct node
{
    int to, next;
} edge[N * 4];
int head[N], k;
int n;
int dfn[N], dep[N], siz[N], son[N], f[N], top[N], cnt = 0;
int po[N], w[N];
void add(int x, int y)
{
    edge[++k].to = y;
    edge[k].next = head[x];
    head[x] = k;
}
void dfs1(int u, int fa)
{
    siz[u] = 1, f[u] = fa, dep[u] = dep[fa] + 1;
    for (int i = head[u]; i; i = edge[i].next)
    {
        int v = edge[i].to;
        if (v == fa)
        {
            continue;
        }
        dfs1(v, u);
        siz[u] += siz[v];
        if (siz[son[u]] < siz[v])
        {
            son[u] = v;
        }
    }
}
void dfs2(int u, int tmp)
{
    dfn[u] = ++cnt;
    top[u] = tmp;
    po[cnt] = w[u];
    if (!son[u])
    {
        return;
    }
    dfs2(son[u], tmp);
    for (int i = head[u]; i; i = edge[i].next)
    {
        int v = edge[i].to;
        // cout << "xiayige:" << v << endl;
        if (v == f[u] || v == son[u])
        {
            continue;
        }
        dfs2(v, v);
    }
}
struct Info
{
    pair<int, int> maxv;
} tree[N << 2];
pair<int, int> mergemax(pair<int, int> a, pair<int, int> b)
{
    pair<int, int> c;
    c.first = max(a.first, b.first);
    if (a.first != b.first)
    {
        c.second = min(a.first, b.first);
        c.second = max(c.second, max(a.second, b.second));
        return c;
    }
    c.second = max(a.second, b.second);
    return c;
}
void build(int u = 1, int l = 1, int r = n)
{
    if (l == r)
    {
        return void(tree[u].maxv = {po[l], -inf});
    }
    int mid = (l + r) >> 1;
    build(u << 1, l, mid), build(u << 1 | 1, mid + 1, r);
    tree[u].maxv = mergemax(tree[u << 1].maxv, tree[u << 1 | 1].maxv);
}
void modify(int pos, int v, int u = 1, int l = 1, int r = n)
{
    if (l > pos || r < pos)
    {
        return;
    }
    if (l == r)
    {
        return void(tree[u].maxv = {tree[u].maxv.first + v, -inf});
    }
    int mid = (l + r) >> 1;
    modify(pos, v, u << 1, l, mid);
    modify(pos, v, u << 1 | 1, mid + 1, r);
    tree[u].maxv = mergemax(tree[u << 1].maxv, tree[u << 1 | 1].maxv);
}
pair<int, int> query(int ln, int rn, int u = 1, int l = 1, int r = n)
{
    if (l > rn || r < ln)
    {
        return make_pair(-inf, -inf);
    }
    if (l >= ln && r <= rn)
    {
        return tree[u].maxv;
    }
    int mid = (l + r) >> 1;
    return mergemax(query(ln, rn, u << 1, l, mid), query(ln, rn, u << 1 | 1, mid + 1, r));
}
pair<int, int> ask(int u, int v)
{
    pair<int, int> ans = {-inf, -inf};
    while (top[u] != top[v])
    {
        if (dep[top[u]] < dep[top[v]])
        {
            swap(u, v);
        }
        ans = mergemax(ans, query(dfn[top[u]], dfn[u]));
        u = f[top[u]];
    }
    if (dep[u] > dep[v])
    {
        swap(u, v);
    }
    ans = mergemax(ans, query(dfn[u], dfn[v]));
    return ans;
}
mt19937 rnd(233);
struct FHQ
{
    int son[2];
    int val, key, siz;
} edge1[N * 3];
int cur, root, x, y, z;
int newnode(int x)
{
    edge1[++cur].val = x;
    edge1[cur].key = rnd();
    edge1[cur].siz = 1;
    return cur;
}
// int newnode(int x)
// {
//     edge[++cur].val = x;
//     edge[cur].key = rnd();
//     edge[cur].siz = 0;
//     return cur;
// }
void pull(int u)
{
    edge1[u].siz = edge1[edge1[u].son[0]].siz + edge1[edge1[u].son[1]].siz + 1;
}
int merge(int u, int v)
{
    if (!u || !v)
    {
        return u | v;
    }
    if (edge1[u].key <= edge1[v].key)
    {
        edge1[u].son[1] = merge(edge1[u].son[1], v);
        pull(u);
        return u;
    }
    else
    {
        edge1[v].son[0] = merge(u, edge1[v].son[0]);
        pull(v);
        return v;
    }
}
void split(int u, int p, int &x, int &y)
{
    // cout << "u=" << u << ' ';
    // cout << "p=" << p << ' ';
    // cout << "x=" << x << ' ';
    // cout << "y=" << y << endl << endl;
    if (!u)
    {
        return void(x = y = 0);
    }
    if (edge1[u].val <= p)
    {
        x = u;
        split(edge1[u].son[1], p, edge1[u].son[1], y);
    }
    else
    {
        y = u;
        split(edge1[u].son[0], p, x, edge1[u].son[0]);
    }
    pull(u);
}
void insert(int a)
{
    split(root, a, x, y);
    root = merge(merge(x, newnode(a)), y);
}
void del(int a)
{
    split(root, a, x, z);
    split(x, a - 1, x, y);
    y = merge(edge1[y].son[0], edge1[y].son[1]);
    root = merge(merge(x, y), z);
}
int kth(int now, int k)
{
    while (true)
    {
        // cout << "now=" << now << endl;
        if (k <= edge1[edge1[now].son[0]].siz)
        {
            now = edge1[now].son[0];
        }
        else if (k == edge1[edge1[now].son[0]].siz + 1)
        {
            return now;
        }
        else
        {
            k -= edge1[edge1[now].son[0]].siz + 1, now = edge1[now].son[1];
        }
    }
    // cout << endl << endl;
}
int findpre(int a)
{
    split(root, a - 1, x, y);
    int res = edge1[kth(x, edge1[x].siz)].val;
    root = merge(x, y);
    // cout << "gen:" << root << endl;
    return res;
}
signed main()
{
    n = read();
    for (int i = 1; i < n; i++)
    {
        int a, b;
        a = read();
        b = read();
        add(a, b), add(b, a);
    }
    for (int i = 1; i <= n; i++)
    {
        w[i] = read();
        insert(w[i]); 
    }
    dfs1(1, 0);
    dfs2(1, 1); 
    build();
    int q;
    q = read();
    for (int i = 0; i < q; i++)
    {
        int op, xx, yy;
        op = read();
        xx = read();
        yy = read();
        if (op == 0)
        {
            del(w[xx]);
            w[xx] += yy;
            insert(w[xx]);
            modify(dfn[xx], yy);
        }
        else
        {
            pair<int, int> res = ask(xx, yy);
            if (res.second == -inf)
            {
                cout << "-1\n";
                continue;
            }
            del(res.first);
            del(res.second);
            int ret = findpre(findpre(inf));
            insert(res.first);
            insert(res.second);
            cout << res.second << " " << ret << "\n";
        }
    }
    return 0;
}

```
