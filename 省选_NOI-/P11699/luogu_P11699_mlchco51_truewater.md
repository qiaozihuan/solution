一个非常简单的做法，居然没人写。

考虑维护 d 数组，容易发现一个段内的 d 数组一定是单峰的，合并的过程等价于将峰之间的内容都覆盖成更小的峰。

转化成区间覆盖，暴力 ODT 即可，由于每次枚举段后都会合并，所以摊还下来的总段数是 $O(n)$ 的，可以用树状数组后二分暴力维护每个段对应的连续段，时间复杂度瓶颈就在这里总的就是 $O(n\log n^2)$，可以直接树状数组上二分或者线段树二分就可以降到 $O(n\log n)$。

```cpp
#include <bits/stdc++.h>
using namespace std;
typedef long long ll;
const ll N = 2e5 + 10;
ll n, a[N], mx[N], mxid[N], ans[N];
struct FEN
{
    ll tr[N];
    ll lowbit(ll x)
    {
        return x & -x;
    }
    void add(ll x, ll v)
    {
        for (ll i = x; i <= n; i += lowbit(i))
            tr[i] += v;
    }
    ll query(ll x)
    {
        ll res = 0;
        for (ll i = x; i; i -= lowbit(i))
        {
            res += tr[i];
        }
        return res;
    }
} T;
struct Node
{
    ll l, r;
    mutable ll v;
    bool operator<(const Node &other) const { return l < other.l; }
};
set<Node> odt;
auto split_pos(ll pos)
{
    if (pos <= 0)
        return odt.begin();
    auto it = odt.lower_bound({pos, 0, 0});
    if (it != odt.end() && it->l == pos)
        return it;
    --it;
    if (it->r < pos)
        return next(it);
    ll L = it->l, R = it->r;
    ll V = it->v;
    odt.erase(it), odt.insert({L, pos - 1, V});
    return odt.insert({pos, R, V}).first;
}
ll get_pos(ll idx)
{
    auto it = split_pos(idx);
    return it->v;
}
ll findL(ll L, ll R, ll val)
{
    auto itR = split_pos(R);
    auto itL = split_pos(L - 1);
    for (auto it = itR; it != itL; it = prev(it))
    {
        if (it->v >= val)
            return it->r + 1;
    }
    return L;
}
ll findR(ll L, ll R, ll val)
{
    auto itR = split_pos(R + 1);
    auto itL = split_pos(L);
    for (auto it = itL; it != itR; it = next(it))
    {
        if (it->v >= val)
            return it->l - 1;
    }
    return R;
}
ll assign(ll L, ll R, ll val)
{
    auto itR = split_pos(R + 1);
    auto itL = split_pos(L);
    ll cost = 0;
    for (auto it = itL; it != itR;)
    {
        cost += (it->r - it->l + 1) * llabs(val - it->v);
        it = odt.erase(it);
    }
    odt.insert({L, R, val});
    return cost;
}
ll get_front(ll x)
{
    ll l = 1, r = n;
    while (l < r)
    {
        ll mid = (l + r) >> 1;
        if (T.query(mid) >= x)
            r = mid;
        else
            l = mid + 1;
    }
    return l;
}
ll get_end(ll x)
{
    ll l = 1, r = n;
    while (l < r)
    {
        ll mid = (l + r + 1) >> 1;
        if (T.query(mid) <= x)
            l = mid;
        else
            r = mid - 1;
    }
    return l;
}
int main()
{

    ios::sync_with_stdio(false);
    cin.tie(0), cout.tie(0);
    cin >> n;
    for (ll i = 1; i <= n; i++)
        cin >> a[i], odt.insert({i, i, a[i]}), T.add(i, 1), mx[i] = a[i], mxid[i] = i, ans[i] = 0;
    odt.insert({0, 0, 0}), odt.insert({n + 1, n + 1, 0});
    for (ll i = 1, x; i < n; i++)
    {
        cin >> x;
        ll l1 = get_front(x), r1 = get_end(x), l2 = get_front(x + 1), r2 = get_end(x + 1);
        ans[l1] += ans[l2];
        if (mx[l1] < mx[l2])
        {
            ll t = findR(l2, r2, mx[l1]);
            ans[l1] += assign(mxid[l1], t, mx[l1]);
            mx[l1] = mx[l2], mxid[l1] = mxid[l2];
        }
        else
        {
            ll t = findL(l1, r1, mx[l2]);
            ans[l1] += assign(t, mxid[l2], mx[l2]);
        }
        T.add(l2, -1);
        cout << ans[l1] << "\n";
    }
}

// 每段内答案一定构成单峰函数，合并操作本质二分后区间覆盖，这个东西显然可以使用DS维护吧，最后减去总和就是答案。
// DS恶心人，用树状数组维护每个点的段编号，然后给定段后二分得到这两段在原序列的编号区间[l1,r1][l2,r2]，使用临时数组维护每个段的最大值及其所在位置，在序列上暴力找第一个位置后区间覆盖即可，时间复杂度O(n\log^2 n)
```
