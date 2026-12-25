通过了 luogu、qoj、熨斗上的官方数据。

cxy 提出了一个纯 bitset 并且十分好写的时空复杂度 $O(n^2/w)$ 的做法（$n,m,q$ 同阶）。

## Solution

重要观察：
- 询问和可达性有关，即便该题给出的是 DAG，这种问题一般只能 bitset。
- 一个 $10^5\times 10^5$ 的 bitset 正好占了 1+eps GB。

考虑第一步无脑地使用拓扑排序求出可达性。

我们确定接下来问题的入手点：离线，枚举每个点并向查询贡献（基于该想法的暴力也是好写的）。

但暴力是 $O(nq)$ 的，但发现从按 $b$ 大到小枚举点，如果能从**快速动态维护还未被贡献的询问集合，并从其中找到该点可以贡献的询问**，并直接更新答案就好了。

这个操作正好是 bitset 另一巧妙应用。对于这种多个限制的情况，对每个限制**分别**维护集合，并把它们按位与起来得到满足所有限制的集合。

这时候发现还有修改（swap），考虑每次修改都新建两个点，并加上“该点出现时间是 $[lt_i,rt_i]$”的信息就行（相当于增加了时间维），这样最多有 $n+2q$ 个点。

列举单点 $(id_i,a_i,b_i,lt_i,rt_i)$（$id_i$ 表示编号）对询问 $(x_j,l_j,r_j,t_j)$（$t_j$ 表示时间）的限制：
1. $x_j$ 可达 $id_i$。
2. $l_j\le a_i \le r_j$
3. $lt_i \le t_j \le rt_i$
4. 该询问没有被贡献过。

我们将一开始处理出的**点到点**的可达性变成**点到询问点**的可达性，开一个 $n*q$ 的二维 bool 数组 $g$（bitset）。这是 1 限制。

我们再维护一个 $n*q$ 的二维 bool 数组 $f$，$f_{i,j}=[l_j\le i \le r_j]$，只需差分即可处理。这是 2 限制。

第 3 个怎么办呢？~由于 bitset 不能差分，可以考虑 st 表~（时空直接炸了）。我们发现时间一维就是询问的编号，直接按顺序存储，贡献的时候直接使用 bitset 内置的 `_Find_next` 函数可以快速找出某个时刻后第一个询问（注意这个函数找的是严格在该位置后面的第一个 1）（这个函数单次查询最坏复杂度应该是 $O(q/w)$ 的。

第 4 个直接维护一个 bitset，存储所有还未被贡献的询问。

然后就做完了，由于找到一个询问的代价是 $O(q/w)$ 的，总时间复杂度 $O(n^2/w)$。

没讲清楚的参考代码。

### 一些细节

- f 和 g 加起来是 2.33 GB，空间开不下，此时我们将所有点按 $a$ 和 $\frac n2$ 的大小关系分成两部分，当成两组数据处理即可，可以将 $g$ 的空间减少一半（或者其他方法减半空间也行）。
- 多测清空，挨个检查所有全局数组，注意数组的大小（新点数量最大 $3\times 10^5$）。
- 大样例最慢 1.88s，但是熨斗最慢 6.19s（虽然听说 CCF 机子挺快但不排除被卡常的可能）。
- 去掉快读 <150 行（而且我写得很史）。

### 想说的

- 这篇题解试着提供了一种思考路径，不代表作者的思考路径。但我认为可以帮助理解并在以后遇到这种题时进行参考。
- 祝大家省选 RP++。

## Code

（去快读，对拍时可以把 fin/fout 换成 cin/cout）

