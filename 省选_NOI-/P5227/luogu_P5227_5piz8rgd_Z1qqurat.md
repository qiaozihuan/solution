借这个题讲一下线段树分治。

## 通式（时间分治）

其实就是一种维护分治的方式。每个限制条件会在某一个时间段出现，要求我们维护每个时间节点对应的一些信息，比如连通性。最直接的方法是对每个时间维护一个状态，然后对于每个条件暴力加入其有效区间，这样是 $n ^ 2$ 的。

不难发现这可以看做是某种意义下的**区间覆盖**。区间覆盖问题咋优化啊？**线段树**。线段树利用**将每个区间拆分为至多 $\log n$ 个区间**，将复杂度降为 $\mathcal{O}(n \log n)$。其实这可以类比一下线段树优化建图，这也是某种意义上的区间覆盖。

那么我线段树上每个节点 $(cur, l, r)$ 维护的是 $[l, r]$ 这段时间内的信息，那么如果有一个限制条件在 $[x, y]$ 内有效，我们将其拆为 $\log (y - x + 1)$ 个区间，然后在这些区间对应的节点上加上这个条件。所以说实际上 $[l, r]$ 所对应的信息是**从节点 $(cur, l, r)$ 一路到线段树上根节点的所有信息取并**。

那么可以大致写出以下伪代码：

```cpp
void modify(int cur, int l, int r, int x, int y, Condition) {
    if(x <= l && r <= y) {
        Add Condition to (cur, l ,r);
    }
    int mid = (l + r) >> 1;
    if(x <= mid) modify(cur << 1, l, mid, x, y, e);
    if(y > mid) modify(cur << 1 | 1, mid + 1, r, x, y, e);
    return ;
}

void query(int cur, int l, int r) {
    Answer(l, r); //目前的结果
    Get the answer of [l, r] -> Answer(l, r);
    //[l, r] 的子区间会继承 [l, r] 的状态，也就是 Answer(l, r)
    if(l == r) {
        ans[l] = Answer(l, r);
        Undo the options of [l, r];
      return ;
    }
    int mid = (l + r) >> 1;
    query(cur << 1, l, mid);
    query(cur << 1 | 1, mid + 1, r);
    Undo the options of [l, r];
    return ;
}
```

## 【模版】线段树分治

它问你每个时刻是不是二分图啊。二分图的判定可以通过黑白染色判奇环，但是这样对于每个时刻都要重新跑一遍 dfs，**不能继承父亲的状态**，没法线段树分治。考虑一种用**扩展域并查集（又名种类并查集）**的数据结构判定二分图。咋做？将每个点拆为 $u, u + n$ 两个点，每次连边的时候 ```merge(u, v + n), merge(u + n, v)```，然后查询的时候判断 ```getroot(u) != getroot(v)``` 即可。想一想，如果 ```getroot(u) == getroot(v)```，且我们即将把 $u, v$ 连接，而 $u, v$ 之间已经有路径连接，那么肯定是一条形如 $u \rightarrow s_1 + n \rightarrow s_2 \rightarrow s_3 + n \rightarrow \cdots \rightarrow s_i + n \rightarrow v$ 的路径，而根据我们的连边方式，肯定是编号大于 $n$ 和小于等于 $n$ 的节点交替出现。所以 $u, v$ 之间必然有偶数条边，连接上 $u, v$ 之后就会出现奇环，不是二分图了。因此这种**拆点做扩展域并查集判二分图的做法**是正确的。

那么我们维护一个**可撤销的扩展域并查集**表示目前的状态，然后线段树分治做就可以了，没有什么太大的问题，主要是注意把 $ans(cur, l, r)$ 的答案和状态下传给儿子以及判完 $(cur, l, r)$ 或者 $(cur, l, r)$ 时不是二分图的情况下要马上撤销所有加的边并且 ```return ;```。

然后这个模版题需要将输入的 $l$ 加 $1$，因为它问的是每个时间段的答案而不是时刻，这样方便做一些。我的代码没有天城燐音帅，嫌丑的话可以去看 RISKY VENUS 里面的天城燐音特写镜头！

