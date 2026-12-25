~~第一篇紫题题解。~~

一句话题意：要求出树上根节点到某一结点路径上点权的逆序对数量，并支持在路径上进行点权的覆盖。

本题个人感觉思维难度其实不大，就是树剖、珂朵莉树和树状数组求逆序对模板的大杂烩，只要都掌握得好并且代码功底扎实其实就能切掉~

思路非常简单：

1. 看到要对 $1$ 到 $A_j$ 的路径上的节点进行操作，就想到树链剖分。
2. 看到区间覆盖就想到珂朵莉树。
3. 看到逆序对就想到树状数组。

然后就出来了，先树剖，再用珂朵莉树维护推平。

求逆序对时，先把从当前节点到根节点每次的 `id[top[x]]` 与 `id[x]` 都先存下来，再倒序处理（因为题目要求的是从根节点出发）

``` cpp
vector<pair<int,int> > v;
while (x) {
    v.push_back(make_pair(id[top[x]], id[x]));
    x = fa[top[x]];
}
reverse(v.begin(), v.end());
```
后面处理逆序对时从 `v` 中取出左右端点，再在珂朵莉树中取出每个相同颜色的段，用树状数组求逆序对。

与板子相比只需要把每次的贡献乘上 $len$ （段内元素个数），加的时候改为加 $len$ 即可。

``` cpp
int len = it->r - it->l + 1;
sum += (bit.sum(cur) - bit.sum(it->v)) * len;
bit.add(it->v, len);
```

由于本题的推平保证了是从根节点到某个结点的，所以路径之间只有包含关系或前缀关系不会出现随机的区间交叉，根据树链剖分的性质，珂朵莉树再本题中不会退化。

所以时间复杂度为 $O(Nlog^2(N))$，第一个 $log$ 是树剖的，第二个是珂朵莉树中 `set` 的。

---

代码（码风应该比较清奇吧）：
``` cpp
#include <bits/stdc++.h>
#define N 100010
#define ll long long
using namespace std;

int n, a[N], b[N], c[N], lsh[N], cur;
vector<int> v[N];
int fa[N], son[N], dep[N], sz[N], top[N], id[N], dfn;

//珂朵莉树
struct Chtholly {
    struct Node {
        int l, r;
        mutable ll v;
        bool operator < (const Node& o) const { return l < o.l; }
    };
    set<Node> s;
    auto split(int p) {
        auto it = s.lower_bound({p, 0, 0});
        if (it != s.end() && it->l == p) return it;
        it--;
        int l = it->l, r = it->r; ll v = it->v;
        s.erase(it);
        s.insert({l, p-1, v});
        return s.insert({p, r, v}).first;
    }
    void assign(int l, int r, ll v) {
        auto pr = split(r+1), pl = split(l);
        s.erase(pl, pr);
        s.insert({l, r, v});
    }
} odt;

//树状数组
struct BIT {
    ll t[N];
    void add(int x, int y) { for (; x <= cur; x += x&-x) t[x] += y; }
    ll sum(int x) { ll r = 0; for(; x; x -= x&-x) r += t[x]; return r; }
}bit;

//树剖板子
void dfs1(int x, int ff) {
    dep[x] = dep[ff]+1, fa[x] = ff, sz[x] = 1;
    for (int y : v[x]) {
        if (y == ff) {
            continue;
        }
        dfs1(y, x);
        sz[x] += sz[y];
        if (!son[x] || sz[son[x]] < sz[y]) {
            son[x] = y;
        }
    }
}
void dfs2(int x, int tp) {
    top[x] = tp, id[x] = ++dfn;
    if (son[x]) dfs2(son[x], tp);
    for (int y : v[x]) if (y != fa[x] && y != son[x]) dfs2(y, y);
}

//读入与离散化活力值，进行两次dfs初始化
void init() {
    ios::sync_with_stdio(0), cin.tie(0);
    cin >> n;
    for (int i = 1; i <= n; i++) {
        cin >> c[i];
        lsh[i] = c[i];
    }
    sort(lsh+1, lsh+1+n);
    cur = unique(lsh+1, lsh+1+n) - lsh - 1;
    for (int i = 1; i <= n; i++) {
        c[i] = lower_bound(lsh+1, lsh+1+cur, c[i]) - lsh;
    }
    for (int i = 1; i < n; i++) {
        cin >> a[i] >> b[i];
        v[a[i]].push_back(b[i]), v[b[i]].push_back(a[i]);
    }
    dfs1(1, 0), dfs2(1, 1);
    for (int i = 1; i <= n; i++) {
        odt.s.insert({id[i], id[i], c[i]});
    }
}

//处理询问
void sol(int a, int b) {
    //计算成本（逆序对）
    ll sum = 0;
    int x = a;
    vector<pair<int,int> > v, clr;
    while (x) {
        v.push_back(make_pair(id[top[x]], id[x]));
        x = fa[top[x]];
    }
    reverse(v.begin(), v.end());
    for (auto i : v) {
        auto pr = odt.split(i.second+1), pl = odt.split(i.first);
        for (auto it = pl; it != pr; it++) {
            int len = it->r - it->l + 1;
            sum += (bit.sum(cur) - bit.sum(it->v)) * len;
            bit.add(it->v, len);
            clr.push_back(make_pair(it->v, len));
        }
    }
    //注意只能像这样清空，不然会TLE
    //并且注意不要先推平再清空
    for (auto i : clr) {
        bit.add(i.first, -i.second);
    }
    cout << sum << '\n';
    //修改活力值
    int col = odt.split(id[b])->v;
    for (auto i : v) {
        odt.assign(i.first, i.second, col);
    }
}

int main() {
    init();
    for (int i = 1; i < n; i++) sol(a[i], b[i]);
    return 0;
}
```
