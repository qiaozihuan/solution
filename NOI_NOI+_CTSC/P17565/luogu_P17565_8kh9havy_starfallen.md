注意：这是一篇根号分治题解，代码有一半是 WorldMachine 写的，一半是我写的，所以码风可能会有些奇怪，思路也有一半是 WorldMachine 想的，一半是我想的，所以有错误请指出。

这篇文章在二进制警报器外面套了一层根号分治，所以不是那么好看，追求简洁可以看官方题解。

## 题目分析

题意简述：给定一张动态无向简单图，每个点初始权值为 $a_u$。操作 1 加入一条无向边；操作 2 把点 $x$ 以及与 $x$ 相邻的所有点的权值都减去 $v$。每次操作 2 之后，求所有满足 $a_u\le 0$ 的点在导出子图中的最大连通块大小。强制在线。

因为权值只会减少，所以一个点一旦满足 $a_u\le 0$，它就永远“死亡”，不会再变回活点。也就是说，死亡点只会增加，不会减少。于是可以用并查集维护所有死亡点：某个点第一次死亡时，把它加入并查集，再枚举它的邻居，如果邻居也已经死亡，就合并。同时维护当前死亡点导出子图的最大连通块大小 $ms$。每次询问输出 $ms$。这样问题就变成了：如何快速判断一个点什么时候死亡。

::::info[PS]

wm 可爱捏，ms 也可爱捏。

::::

## 算法设计

操作 2 会影响 $x$ 自己和它的所有邻居。直接枚举邻居可能很慢，所以用根号分治。设阈值为 $B$，度数小于 $B$ 的点叫轻点，度数至少为 $B$ 的点叫重点。设总边数上界为 $E=m+q$，那么重点数量是 $O(\frac E B)$。

如果操作中心 $x$ 是轻点，就直接枚举 $x$ 和它的所有邻居并更新，单次代价 $O(B)$。

如果操作中心 $x$ 是重点，就不能枚举邻居。对每个重点 $x$ 维护一个累积量 $tg_x$。执行操作时令 $tg_x \leftarrow tg_x+v$，用 $tg_x$ 统一表示重点 $x$ 对自身和邻居造成的贡献。

对于任意活点 $u$，把它受到的总贡献分成两部分：来自轻点的 $sm_u$，以及来自重点的贡献。每条重点贡献有一个编号 $id$。记录 $seen_{id}$ 表示上一次把来源重点的贡献同步到目标点时 $tg$ 的值，再记录 $low_u$ 表示已经同步到 $u$ 的所有重点贡献总和。于是 $u$ 的真实权值可以看成 $a_u-sm_u-low_u$ 再减去所有未同步的重点贡献 $tg_{h(id)}-seen_{id}$。

动态加边时，如果重点 $h$ 与 $u$ 新建了贡献关系，就令 $seen_{id}=tg_h$，这样 $tg_h-seen_{id}=0$，历史操作不会影响新邻居。

为了避免每次扫描所有重点贡献，考虑什么样的点不用处理：如果每条未同步的重点贡献都满足 $0\le tg_h-seen_{id}<step$，那么 $k$ 条未同步贡献的总和至多 $k(step-1)$。令 $R=a_u-sm_u-low_u$，只要 $R>k(step-1)$，就可以断定 $u$ 一定还活着，就不用管它。

选择 $step$ 时，在一次完整同步后，如果点 $u$ 的真实剩余量 $R>0$，就取不超过 $R$ 的最大的二的次幂 $D=2^{\lfloor\log_2 R\rfloor}$。再取当前容量 $K$，它是二的次幂，并且不小于当前重点贡献记录条数 $k$。令 $step=\lceil \frac D K\rceil$。这样有 $K(step-1)<D$。所以以后如果点 $u$ 真的需要再做一次完整同步，新的真实剩余量 $R'$ 会小于 $D$，而 $R'$ 对应的二的次幂指数至少比原来少 $1$，也就是 $D$ 至少减半。因为初始权值 $a_u\le 10^6$，所以一个点因为快接近权值小于等于 $0$ 而做完整同步的次数是 $O(\log a_u)$，实际大约最多二十次。当前重点贡献记录条数 $k$ 超过容量 $K$ 时，就把容量乘 $2$，并做一次完整同步。容量从 $1$ 开始不断乘 $2$，所以这种次数是 $O(\log n)$。