```cpp
#include <iostream>
#include <cstdio>
#include <algorithm>
#include <cstring>
#include <cmath>
#include <vector>
#include <stack>
#define ll long long
#define pii pair<int, int>
#define mr make_pair
#define fi first
#define se second
using namespace std;
const int N = 2e5 + 5;
int n, m, k;
bool ans[N];

struct DSU{
    int siz[N << 1], fa[N << 1]; //扩展域并查集
    stack <int> opt;
    void init() {
        for (int i = 1; i <= (n << 1); ++i) {
            fa[i] = i, siz[i] = 1;
        }
        return ;
    }
    int getroot(int x) {
        if(fa[x] == x) return x;
        return getroot(fa[x]);
    }
    void merge(int x, int y) {
        x = getroot(x), y = getroot(y);
        if(x == y) return ;
        if(siz[x] > siz[y]) swap(x, y);
        siz[y] += siz[x], fa[x] = y;
        opt.push(x); return ;
    }
    void undo() {
        if(opt.empty()) return ;
        int u = opt.top(); opt.pop();
        siz[fa[u]] -= siz[u], fa[u] = u;
        return ;
    }
    void del(int cnt) {
        while(opt.size() > cnt) undo();
        return ;
    }
}D;

vector <pii> tr[N << 2];

void modify(int cur, int l, int r, int x, int y, pii e) {
    if(x <= l && r <= y) {
        tr[cur].push_back(e); return ;
    }
    int mid = (l + r) >> 1;
    if(x <= mid) modify(cur << 1, l, mid, x, y, e);
    if(y > mid) modify(cur << 1 | 1, mid + 1, r, x, y, e);
    return ;
}

void query(int cur, int l, int r) {
    int cnt = D.opt.size();
    for (int i = 0; i < tr[cur].size(); ++i) {
        int u = tr[cur][i].fi, v = tr[cur][i].se;
        if(D.getroot(u) == D.getroot(v)) {
            D.del(cnt); return ;
        }
        D.merge(u, v + n), D.merge(u + n, v);
    }
    if(l == r) {
        ans[l] = 1;
        D.del(cnt); return ;
    }
    int mid = (l + r) >> 1;
    query(cur << 1, l, mid);
    query(cur << 1 | 1, mid + 1, r);
    D.del(cnt); return ;
}

int main() {
    scanf("%d %d %d", &n, &m, &k);
    D.init();
    for (int i = 1; i <= m; ++i) {
        int u, v, l, r; scanf("%d %d %d %d", &u, &v, &l, &r);
        l++; if(l > r) continue;
        modify(1, 1, k, l, r, mr(u, v));
    }
    query(1, 1, k);
    for (int i = 1; i <= k; ++i) {
        if(ans[i]) puts("Yes");
        else puts("No");
    }
    return 0;
}
```

## 例题



### CF1140F Extending Set of Points  

* 题目大意：现有一个二维平面，有一个点集 $S$，初始时 $S$ 为空；$q$ 次操作，每次往 $S$ 中加入/删除一个点 $(x, y)$，每次操作后需要输出如果对目前的集合 $S$ 的扩展集合的大小。

  对点集 $S$ 的扩展定义为若点 $(x, y)$ 满足存在一组 $a, b$ 使得 $(a, b), (a, y), (x, b) \in S$，那么将 $(x, y)$ 加入 $S$ 直至不再存在这样满足条件的 $(x, y)$。注意询问后不会真正地扩展 $S$。

* 考虑如果只有一次询问怎么做？注意到**二维平面内点的问题其实可以看作两点之间连边**。将行和列看作点，那么假设第 $x$ 行对应点 $C_x$，第 $y$ 列对应点 $R_y$，那么点集 $S$ 中存在点 $(x, y)$ 相当于将 $C_x$ 和 $R_y$ 之间连边。行和列之间连边，你想起了什么？~~天城燐音。~~**连出来的图一定是二分图。**

  那么想一想扩展中一次加入 $(x, y)$ 象征着什么？其实你可以把它看作**将一条长度为 $3$ 的增广路 $x \rightarrow b \rightarrow a \rightarrow y$ 首尾相连**。那这么扩展之后的图有什么性质？~~还是二分图（这不废话？）~~，**连完的图一定是一个完全二分图。**为什么？感性理解一下，如果是长度为 $3$ 的增广路，那么连完之后这 $4$ 个点一定是连满的，如果是长度为 $5$ 的增广路就会被分为两段长为 $3$ 的增广路，然后会有出现两条长为 $3$ 的增广路，最后一共四次连边就能让这 $6$ 个点连满（可以自己画图理解下）。那么问题就转化为了维护每个连通块内左部点和右部点的数量，相乘后加起来即可。

  这怎么维护？并查集记录每个点 $u$ 所在的连通块内左部点数量 $sz1_u$ 和右部点所在连通块内右部点数量 $sz2_u$，如果 $u$ 是左部点（这里钦定 $C_x$ 为左部点）则 $sz1_u = 1$（初始值），反之亦然。

