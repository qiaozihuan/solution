我们发现每个区间的贡献都只和在选它之前选的区间的集合有关，和选择这些区间的顺序无关。

尝试倒着考虑，每次确定最后一个区间放什么，然后接着处理前面。

假设当前倒着考虑到了从前往后第 $k$ 个区间。那么我们已经知道了 $p_{k+1}, \dots, p_m$ 选的是什么。

考虑最后两个区间 $p_k, p_{k-1}$ 怎么选。假设已经知道这两个区间是 $x, y$，但不知道哪个是 $p_k$，哪个是 $p_{k-1}$。考虑放的最后一个区间 $p_k$ 产生的贡献（注意，只考虑这一位），如果 $p_k = x$ 的贡献不小于 $p_k = y$ 的贡献，那么 $p_k = x, p_{k-1} = y$ 一定不劣（因为 $y$ 往前提了一位之后贡献一定不会变小），反之同理。

这说明倒着考虑时，每次选的 $p_k$ 必须是当前所有还没选的区间中放在第 $k$ 位贡献最大的。若有多个贡献相同的区间之间就可以任选。

现在需要用数据结构维护最后一步选每个区间的贡献。记每个位置被覆盖的次数是 $c_1, \dots, c_n$。这个贡献其实就是区间中 $c_i = 1$ 的位置数量。

由于每个位置至多会变为 $c_i = 1$ 一次，用线段树一类的东西随便维护就可以找到一个区间中所有的 $c_i = 1$ 的位置，以及删掉这个区间后，所有 $c_i$ 会变成 $1$ 的位置。

还需要维护还没放的区间中哪个里面 $c_i = 1$ 的数量最多。

每次 $c_i$ 变成 $1$ 的时候，包含 $i$ 的区间只会剩下一个，因此只会对一个区间的答案产生影响。只需要找到左端点 $\le i$ 的区间里右端点最大的那个就可以了。这个也可以用数据结构随便维护。

时间复杂度 $O(T(n+q) \log n)$。

