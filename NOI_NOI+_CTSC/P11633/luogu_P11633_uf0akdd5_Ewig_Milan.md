为什么相比于 P11630 这题的题解和提交数这么少？~~应该是大家关键词喜欢搜“WC”~~。

说回正题，状态设计：$f_{i,j}$ 表示第 $i$ 个人受 $j$ 下攻击时的最优收益，那么可以考虑 $j$ 的增减以进行转移。但别急着去写转移方程，先把不优的转移丢掉：

* $j$ 增加：

  * $j$ 小于 $a_{i+1}$ 时，增加后不应超过 $a_{i+1}$，证明考虑把大于 $a_{i+1}$ 的增量滞后。
  * 否则，$j$ 不应增加，证明考虑将所有增量滞后。


* $j$ 减少（此处其实还可以加入 $b_{i+1}$ 正负的讨论进行优化，但只是常数优化，非必需）：

  * $j$ 小于 $a_{i+1}$ 时，不应减少，因为此时减少无法带来正收益。
  * 否则，只能减少为 $a_{i+1}-1$，因为减少过程中只有 $a_{i+1}\to a_{i+1}-1$ 这一处会带来正收益。

然后就可以写转移方程了：（认为 $\to$ 在以**取更大者**的方式赋值）
$$
\begin{cases}
 f_{i,j}+b_i\to f_{i+1,j}&j\geq a_{i+1} \\\\
  f_{i,j}\to f_{i+1,a_{i+1}-1}
&j\geq a_{i+1}\\\\
  f_{i,j}\to f_{i+1,j} &j<a_{i+1} \\\\
  f_{i,j}-m\cdot(a_{i+1}-j)+b_{i+1}\to f_{i+1,a_{i+1}}
&j<a_{i+1}
\end{cases}
$$

这个东西是可以用两颗线段树维护的；或者存同一棵树，但每个点两个信息，本质一样。

## Code

```cpp
#include <bits/stdc++.h>
#define ll long long
using namespace std;

const int N = 500100;

int n, m, Nn;
int A[N], B[N];
vector<int> dc;

struct Seg_T {
    vector<ll> ma, ly;
    void cl(int x) {
        ma.resize(0), ma.resize(x << 2);
        ly.resize(0), ly.resize(x << 2);
    }
    void push_up(int rt) {ma[rt] = max(ma[rt << 1], ma[rt << 1 | 1]);}
    void build(int rt, int l, int r) {
        if(l == r) {
            ma[rt] = -(ll)m * dc[l - 1];
            return;
        }
        int mid = l + r >> 1;
        build(rt << 1, l, mid);
        build(rt << 1 | 1, mid + 1, r);
        push_up(rt);
    }
    void push_down(int rt) {
        if(!ly[rt]) return;
        ly[rt << 1] += ly[rt], ly[rt << 1 | 1] += ly[rt];
        ma[rt << 1] += ly[rt], ma[rt << 1 | 1] += ly[rt];
        ly[rt] = 0;
    }
    void modify(int rt, int l, int r, int ql, int qr, ll x) {
        if(ql > qr) return;
        if(ql <= l && qr >= r) {
            ma[rt] += x, ly[rt] += x;
            return;
        }
        push_down(rt);
        int mid = l + r >> 1;
        if(ql <= mid) modify(rt << 1, l, mid, ql, qr, x);
        if(qr > mid) modify(rt << 1 | 1, mid + 1, r, ql, qr, x);
        push_up(rt);
    }
    ll query(int rt, int l, int r, int ql, int qr) {
        if(ql <= l && qr >= r) return ma[rt];
        push_down(rt);
        int mid = l + r >> 1;
        ll ans = -1e15;
        if(ql <= mid) ans = max(ans, query(rt << 1, l, mid, ql, qr));
        if(qr > mid) ans = max(ans, query(rt << 1 | 1, mid + 1, r, ql, qr));
        return ans;
    }
}t1, t2;

void work() {
    scanf("%d%d", &n, &m);
    for(int i = 1; i <= n; i++) {
        scanf("%d%d", &A[i], &B[i]);
        dc.push_back(A[i]), dc.push_back(A[i] - 1);
    }
    dc.push_back(0);
    sort(dc.begin(), dc.end());
    Nn = unique(dc.begin(), dc.end()) - dc.begin();
    dc.resize(Nn), t1.cl(Nn), t2.cl(Nn), t1.build(1, 1, Nn);
    for(int i = 1; i <= n; i++) A[i] = lower_bound(dc.begin(), dc.end(), A[i]) - dc.begin() + 1;
    for(int i = 1; i <= n; i++) {
        ll ma1 = t1.query(1, 1, Nn, A[i], Nn), ma2 = t2.query(1, 1, Nn, 1, A[i] - 1);
        ll fij = t1.query(1, 1, Nn, A[i], A[i]), fij_1 = t1.query(1, 1, Nn, A[i] - 1, A[i] - 1);
        fij = max(fij + B[i], ma2 - (ll)m * dc[A[i] - 1] + B[i]) - fij, fij_1 = max(fij_1, ma1) - fij_1;
        t1.modify(1, 1, Nn, A[i], A[i], fij), t2.modify(1, 1, Nn, A[i] - 1, A[i] - 1, fij_1);
        t2.modify(1, 1, Nn, A[i], A[i], fij), t1.modify(1, 1, Nn, A[i] - 1, A[i] - 1, fij_1);
        t1.modify(1, 1, Nn, A[i] + 1, Nn, B[i]), t2.modify(1, 1, Nn, A[i] + 1, Nn, B[i]);
    }
    printf("%lld\n", t1.ma[1]);
}

int main() {
    int T; scanf("%d", &T);
    while(T--) {
        dc.resize(0);
        work();
    }
    return 0;
}
```
