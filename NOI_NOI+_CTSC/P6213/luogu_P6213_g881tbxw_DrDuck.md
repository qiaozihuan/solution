~~第一次切 dp 紫题，写篇题解庆祝一下。~~

换根 dp。

首先我们有到达任意一个点 $i$ 后，它能遍历的儿子数量一定为 $k_i - 1$。

先考虑小 A 从哪些点出发一定不能到达 $d$。我们以 $d$ 为树根往下遍历，如果遇到一个点 $i$，它满足 $k_i - 1 = 0$，则以点 $i$ 为根的整个子树都一定不能到达 $d$。

首先是第一次 DFS，也就是以 $d$ 为根（这样可以简化我们的问题），用儿子去更新父亲。设 $f_i$ 为遍历以 $i$ 为根的子树并回到 $i$ 所能得到的最大金币数，点 $i$ 与点 $j$ 之间的边上的金币数为 $w_{i,j}$。考虑枚举它的儿子 $j$，贪心取 $f_j + w_{i,j}$ 前 $k_i - 1$ 大的即可。我们可以对每一个结点 $i$ 开一个 vector 记作 $b_i$，每次枚举 $j$ 就把 $f_j + w_{i,j}$ 扔进 $b_i$ 里然后升序排序即可。

然后是第二次 DFS，也就是用父亲去更新儿子。我们从仍然从 $d$ 开始往下更新。在用父亲 $i$ 去更新儿子 $j$ 的时候，相当于先把 $j$ 对 $i$ 的贡献给屏蔽掉，然后再把 $i$ 当一棵 $j$ 的子树，按第一次 DFS 中的方式更新。具体的，我们可以记录一下以 $i$ 为根（也就是小 A 的出发点）每个儿子的 $f_j + w_{i,j}$ 大小的排名，然后对每一个结点都开一棵树状数组记录第 $k$ 名对应儿子 $s$ 对 $i$ 的贡献 $f_s + w_{i,s}$，更新 $j$ 的时候先找到 $j$ 的排名记为 $rk$，然后有：

- 如果 $k_i - 1 < rk + 1$，那么把 $j$ 屏蔽掉之后相当于查询排名在 $[1,k_i-1]$ 之间的儿子的贡献和。
- 如果 $k_i - 1 \ge rk + 1$，那么把 $j$ 屏蔽掉之后相当于查询排名在 $[1,rk - 1]$ 或者 $[rk + 1, k_i - 1]$ 之间的儿子的贡献和。

设查询的结果为 $g_i$，把 $g_i + w_{i,j}$ 扔进 $b_j$ 里，然后递归 $j$，重新对 $b_j$ 排序并排名，取前 $k_j - 1$ 个计算贡献，此时的贡献就是以 $j$ 位出发点的答案，一直递归下去，就能求出以任意点为出发点的答案了。要注意 $g_i$ 必须位于 $b_j$ 的第一位，因为必须要到达 $d$。排序的时候判一下就可以了。

时间复杂度 $O(n \log n)$。
:::success[CODE]
为了写代码方便，我代码中排名从 $0$ 开始计数。
```cpp
#include<bits/stdc++.h>
#define int long long
#define void inline void
using namespace std;
const int maxn = 1e+5 + 5;
int n, d, ans;
bool flag = 0;
int a[maxn], f[maxn];
bool czs[maxn];
struct E {
    int to, w;
};
vector<E> v[maxn];
struct V {
    int w, id;
    bool ioi;
    friend bool operator < (const V &x, const V &y) {
        if (x.ioi ^ y.ioi) return x.ioi > y.ioi;
        return x.w > y.w;
    }
};
vector<V> b[maxn];
map<int, int> rk[maxn];
struct BIT {
    vector<int> a;
    int N;
    void add(int x, int y) {
        for (int i = x; i <= N; i += lowbit(i)) a[i] += y;
    }
    void init(int p, int x) {
        N = x;
        a.resize(x + 1);
        for (int i = 1; i <= x; i++) add(i, b[p][i - 1].w);
    }
    inline int lowbit(int x) {
        return x & -x;
    }
    inline int sum(int x) {
        int res = 0;
        for (int i = x; i; i -= lowbit(i)) res += a[i];
        return res;
    }
    inline int query(int l, int r) {
        l++, r++;
        if (l > r) return 0;
        return sum(r) - sum(l - 1);
    }
}t[maxn];
void dfs1(int p, int fa) {
    f[p] = 0;
    b[p].clear();
    if (!a[p] && p != d) czs[p] = 1;
    for (E i : v[p]) {
        if (i.to == fa) continue;
        czs[i.to] |= czs[p];
        dfs1(i.to, p);
        b[p].push_back({f[i.to] + i.w, i.to, 0});
    }
    sort(b[p].begin(), b[p].end());
    for (int i = 0; i < min(a[p], (int)b[p].size()); i++) f[p] += b[p][i].w;
}
void dfs2(int p, int fa) {
    sort(b[p].begin(), b[p].end());
    int res = 0;
    for (int i = 0; i < min(a[p], (int)b[p].size()); i++) res += b[p][i].w;
    for (int i = 0; i < b[p].size(); i++) rk[p][b[p][i].id] = i; 
    t[p].init(p, b[p].size());
    ans = max(ans, res);
    for (E i : v[p]) {
        if (i.to == fa || czs[i.to]) continue;
        int rks = rk[p][i.to], WOW = t[p].query(0, min(rks - 1, a[p] - 1)) + t[p].query(rks + 1, min((int)b[p].size() - 1, a[p])) + i.w;
        b[i.to].push_back({WOW, p, 1});
        dfs2(i.to, p);
    }
}
signed main() {
    ios::sync_with_stdio(0);
    cin.tie(0);
    cout.tie(0);
    cin >> n >> d;
    for (int i = 1; i < n; i++) {
        int x, y, z;
        cin >> x >> y >> z;
        v[x].push_back({y, z}), v[y].push_back({x, z});
    }
    for (int i = 1; i <= n; i++) {
        cin >> a[i];
        a[i] = a[i] - 1;
    }
    dfs1(d, 0);
    dfs2(d, 0);
    cout << ans;
    return 0;
}
/*
There is no end though there is a start in space. ---Infinity.
It has own power, it ruins, and it goes though there is a start also in the star. ---Finite.
Only the person who was wisdom can read the most foolish one from the history.
The fish that lives in the sea doesn't know the world in the land.
It also ruins and goes if they have wisdom.
It is funnier that man exceeds the speed of light than fish start living in the land.
It can be said that this is an final ultimatum from the god to the people who can fight.
*/
```

:::
