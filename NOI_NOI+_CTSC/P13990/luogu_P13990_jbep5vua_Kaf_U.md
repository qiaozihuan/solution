实现好难……

---

题意简述：

给定一个大小 $R\times C$ 的网格图，图中每个格子都指向一个与其四联通的格子。

给定 $n$ 个物品，物品 $i$ 位于从第 $P_{r,i}$ 行第 $P_{c,i}$ 列。每一秒，所有物品会沿着所在格子的指向移动一格，但是如果同一时刻有大于 $1$ 个物品位于同一个格子，则这个格子内的所有物品都会被销毁。

现在对于每个物品，报告其被销毁时所在的坐标，或是报告这个物品永远不会被销毁。

---

每个点一条出边，$n$ 个点 $n$ 条边，显然构成内向基环树森林。

森林内不同基环树之间互不影响，按每棵基环树处理，下面以处理一棵为例。

##### 处理树上节点

对于一个非环上节点 $u$ 而言，若以其为根，其子树内有深度相同的若干节点，则这些节点全部会在同一时间到达 $u$ 被销毁。维护子树信息考虑启发式合并：对于环上的每一个点，都将其作为根节点跑一遍整棵树的启发式合并，其中对于会被销毁的物品节点更新答案，不会被销毁的节点则进入环。

为了更新被销毁物品的答案，用于维护的数据结构需要同时记录有物品节点的深度和编号，支持动态空间，且能找到所有同一深度节点与插入新节点。

典，套一个把深度 - 编号作为键 - 值的 `std :: unordered_map` 上去。

对于被销毁的物品更新答案，而在表中的节点表示未被销毁的物品。

##### 处理环上节点

假设当前环以某个节点为起始点，按照出边方向顺序排列的节点依次标号为 $0,1,\dots,k-1$，其中 $k$ 为环大小。

现在环上有两种含物品节点，一种是原本在环上的，另一种是经过若干时刻进入环的。

我们给每个物品一个量表示这个物品进入环的时间，把上面的两种情况分别规约为进入时间为 $0$ 和进入时间为深度的节点。如果某物品在时刻 $t$ 进入环，进入环的位置为 $p$，则当前时刻 $T \ge t$ 时此物品已经移动 $A=T-t$ 步，位于编号为 $P=(p+A) \bmod k$ 的点。

关于判断两点是否相撞，类似的，开一个 `std :: unordered_map` 表示某个位置 $p'$ 处是否已有节点。

但是 $p'$ 的计算方式是困难的，节点间入环和在环上游走的时间都不一定一致，我们需要一个相对的不变量来判断。

观察上方的节点位置 $P=(p+A)\bmod k=(p+T-t)\bmod k$，中，$T$ 是一个变量，将其移至左边，得到 $P-T\equiv p-t\pmod{k}$。此时等号右边是一个相对不变量，即在此式下所有节点的坐标是静止的。

令 $p'=(p-t)\bmod k$ 即可。

两个物品会相撞，当且仅当它们对应的 $p'$ 相同。

后入环的物品会被先入环的物品影响，需要保证按时间顺序处理入环事件，所以我们把事件打包进一个堆做。

并没有做完，还有一个重要问题。

> 若某两个树上物品同时被推入一个既在树上又在环上的点，且有一个环上的物品恰好也被推进这个点，则处理树时树上的物品被销毁，而环上的物品则无事发生。
>
> 因此当发现环上某个点 $x$ 在某时刻会有多物品到达并碰撞时，新建一个空事件放进堆。但并没有真的物品进入环，仅仅表示当前时间当前位置会有一个入环操作，清除环上到达的物品。

做完了。

---

