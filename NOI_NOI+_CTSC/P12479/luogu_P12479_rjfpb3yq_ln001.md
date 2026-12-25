拜谢 [WhisperingWillow](https://www.bilibili.com/video/BV1Z5411Q7Vr/) 的做法和讲解。
## 题意
对于一颗带点权的有根树，求以每个点 $i$ 为根的**子树中**，所有包含 $i$ 的连通块中最大的平均点权。

---
[此处折叠了一些没必要的内容](https://www.luogu.com.cn/paste/rfjksx5t)

---

## 正解
类比 dijkstra，将连通块分为确定的与不确定的，称最终答案为确定的连通块，而不确定的连通块可能会因不够优秀被舍弃。猜想每次取平均点权最大的不确定连通块，将其转为确定连通块并向上合并更新答案。容易发现是正确的，正确性在最后简单一证。

具体的，初始时将每个点划到独立的连通块中，并扔到优先队列里，优先队列是按照平均点权降序排序的，每次取出一个连通块，若该连通块中深度最小的点（称为连通块的根）已经被更新出确定的连通块，则舍弃当前连通块。否则更新根的状态为具有确定的连通块。然后通过**并查集**找到根的父亲所在连通块的根，并试图合并，若合并更优则将新的连通块放到优先队列中。

代码在[这](https://www.luogu.com.cn/paste/ujfr84on)，hack 在[这](https://www.luogu.com.cn/discuss/1085681)。

hack 的原理比较简单，就是上述做法不能有效处理多个不确定的连通块平均点权一致的情况，具体情况自己去手模 hack 数据吧。解决方法为在连通块向上合并成功之后，应在优先队列中同时舍弃两个旧的连通块。

### Code

```cpp
// Problem: P12479 [集训队互测 2024] 长野原龙势流星群
// Contest: Luogu
// URL: https://www.luogu.com.cn/problem/P12479
// Time Limit: 1000 ms
// Start Time:2025-05-23 08:09:57
// https://www.luogu.com.cn/article/rjfpb3yq
// Powered by CP Editor (https://cpeditor.org)

#include <bits/stdc++.h>
#include <ext/pb_ds/assoc_container.hpp>
#ifndef LOCAL
#define file_name ""
#define csf                                                                               \
    {                                                                                     \
        std::cerr.setstate(std::ios_base::failbit);                                       \
        if (file_name != "")                                                              \
            freopen(file_name ".in", "r", stdin), freopen(file_name ".out", "w", stdout); \
    }
#define db(x)
#else
#define db(x) cerr << __FUNCTION__ << " L" << __LINE__ << " " << #x " = " << (x) << endl
#define csf
#endif
#define ll long long
#define unordered_map __gnu_pbds::gp_hash_table
#define f(x, y, z) for (ll x = (y); x <= (z); x++)
inline ll read();
using namespace std;

const long long INF = 0x3f3f3f3f3f3f3f3f, N = 2e5 + 10;
ll n;
ll fa[N], dep[N];
ll a[N];
struct node
{
    ll a, b = 1;
    ll id, pri;
    bool operator<(const node &c) const
    {
        return a * c.b < c.a * b;
    }
} ans[N];

ll bfa[N];
ll fifa(ll x)
{
    if (bfa[x] == x)
        return x;
    return bfa[x] = fifa(bfa[x]);
}

bool gans[N];
signed main()
{
    csf;
    cin >> n;
    f(i, 2, n) cin >> fa[i];
    f(i, 1, n) cin >> a[i];

    gans[0] = 1; //根不能再向上更新了
    f(i, 1, n) dep[i] = dep[fa[i]] + 1;
    f(i, 1, n) bfa[i] = i;
    f(i, 1, n) ans[i] = {a[i], 1, i, dep[i]};

    priority_queue<node> pq;
    f(i, 1, n) pq.push(ans[i]);
    while (pq.size())
    {
        auto [a, b, x, pri] = pq.top();
        pq.pop();
        if (gans[x] || b != ans[x].b)
            continue;
        gans[x] = 1;

        ll nxt = fifa(fa[x]); //根的父亲的根
        if (!gans[nxt])
        {
            bfa[fifa(x)] = nxt; //合并并查集
            ans[nxt].a += a;
            ans[nxt].b += b;
            pq.push(ans[nxt]);
        }
    }

    f(i, 1, n) printf("%.10lf\n", (double)ans[i].a / ans[i].b);
    return 0;
}
```

### 填坑
上文提到本题解缺了个证明，即证明每次取平均点权最大的不确定连通块是对的，证明向上贪心合并是对的。~~我已经找到了一个绝妙的证明方法，但是这里太窄了，写不下。~~

考虑同时取出优先队列顶部的两个连通块，且两连通块的的根的父亲相同，若最大的那个更新父亲所在连通块后父亲所在连通块平均值超过次大的那个，则更新是正确的，若未超过，则会在下一次循环中被次大的连通块更新，也是正确的。