* 多组询问？每个点相当于是有一个出现的时间段，果断线段树分治+可撤销并查集。

一些具体的实现看代码。

```cpp
#include <iostream>
#include <cstdio>
#include <algorithm>
#include <cstring>
#include <cmath>
#include <vector>
#include <stack>
#include <map>
#define ll long long
#define mr make_pair
#define pii pair<int, int>
#define fi first
#define se second
using namespace std;
const int N = 6e5 + 5;
int n = 3e5, q;
ll num[N];
map <pii, int> mp;

struct DSU{
    int sz1[N], sz2[N], fa[N];
    ll ans;
    stack <int> opt;
    void init() {
        ans = 0;
        for (int i = 1; i <= n; ++i) {
            fa[i] = i, fa[i + n] = i + n;
            sz1[i] = 1, sz2[i + n] = 1;
        }
        return ;
    }
    int getroot(int x) {
        if(fa[x] == x) return fa[x];
        return getroot(fa[x]);
    }
    void merge(int x, int y) {
        x = getroot(x), y = getroot(y);
        if(x == y) return ;
        if(sz1[x] + sz2[x] > sz1[y] + sz2[y]) swap(x, y);
        ans -= 1ll * sz1[x] * sz2[x] + 1ll * sz1[y] * sz2[y];
        sz1[y] += sz1[x], sz2[y] += sz2[x];
        ans += 1ll * sz1[y] * sz2[y];
        fa[x] = y;
        opt.push(x); return ;
    }
    void undo() {
        if(opt.empty()) return ;
        int u = opt.top(); opt.pop();
        int v = fa[u];
        ans -= 1ll * sz1[v] * sz2[v];
        sz1[v] -= sz1[u], sz2[v] -= sz2[u];
        ans += 1ll * sz1[u] * sz2[u] + 1ll * sz1[v] * sz2[v];
        fa[u] = u; return ;
    }
    void del(int cnt) {
        while(opt.size() > cnt) undo();
        return ;
    }
}D;

vector <pii> tr[N << 2];

void modify(int cur, int l, int r, int x, int y, pii e) {
    if(x <= l && r <= y) {
        tr[cur].push_back(e); return ;
    }
    int mid = (l + r) >> 1;
    if(x <= mid) modify(cur << 1, l, mid, x, y, e);
    if(y > mid) modify(cur << 1 | 1, mid + 1, r, x, y, e);
    return ;
}

void query(int cur, int l, int r) {
    int cnt = D.opt.size();
    for (int i = 0; i < tr[cur].size(); ++i) {
        int u = tr[cur][i].fi, v = tr[cur][i].se;
        D.merge(u, v);
    }
    if(l == r) {
        num[l] = D.ans, D.del(cnt);
        return ;
    }
    int mid = (l + r) >> 1;
    query(cur << 1, l, mid);
    query(cur << 1 | 1, mid + 1, r);
    D.del(cnt); return ;
}

int main() {
    scanf("%d", &q);
    D.init();
    for (int i = 1; i <= q; ++i) {
        int u, v; scanf("%d %d", &u, &v);
        v += n;
        pii e = mr(u, v);
        if(mp[e]) {
            modify(1, 1, q, mp[e], i - 1, e);
            mp.erase(e);
        }
        else mp[e] = i;
    }
    for (map <pii, int> :: iterator it = mp.begin(); it != mp.end(); ++it) {
        modify(1, 1, q, (*it).se, q, (*it).fi);
    }
    query(1, 1, q);
    for (int i = 1; i <= q; ++i) {
        printf("%lld ", num[i]);
    }
    return 0;
}
```