```cpp
#include <bits/stdc++.h>
using namespace std;
typedef long long ll;
typedef unsigned long long ull;
typedef pair<int, int> pii;
const int N = 100005, mod = 1e9 + 7;
int cnt, h0[N], in[N];
struct edge {
    int v, next;
} e[N << 2];
inline void add(int u, int v) {
    e[++cnt].v = v;
    e[cnt].next = h0[u];
    h0[u] = cnt;
    ++in[v];
}
bitset<N> ok, g[N], s[N >> 1];
int a[N], b[N], ti[N];
int op[N], x[N], y[N], z[N], res[N];
int tot;
struct node {
    int x, a, b;
    int tl, tr;
} uu[N << 2];
inline void upd(int x, int t) {
    uu[ti[x]].tr = t;
    uu[ti[x] = ++tot] = (node){x, a[x], b[x], t, 100001};
}
vector<int> vec[N];
inline bool cmp(const node &x, const node &y) {
    return x.b > y.b;
}
void work() {
    int n, m, q;
    fin >> n >> m >> q;
    cnt = 0;
    memset(h0, 0, sizeof(h0));
    for (int i = 1; i <= m; i++) {
        int u, v;
        fin >> u >> v;
        add(u, v);
    }
    for (int i = 1; i <= n; i++)
        fin >> a[i];
    for (int i = 1; i <= n; i++) {
        fin >> b[i];
        uu[ti[i] = i] = (node){i, a[i], b[i], 0, 100001};
        vec[i].clear();
        g[i].reset();
    }
    tot = n;
    ok.reset();
    int num = 0;
    for (int i = 1; i <= q; i++) {
        fin >> op[i];
        if (op[i] < 3) {
            fin >> x[i] >> y[i];
            if (op[i] == 1)
                swap(a[x[i]], a[y[i]]);
            else
                swap(b[x[i]], b[y[i]]);
            upd(x[i], num);
            upd(y[i], num);
        } else {
            fin >> z[i] >> x[i] >> y[i];
            res[++num] = 0;
            ok.set(num);
            g[z[i]].set(num);
            vec[x[i]].push_back(num);
            if (y[i] <= n)
                vec[y[i] + 1].push_back(-num);
        }
    }
    queue<int> qq;
    for (int i = 1; i <= n; i++)
        if (!in[i])
            qq.push(i);
    while (qq.size()) {
        int u = qq.front();
        qq.pop();
        for (int i = h0[u]; i; i = e[i].next) {
            int v = e[i].v;
            g[v] |= g[u];
            --in[v];
            if (!in[v])
                qq.push(v);
        }
    }
    sort(uu + 1, uu + tot + 1, cmp);
    int lim = n >> 1;
    s[0].reset();
    for (int i = 1; i <= lim; i++) {
        s[i] = s[i - 1];
        for (int x : vec[i])
            if (x > 0)
                s[i].set(x);
            else
                s[i].reset(-x);
    }
    for (int i = 1; i <= tot; i++) {
        if (uu[i].a > lim)
            continue;
        bitset<N> tmp = ok & s[uu[i].a] & g[uu[i].x];
        int now = tmp._Find_next(uu[i].tl);
        while (now <= uu[i].tr) {
            ok.reset(now);
            res[now] = max(res[now], uu[i].b);
            now = tmp._Find_next(now);
        }
    }
    for (int i = 1; i <= num; i++)
        ok.set(i);
    s[0] = s[lim];
    for (int i = 1; i <= n - lim; i++) {
        s[i] = s[i - 1];
        for (int x : vec[i + lim])
            if (x > 0)
                s[i].set(x);
            else
                s[i].reset(-x);
    }
    for (int i = 1; i <= tot; i++) {
        if (uu[i].a <= lim)
            continue;
        bitset<N> tmp = ok & s[uu[i].a - lim] & g[uu[i].x];
        int now = tmp._Find_next(uu[i].tl);
        while (now <= uu[i].tr) {
            ok.reset(now);
            res[now] = max(res[now], uu[i].b);
            now = tmp._Find_next(now);
        }
    }
    for (int i = 1; i <= num; i++)
        fout << res[i] << '\n';
}
int main() {
    int c, T;
    fin >> c >> T;
    while (T--)
        work();
    return 0;
}
```