对每一条重点贡献记录 $id$，设置一个临界值 $cur_{id}=tg_h+step$，超过了就必须处理这条记录，其中 $h$ 是产生这条记录的重点，$step$ 是目标点的 $step$。每个重点 $h$ 维护一个优先队列，队列里放 $(cur_{id}, id)$，每次能取出临界值最小的记录。等 $tg_h$ 更新后，不断取出优先队列里临界值最小的记录；如果它的临界值 $cur_{id}\le tg_h$，就处理这条记录。处理时先令 $low_u\leftarrow low_u+tg_h-seen_{id}$，再令 $seen_{id}=tg_h$，然后检查点 $u$。如果剩余量 $a_u-sm_u-low_u\le 0$，则点 $u$ 变成权值小于等于 $0$ 的点；如果 $a_u-sm_u-low_u\le k(step-1)$，就 pushdown 一下。

重点自己也要作为一条特殊的重点贡献记录，也就是从 $u$ 指向 $u$。当一个点从轻点变成重点时，为它自己以及它当前所有邻居建立重点贡献记录，并令 $seen_{id}=tg_u$。这样以前 $tg_u$ 已经累积的值不会算到这些新记录上。

用 $fl_u$ 标记点 $u$ 是否已经权值小于等于 $0$。第一次变成权值小于等于 $0$ 时，把它加入并查集，并和已经权值小于等于 $0$ 的邻居合并，同时把目标点是 $u$ 的那些重点贡献记录的临界值设为无效值。但点 $u$ 仍然可以作为操作中心继续增加 $tg$，并影响其他还没权值小于等于 $0$ 的点。

pushdown 时，把点 $u$ 的所有重点贡献记录中的 $tg_h-seen_{id}$ 加到 $low_u$，并更新 $seen_{id}=tg_h$，得到点 $u$ 的真实值。如果点 $u$ 还没权值小于等于 $0$，就重新计算 $D$、$K$、$step$，并为它所有重点贡献记录重新更新 $cur_{id}$。

## 复杂度

设总边数上界为 $E=m+q$。轻点操作总代价是 $O(qB)$。重点数量是 $O(\frac E B)$，重点自身贡献也是 $O(\frac E B)$，而重点与邻居之间的贡献总数是 $O(E)$。因此总贡献数为 $O(E+\frac E B)$。

pushdown 的总代价是 $O((E+\frac E B)(\log a+\log n))$，堆部分的总代价是 $O((E+\frac E B)(\log a+\log n)\log E)$。再算上并查集等维护，总时间复杂度为 $O(qB+(n+E+\frac E B)(\log a+\log n)\log E)$，根号平衡一下，时间复杂度为 $O(\sqrt{qE(\log a+\log E)\log E}+(n+E)(\log a+\log E)\log E)$ 相当于 $O(n\log^2n)$，空间复杂度为 $O(n+E)$。

## 代码