```c++
#include <bits/stdc++.h>
#define break ({break;})
#define continue ({continue;})
#define return(kafu) ({return kafu;})

using namespace std;
typedef long long i64;
typedef double f16;
typedef pair <int, int> pii;

#define gv(x,y) ((x) * c + (y))
const int N = 1e6 + 10, M = 1e5 + 10;
int r, c, n, m, to[N], deg[N], dep[N], ans[N], in[N], qry[M];
vector < vector <int> > ring = {{}};
unordered_map <int, int> d[N];
vector <int> rto[N];
bool apr[N];

struct event { int tim, pos, ori, ty; event (int _t, int _p, int _o, int _ty) : tim (_t), pos (_p), ori (_o), ty (_ty) {} };
struct cmp_event { bool operator () (event x, event y) { return x.tim > y.tim; }; };

queue <int> q;
void toposort ()
{
    for (int i = 0; i < n; i ++)
        if (!deg[i]) q.push (i);
    while (q.size ())
    {
        int cur = q.front (); q.pop ();
        deg[to[cur]] --;
        if (!deg[to[cur]]) q.push (to[cur]);
    }
}

void pcol (int u, int c)
{
    in[u] = c, ring[c].push_back (u), dep[u] = 0;
    if (!in[to[u]]) pcol (to[u], c);
}

vector <int> same;
void merge (int u, int v)
{
    if (d[u].size () < d[v].size ()) swap (d[u], d[v]);
    for (pii e : d[v])
    {
        int de = e.first, id = e.second;
        if (d[u].find (de) != d[u].end ())
            same.push_back (de), ans[id] = u;
        else d[u].insert (e);
    }
}

void proc_tree (int u)
{
    if (apr[u]) d[u].emplace (dep[u], u);
    for (int v : rto[u])
        if (dep[v]) dep[v] = dep[u] + 1, proc_tree (v);
    for (int v : rto[u]) if (dep[v]) merge (u, v);
    for (int w : same)
    {
        auto pos = d[u].find (w);
        if (pos == d[u].end ()) continue;
        // 如果两集合中深度 pos -> first 都有元素, 则更新
        ans[pos -> second] = u, d[u].erase (pos);
    }
    same.clear ();
}

priority_queue <event, vector <event>, cmp_event> itm;
unordered_map <int, int> inr;
void proc_ring (vector <int> r)
{
    int R = r.size ();
    for (int i = 0, u = r[0]; i < R; i ++, u = r[i])
    {
        if (apr[u]) d[u].emplace (dep[u], u);
        for (int v : rto[u])
            if (dep[v]) dep[v] = dep[u] + 1, proc_tree (v);
        for (int v : rto[u]) if (dep[v]) merge (u, v);
        for (int w : same)
        {
            auto pos = d[u].find (w);
            if (pos == d[u].end ()) continue;
            ans[pos -> second] = u;
            itm.emplace (w, i, pos -> second, 0), d[u].erase (pos);;
        }
        same.clear ();
        for (auto e : d[u]) itm.emplace (e.first, i, e.second, 1);
    }
    // 上面与处理树的部分基本相同, 但是要将事件加入堆

    while (itm.size ())
    {
        event cur = itm.top (); itm.pop ();
        int ipos = (cur.pos - cur.tim % R + R) % R;
        auto kafu = inr.find (ipos);
        // ori 是物品的初始位置, kafu -> second 则为找到的其他同一 p' 的节点
        if (kafu != inr.end ())
            ans[cur.ori] = ans[kafu -> second] = r[cur.pos], inr.erase (kafu);
        else if (cur.ty) inr.emplace (ipos, cur.ori);
    }
    inr.clear ();
}

int main ()
{
    cin >> r >> c >> m, n = r * c;
    memset (ans, -1, sizeof (ans)), memset (dep, -1, sizeof (dep));
    for (int i = 0; i < r; i ++)
        for (int j = 0; j < c; j ++)
        {
            char ch; cin >> ch;
            if (ch == '^') to[gv (i, j)] = gv (i - 1, j), rto[gv (i - 1, j)].push_back (gv (i, j));
            else if (ch == '<') to[gv (i, j)] = gv (i, j - 1), rto[gv (i, j - 1)].push_back (gv (i, j));
            else if (ch == 'v') to[gv (i, j)] = gv (i + 1, j), rto[gv (i + 1, j)].push_back (gv (i, j));
            else to[gv (i, j)] = gv (i, j + 1), rto[gv (i, j + 1)].push_back (gv (i, j));
            deg[to[gv (i, j)]] ++;
        }

    toposort ();
    for (int i = 0; i < n; i ++)
        if (deg[i] && !in[i])
            ring.push_back ({}), pcol (i, ring.size () - 1);
    // for (int i = 1; i < ring.size (); i ++, cout << '\n')
    //     for (int v : ring[i]) cout << v << ' ';
    for (int i = 1, x, y; i <= m; i ++)
        cin >> x >> y, qry[i] = gv (x, y), apr[qry[i]] = true;
    for (int i = 1; i < ring.size (); i ++) proc_ring (ring[i]);

    for (int i = 1; i <= m; i ++)
        if (~ans[qry[i]]) cout << ans[qry[i]] / c << ' ' << ans[qry[i]] % c << '\n';
        else cout << "cycle\n";
    return 0;
}
```

##### 关于分离基环树之间的实现

拓扑后染色求出每个环，对每个环分别进行操作。处理完一整棵基环树后记得将所有未清空的数组清空。

另外有关于启发式合并的经典问题：由于子树操作使用了全局数组，一定要处理完每个子树后再合并子树。

---

一点闲话：

给个[帖子](https://www.luogu.com.cn/discuss/1240796)，请不要在调用某个容器的 `erase` 函数后使用被删除的那个迭代器，警钟长鸣。
