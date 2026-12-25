### Description

给你一个序列 $a$，支持一下两种操作：

- 将区间 $[l,r]$ 中每个数平方后，对一个固定值 $mod$ 取模。
- 查询区间 $[l,r]$ 中所有数之和（不取模）。

其中 $mod\in {233,2332,5,8192,23,45,37,4185,5850,2975,2542,2015,2003,2010,4593,4562,1034,5831,9905,9977}$

**数据范围：**$1\leq n,m\leq 10^5$。

### Solution

首先发现 $mod$  很特殊，我们容易打表发现当模数是这些数时，对一个数进行多次平方的值是有周期的，数据特性，所有数周期的最小公倍数小于等于 60。

具体地说，一个数回先进行若干次平方进入这个周期的环，然后再在环上反复跳跃。那么我们考虑用**线段树**维护。

我们维护下面几个东西：

1. $ok_{id}$：表示线段树维护的这个区间的所有数是否**全部**进入了环。
2. $sum_{id,i}$：表示线段树维护的这个区间的所有数都进入环的情况下，跳 $i$ 步得到的值（即平方 $i$ 次的到的值）。
3. $v_{id}$：表示线段树维护的这个区间的和 是跳几步后的结果。
4. $tag_{id}$：懒惰标记。

特殊的，为了简化代码，当一个节点表示的区间没有全部进入环时，我们用 $sum_{id,v_{id}=0}$ 记录它当前的和。

维护的时候我们需要注意，当一个数从在环外到入环的临界点我们用 $siz$ 记录一下，用函数 $\operatorname{lg}$ 来处理一下新的 $sum$ 即可。

对于仍然没有进入环的节点，我们就只能暴力跳了。因为数据特殊，所以最多不会暴力跳超过 11 次。

### Code

```cpp
#include <bits/stdc++.h>
using namespace std;
#define int long long
const int MAXN = 100000, MAXMOD = 10000;
int lcm(int a, int b) {
    return a * b / __gcd(a, b);
}
int n, q, mod, M = 1;
int a[MAXN + 5];
struct node {
    int L, R;
    bool ok; int tag, v, sum[60];
} seg[MAXN * 4 + 5];
int vis[MAXN + 5];
int siz[MAXN + 5];
void update(int id) {
    int lc = (id << 1), rc = (id << 1 | 1);
    seg[id].ok = (seg[lc].ok & seg[rc].ok);
    seg[id].v = 0;
    if (!seg[id].ok) seg[id].sum[0] = seg[lc].sum[seg[lc].v] + seg[rc].sum[seg[rc].v];
    else {
        // 从0开始从新记录循环节
        int x = seg[lc].v, y = seg[rc].v;
        for (int i = 0; i < M; i ++) {
            seg[id].sum[i] = seg[lc].sum[x] + seg[rc].sum[y];
            x = (x + 1) % M, y = (y + 1) % M;
        }
    }
    return ;
}
void pushdown(int id) {
    int lc = (id << 1), rc = (id << 1 | 1);
    (seg[lc].v += seg[id].tag ) %= M;
    (seg[rc].v += seg[id].tag ) %= M;
    (seg[lc].tag += seg[id].tag ) %= M;
    (seg[rc].tag += seg[id].tag ) %= M;
    seg[id].tag = 0;
    return ;
}
void lg(int id) {
    //处理临界点
    if (siz[seg[id].sum[0]]) {
        for (int i = 1; i < M; i ++) seg[id].sum[i] = seg[id].sum[i - 1] * seg[id].sum[i - 1] % mod;
        seg[id].ok = 1; seg[id].v = 0;
    }
    return ;
}
void build(int id, int l, int r) {
    seg[id] = {l, r, 0, 0, 0};
    if (l == r) {
        seg[id].sum[0] = a[l];
        lg(id);
        return ;
    }
    int mid = (l + r) / 2;
    build(id << 1, l, mid);
    build(id << 1 | 1, mid + 1, r);
    update(id);
    return ;
}
void modify(int id, int L, int R) {
    if (L <= seg[id].L && seg[id].R <= R) {
        if (seg[id].ok == 1) {
            seg[id].v = (seg[id].v + 1) % M;
            seg[id].tag = (seg[id].tag + 1) % M;
            //入环的，在环上跳
            return;
        } else {
            if (seg[id].L == seg[id].R) {
                seg[id].sum[0] = seg[id].sum[0] * seg[id].sum[0] % mod;
                lg(id);
                return ;
            }
            //没有入环的，暴力修改
            pushdown(id);
            modify(id << 1, L, R);
            modify(id << 1 | 1, L, R);
            update(id);
            return;
        }
    }
    if (R < seg[id].L || seg[id].R < L) return;
    pushdown(id);
    modify(id << 1, L, R);
    modify(id << 1 | 1, L, R);
    update(id);
    return ;
}
int query(int id, int L, int R) {
    if(L <= seg[id].L && seg[id].R <= R) return seg[id].sum[seg[id].v];
    if (R < seg[id].L || seg[id].R < L) return 0;
    pushdown(id);
    return query(id << 1, L, R) + query(id << 1 | 1, L, R);
}
signed main() {
    scanf("%lld%lld%lld", &n, &q, &mod);
    for (int i = 0; i < mod; i ++) {
        for (int j = 1, x = i; ; j ++, x = x * x % mod)
            if (vis[x]) {
                siz[x] = j - vis[x]; // 标记临界点
                break;
            } else vis[x] = j;
        for (int j = 1, x = i; vis[x] ; j ++, x = x * x % mod)
            vis[x] = 0;
    }
    for (int i = 0; i < mod; i ++)
	    if (siz[i]) M = lcm(siz[i], M);
    for (int i = 1; i <= n; i ++) scanf("%lld", &a[i]);
    build(1, 1, n);
    for (int i = 1; i <= q; i ++) {
        int op, l, r;
        scanf("%lld%lld%lld", &op, &l, &r);
        if(op == 1)
            modify(1, l, r);
        else
            printf("%lld\n", query(1, l, r));
    }
    return 0;
}
```