### P5227 连通图

板板板，但是调了很久。跟前两题套路一致，很简单，对于每个集合，我们把它拆分为在时刻 $2i - 1$ 删去一些边，时刻 $2i$ 加入一些边，然后稍微 map 处理一下就可以变成每条边有一些出现的时间区间，线段树分治即可。怎么判断连通性？随便找一个根节点 $i$，如果 $i$ 所在连通块大小为 $n$，那么就是连通图。(我把 ```cur << 1 | 1``` 写成了 ```cur >> 1 | 1```，调了 $40$ min，是不是很厉害？）

```cpp
#include <iostream>
#include <cstdio>
#include <algorithm>
#include <cstring>
#include <cmath>
#include <vector>
#include <stack>
#include <map>
#define ll long long
#define pii pair<int, int>
#define mr make_pair
#define fi first
#define se second
using namespace std;
const int N = 1e5 + 5, M = 2e5 + 5;
int n, m, k, c[N], a[5], qu[N];
bool ans[N << 1];
pii e[M];
map <int, int> mp;

struct DSU{
    int fa[N], siz[N];
    stack <int> opt;
    void init() {
        for (int i = 1; i <= n; ++i) {
            fa[i] = i, siz[i] = 1;
        }
        return ;
    }
    int getroot(int x) {
        if(fa[x] == x) return x;
        return getroot(fa[x]);
    }
    void merge(int x, int y) {
        x = getroot(x), y = getroot(y);
        if(x == y) return ;
        if(siz[x] > siz[y]) swap(x, y);
        siz[y] += siz[x], fa[x] = y;
        opt.push(x); return ;
    }
    void undo() {
        if(opt.empty()) return ;
        int u = opt.top(); opt.pop();
        siz[fa[u]] -= siz[u], fa[u] = u;
        return ;
    }
    void del(int cnt) {
        while(opt.size() > cnt) undo();
        return ;
    }
}D;

vector <int> tr[N << 3];

void modify(int cur, int l, int r, int x, int y, int e) {
    if(x <= l && r <= y) {
        tr[cur].push_back(e); return ;
    }
    int mid = (l + r) >> 1;
    if(x <= mid) modify(cur << 1, l, mid, x, y, e);
    if(y > mid) modify(cur << 1 | 1, mid + 1, r, x, y, e);
    return ;
}

void query(int cur, int l, int r) {
    int cnt = D.opt.size();
    for (int i = 0; i < tr[cur].size(); ++i) {
        int u = e[tr[cur][i]].fi, v = e[tr[cur][i]].se;
        D.merge(u, v);
    }
    if(l == r) {
        int f = D.getroot(1);
        if(D.siz[f] == n) ans[l] = 1;
        D.del(cnt); return ;
    }
    int mid = (l + r) >> 1;
    query(cur << 1, l, mid);
    query(cur << 1 | 1, mid + 1, r);
    D.del(cnt); return ;
}

int main() {
    scanf("%d %d", &n, &m);
    for (int i = 1; i <= m; ++i) {
        scanf("%d %d", &e[i].fi, &e[i].se);
        mp[i] = 1;
    }
    D.init();
    scanf("%d", &k);
    for (int i = 1; i <= k; ++i) {
        scanf("%d", &c[i]);
        qu[i] = i * 2 - 1;
        for (int j = 1; j <= c[i]; ++j) {
            scanf("%d", &a[j]);
            int l = mp[a[j]], r = i * 2 - 2;
            if(l <= r) modify(1, 1, k * 2, l, r, a[j]);
            mp.erase(a[j]);
        }
        for (int j = 1; j <= c[i]; ++j) {
            mp[a[j]] = i * 2;
        }
    }
    for (map <int, int> :: iterator it = mp.begin(); it != mp.end(); it++) {
        int l = (*it).se, r = 2 * k;
        if(l <= r) modify(1, 1, k * 2, l, r, (*it).fi);
    }
    query(1, 1, k * 2);
    for (int i = 1; i <= k; ++i) {
        if(ans[qu[i]]) puts("Connected");
        else puts("Disconnected");
    }
    return 0;
}
```