```cpp
#include <bits/stdc++.h>
using namespace std;
#define il inline
typedef long long ll;
typedef unsigned long long ull;
const int N = 200005, B = 1000, IB = 22, S = 1 << 20;
const int MAXE = 2000005;
const ull IDMSK = (1ULL << IB) - 1, INF = (1ULL << 62);
char buf[S], *p1, *p2;
#define gc (p1 == p2 && (p2 = (p1 = buf) + fread(buf, 1, S, stdin), p1 == p2) ? EOF : *p1++)
template <typename T> void rd(T &x) { x = 0; char c = 0; while (c < '0' || c > '9') c = gc; while (c >= '0' && c <= '9') x = x * 10 - '0' + c, c = gc; }
int n, m, q, fa[N], sz[N], ms;
ll a[N], sm[N], tg[N], low[N];
bool fl[N], h[N];
int cap[N], step[N], ac[N];
vector<int> G[N], hp[N], mem[N];
priority_queue<ull, vector<ull>, greater<ull>> pq[N];
int ih[MAXE], iv[MAXE], cnt;
ll seen[MAXE], cur[MAXE];
il int find(int x) { while (x ^ fa[x]) x = fa[x] = fa[fa[x]]; return x; }
il void merge(int x, int y) { if ((x = find(x)) ^ (y = find(y))) { if (sz[x] > sz[y]) swap(x, y); fa[x] = y, sz[y] += sz[x], ms = max(ms, sz[y]); } }
il int pw(ll x) { return 1 << (63 - __builtin_clzll((ull)x)); }
il ull packe(ll x, int id) { return ((ull)x << IB) | (ull)id; }
il ll key(ull x) { return x >> IB; }
il int iid(ull x) { return x & IDMSK; }
void rebuild(int h) {
    if (!ac[h]) { while (!pq[h].empty()) pq[h].pop(); mem[h].clear(); return; }
    if (pq[h].size() <= 4ULL * ac[h] + 64) return;
    priority_queue<ull, vector<ull>, greater<ull>> nq;
    vector<int> nm;
    for (int id : mem[h]) if (cur[id] != INF)
        nq.push(packe(cur[id], id)), nm.push_back(id);
    pq[h].swap(nq); mem[h].swap(nm);
}
il void push_evt(int id) {
    int h = ih[id];
    pq[h].push(packe(cur[id], id));
    rebuild(h);
}
void kill(int u) {
    if (fl[u]) return;
    fl[u] = 1, sz[u] = 1, ms = max(ms, 1);
    for (int v : G[u]) if (fl[v]) merge(u, v);
    for (int id : hp[u]) if (cur[id] != INF)
        cur[id] = INF, --ac[ih[id]], rebuild(ih[id]);
}
void sync(int u) {
    if (fl[u]) return;
    ll hs = low[u];
    for (int id : hp[u])
        hs += tg[ih[id]] - seen[id],
        seen[id] = tg[ih[id]];
    low[u] = hs;
    ll rem = a[u] - sm[u] - hs;
    if (rem <= 0) { kill(u); return; }
    int D = pw(rem);
    int d = (D + cap[u] - 1) / cap[u];
    step[u] = d;
    for (int id : hp[u])
        cur[id] = tg[ih[id]] + d,
        push_evt(id);
}
il void check(int u) {
    if (fl[u]) return;
    ll br = a[u] - sm[u];
    int k = hp[u].size();
    if (!k) {
        if (br <= low[u]) kill(u);
        return;
    }
    if (br <= low[u]) { kill(u); return; }
    if (br <= low[u] + 1LL * k * (step[u] - 1)) sync(u);
}
void add_inc(int u, int h) {
    if (fl[u]) return;
    int id = cnt++;
    ih[id] = h, iv[id] = u;
    seen[id] = tg[h], cur[id] = 0;
    hp[u].push_back(id);
    mem[h].push_back(id);
    ++ac[h];
    int k = hp[u].size();
    if (k == 1) {
        cap[u] = 1;
        ll rem = a[u] - sm[u] - low[u];
        if (rem <= 0) { kill(u); return; }
        step[u] = pw(rem);
    } else if (k > cap[u]) {
        cap[u] <<= 1;
        sync(u);
        return;
    }
    cur[id] = tg[h] + step[u];
    push_evt(id);
}
void process(int h) {
    while (!pq[h].empty()) {
        ull z = pq[h].top();
        ll k = key(z);
        if (k > tg[h]) break;
        pq[h].pop();
        int id = iid(z);
        if (cur[id] != k) continue;
        if (fl[iv[id]]) {
            cur[id] = INF;
            --ac[h]; rebuild(h);
            continue;
        }
        low[iv[id]] += tg[h] - seen[id];
        seen[id] = tg[h];
        ll old = cur[id];
        check(iv[id]);
        if (fl[iv[id]]) continue;
        if (cur[id] == old) {
            cur[id] = tg[h] + step[iv[id]];
            push_evt(id);
        }
    }
}
void shift(int u) {
    h[u] = 1;
    if (!fl[u]) add_inc(u, u);
    for (int v : G[u]) if (!fl[v]) add_inc(v, u);
}
il void link(int u, int v) {
    G[u].push_back(v); G[v].push_back(u);
    if (fl[u] && fl[v]) merge(u, v);
    if (h[u] && !fl[v]) add_inc(v, u);
    else if (!h[u] && (int)G[u].size() == B) shift(u);
    if (h[v] && !fl[u]) add_inc(u, v);
    else if (!h[v] && (int)G[v].size() == B) shift(v);
}
il void modify(int u, ll w) {
    if (!h[u]) {
        if (!fl[u]) sm[u] += w, check(u);
        for (int v : G[u]) if (!fl[v])
            sm[v] += w, check(v);
    } else {
        tg[u] += w;
        process(u);
    }
}
int main() {
    rd(n), rd(m), rd(q);
    for (int i = 1; i <= n; i++) rd(a[i]), fa[i] = i;
	for (int i = 1, u, v; i <= m; i++) rd(u), rd(v), link(u, v);
	int lst = 0; while (q--) {
		int op, x; ll y;
		rd(op), rd(x), rd(y), x ^= lst, y ^= lst;
		if (op == 1) link(x, y);
		else modify(x, y), cout << (lst = ms) << '\n';
	}
    return 0;
}
```

::::info[AI 使用说明]

写作文章时使用了 deepseek 和 GPT 进行了润色（和判断正确性，以防止我随机说话），保证人类贡献严格大于 AI。

::::

![fun fact](https://cdn.luogu.com.cn/upload/image_hosting/2989z4bn.webp)