```cpp
#include <bits/stdc++.h>
using namespace std;

const int N = 2e6 + 5;

int n, m, l[N], r[N], diff[N], bit[N], ans, vr[N], sc[N], bk[N], b[N], lt[N];
set<pair<int, int> > st[N], sp;
set<int> s_c1;

namespace SEGT2
{
    struct node
    {
        int l, r;
        pair<int, int> maxi;
    } tree[N << 2];

    void pushup(int x)
    {
        tree[x].maxi = max(tree[x << 1].maxi, tree[x << 1 | 1].maxi);
    }

    void build(int l, int r, int x)
    {
        tree[x] = {l, r, {0, 0}};
        if(l == r)
        {
            tree[x].maxi = st[b[l]].empty() ? (pair<int, int>) {-1, -1} : *st[b[l]].rbegin();
            return;
        }
        int mid = (l + r) >> 1;
        build(l, mid, x << 1);
        build(mid + 1, r, x << 1 | 1);
        pushup(x);
        return;
    }

    void update(int p, pair<int, int> k, int x)
    {
        if(tree[x].l == tree[x].r) return (void) (tree[x].maxi = k);
        int mid = (tree[x].l + tree[x].r) >> 1;
        if(p <= mid) update(p, k, x << 1);
        if(mid < p) update(p, k, x << 1 | 1);
        pushup(x);
        return;
    }

    pair<int, int> query(int l, int r, int x)
    {
        if(l <= tree[x].l && tree[x].r <= r) return tree[x].maxi;
        int mid = (tree[x].l + tree[x].r) >> 1; pair<int, int> pr = {0, 0};
        if(l <= mid) pr = max(pr, query(l, r, x << 1));
        if(mid < r) pr = max(pr, query(l, r, x << 1 | 1));
        return pr;
    }
}

struct node
{
    int l, r, mini, tag;
} tree[N << 2];

void pushup(int x)
{
    tree[x].mini = min(tree[x << 1].mini, tree[x << 1 | 1].mini);
}

void build(int l, int r, int x)
{
    tree[x] = {l, r, (int) 1e9, 0};
    if(l == r)
    {
        if(diff[l] > 1) tree[x].mini = diff[l];
        else tree[x].mini = 1e9;
        return;
    }
    int mid = (l + r) >> 1;
    build(l, mid, x << 1);
    build(mid + 1, r, x << 1 | 1);
    pushup(x);
    return;
}

void maketag(int x, int k)
{
    tree[x].mini += k, tree[x].tag += k;
}

void pushdown(int x)
{
    if(!tree[x].tag) return;
    maketag(x << 1, tree[x].tag);
    maketag(x << 1 | 1, tree[x].tag);
    tree[x].tag = 0;
    return;
}

void update(int l, int r, int k, int x)
{
    if(l <= tree[x].l && tree[x].r <= r)
        return (void) (maketag(x, k));
    int mid = (tree[x].l + tree[x].r) >> 1;
    pushdown(x);
    if(l <= mid) update(l, r, k, x << 1);
    if(mid < r) update(l, r, k, x << 1 | 1);
    pushup(x);
    return;
}

void setval(int p, int k, int x)
{
    if(tree[x].l == tree[x].r)
        return (void) (tree[x].mini = k, tree[x].tag = 0);
    int mid = (tree[x].l + tree[x].r) >> 1;
    pushdown(x);
    if(p <= mid) setval(p, k, x << 1);
    else setval(p, k, x << 1 | 1);
    pushup(x);
    return;
}

vector<int> vec;

void get_c1_inseq(int x)
{
    if(tree[x].l == tree[x].r)
        return (void) (vec.push_back(tree[x].l));
    pushdown(x);
    if(tree[x << 1].mini == 1) get_c1_inseq(x << 1);
    if(tree[x << 1 | 1].mini == 1) get_c1_inseq(x << 1 | 1);
    pushup(x);
    return;
}

void get_c1(int l, int r, int x)
{
    if(tree[x].mini > 1) return;
    if(l <= tree[x].l && tree[x].r <= r)
    {
        if(tree[x].mini == 1) get_c1_inseq(x);
        return;
    }
    int mid = (tree[x].l + tree[x].r) >> 1;
    pushdown(x);
    if(l <= mid) get_c1(l, r, x << 1);
    if(mid < r) get_c1(l, r, x << 1 | 1);
    pushup(x);
    return;
}

int cs;

void solve()
{
    cs++;
    cout << "Case #" << cs << ": ";
    ans = 2e9;
    cin >> n >> m;
    for(int i = 1; i <= m; i++)
        cin >> l[i] >> r[i], st[l[i]].insert({r[i], i}), diff[l[i]]++, diff[r[i] + 1]--;
    for(int i = 1; i <= n; i++)
        diff[i] = diff[i - 1] + diff[i], bk[i] = 1e9;
    for(int i = 1; i <= n; i++)
        sc[i] = sc[i - 1] + (diff[i] == 1);
    int tot = 0;
    for(int i = 1; i <= m; i++)
    {
        b[++tot] = l[i];
        vr[i] = sc[r[i]] - sc[l[i] - 1], sp.insert({vr[i], i});
    }
    sort(b + 1, b + tot + 1);
    tot = unique(b + 1, b + tot + 1) - b - 1;
    for(int i = 1; i <= m; i++)
    {
        lt[i] = lower_bound(b + 1, b + tot + 1, l[i]) - b;
    }
    SEGT2 :: build(1, tot, 1);
    build(1, n, 1);
    for(int i = m; i >= 1; i--)
    {
        auto pt = *sp.rbegin();
        int val = pt.first, id = pt.second;
        ans = min(ans, val);
        if(i == 1) break;

        update(l[id], r[id], -1, 1);
        sp.erase(pt);
        st[l[id]].erase({r[id], id});
        pair<int, int> vp = st[l[id]].empty() ? (pair<int, int>) {-1, -1} : *st[l[id]].rbegin();
        SEGT2 :: update(lt[id], vp, 1);

        vec.clear();
        get_c1(l[id], r[id], 1);
        vector<int> vcg;
        for(auto p : vec)
        {
            int rk = lower_bound(b + 1, b + tot + 1, p + 1) - b - 1;
            int ln = SEGT2 :: query(1, rk, 1).second; // 左端点在 [1, p] 的点中右端点最大的那个区间的编号
            if(bk[ln] == 1e9) vcg.push_back(ln);
            bk[ln] = min(bk[ln], vr[ln]);
            vr[ln]++;
            setval(p, 1e9, 1);
        }
        for(auto p : vcg)
        {
            sp.erase({bk[p], p});
            sp.insert({vr[p], p});
            bk[p] = 1e9;
        }
    }
    cout << ans << '\n';
    for(int i = 0; i <= m; i++) st[l[i]].clear(), vr[i] = 0;
    for(int i = 1; i <= n + 1; i++) diff[i] = sc[i] = 0, bk[i] = 1e9;
    sp.clear();
    return;
}

int main()
{
    ios :: sync_with_stdio(false);
    cin.tie(0), cout.tie(0);
    int t; cin >> t;
    while(t--) solve();
    return 0;
}
```
