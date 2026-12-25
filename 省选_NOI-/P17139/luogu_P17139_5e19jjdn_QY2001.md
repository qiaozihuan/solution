## 题意简述

有 $N$ 个踏板，第 $i$ 个踏板坐标为 $(X_i,\,i)$。从踏板 $i$ 可以移动到踏板 $j$ 当且仅当 $i<j$ 且 $|X_i-X_j|\le D$。对每个踏板求出发能到达的踏板数（包括自身）。

## 题目分析

由于只能向编号更大的踏板移动，整个转移图是一个 DAG。我们从后往前考虑，并把从 $i$ 出发能到达的踏板按坐标与 $X_i$ 的大小关系分为三类：

- $L_i$：坐标 $<X_i$ 且能从 $i$ 到达的踏板集合。
- $M_i$：坐标 $=X_i$ 且能从 $i$ 到达的踏板集合。
- $R_i$：坐标 $>X_i$ 且能从 $i$ 到达的踏板集合。

三者互不相交，所求答案即为 $|L_i|+|M_i|+|R_i|$。

先考虑 $R_i$。若 $R_i\neq\varnothing$，令 $k$ 为 $R_i$ 中编号最小的元素。可以证明：

$$
R_i = R_k \cup \{\,j \mid i<j,\; X_i<X_j\le X_k \,\},
$$

且右端两集合不交。

## 证明
任取 $j\in R_i$。若 $X_j>X_k$，在 $i$ 到 $j$ 的路径上取第一个坐标 $>X_k$ 的点 $v$ 及其前驱 $u$，有 $X_u\le X_k<X_v$ 且 $X_v-X_u\le D$，因此 $X_v-X_k\le D$。又 $k<v$，故 $k$ 可直接走到 $v$，从而 $j\in R_k$。若 $X_j\le X_k$，由 $k$ 的定义有 $X_i<X_j\le X_k\le X_i+D$，结合 $i<j$ 知 $i$ 可直接走到 $j$，即 $j$ 属于右端集合。反之，右端集合中的点显然能从 $i$ 到达。$\varnothing$ 对 $L_i$ 有对称结论：若 $L_i\neq\varnothing$，取编号最小的 $k\in L_i$，则

$$
L_i = L_k \cup \{\,j \mid i<j,\; X_k\le X_j<X_i \,\}。
$$

而 $M_i$ 恰为 $i$ 及之后坐标等于 $X_i$ 的所有踏板，可后缀计数得到。

于是我们可以倒序计算。设已处理完编号 $>i$ 的所有踏板，维护一个数据结构，支持：

- 添加一个踏板（坐标 $x$，编号 $i$）。
- 查询坐标在某一区间内的踏板中编号的最小值。
- 查询坐标在某一区间内的踏板个数。

坐标值域较大，先离散化所有 $X_i$。用线段树维护：最小值初始为 $+\infty$，计数初始为 $0$。倒序枚举 $i$：

1. 更新后缀相等计数，得到 $|M_i|$。
2. 查询 $[X_i+1,\,X_i+D]$ 内的最小编号 $k$。若存在，则  
   $|R_i| = |R_k| + ($ 区间 $[X_i+1,\,X_k]$ 内的踏板数 $)$；否则 $|R_i|=0$。
3. 查询 $[X_i-D,\,X_i-1]$ 内的最小编号 $k$。若存在，则  
   $|L_i| = |L_k| + ($ 区间 $[X_k,\,X_i-1]$ 内的踏板数 $)$；否则 $|L_i|=0$。
4. 记录答案 $ans_i = |M_i|+|L_i|+|R_i|$。
5. 将踏板 $i$ 加入线段树。

每次查询和更新都是 $O(\log N)$，总时间复杂度 $O(N\log N)$。正确性与复杂度均满足要求。

**C++ 代码**

```cpp
#include <bits/stdc++.h>
using namespace std;
const int N = 300005, INF = 1e9;
int n, d, x[N], v[N], m;
int mn[N<<2], ct[N<<2];
int R[N], L[N], ans[N], eq[N];

void upd(int p, int l, int r, int pos, int val) {
    if (l == r) {
        mn[p] = min(mn[p], val);
        ct[p]++;
        return;
    }
    int mid = (l+r)>>1;
    if (pos <= mid) upd(p<<1, l, mid, pos, val);
    else upd(p<<1|1, mid+1, r, pos, val);
    mn[p] = min(mn[p<<1], mn[p<<1|1]);
    ct[p] = ct[p<<1] + ct[p<<1|1];
}

int qmin(int p, int l, int r, int ql, int qr) {
    if (ql > r || qr < l) return INF;
    if (ql <= l && r <= qr) return mn[p];
    int mid = (l+r)>>1;
    return min(qmin(p<<1, l, mid, ql, qr),
               qmin(p<<1|1, mid+1, r, ql, qr));
}

int qsum(int p, int l, int r, int ql, int qr) {
    if (ql > r || qr < l) return 0;
    if (ql <= l && r <= qr) return ct[p];
    int mid = (l+r)>>1;
    return qsum(p<<1, l, mid, ql, qr) +
           qsum(p<<1|1, mid+1, r, ql, qr);
}

int idx(int val) {
    return lower_bound(v+1, v+m+1, val) - v;
}

int main() {
    ios::sync_with_stdio(false);
    cin.tie(0);
    cin >> n >> d;
    for (int i=1; i<=n; ++i) {
        cin >> x[i];
        v[++m] = x[i];
    }
    sort(v+1, v+m+1);
    m = unique(v+1, v+m+1) - v - 1;
    fill(mn, mn+(m<<2)+5, INF);
    
    for (int i=n; i>=1; --i) {
        int pos = idx(x[i]);
        eq[pos]++;
        int M = eq[pos];
        
        int rk = INF, lk = INF;
        int lpos = idx(x[i]+1);
        int rpos = idx(x[i]+d+1)-1;
        if (lpos <= rpos) rk = qmin(1,1,m,lpos,rpos);
        
        int lpos2 = idx(x[i]-d);
        int rpos2 = idx(x[i])-1;
        if (lpos2 <= rpos2) lk = qmin(1,1,m,lpos2,rpos2);
        
        int rval = 0, lval = 0;
        if (rk != INF) {
            int kpos = idx(x[rk]);
            int cnt = qsum(1,1,m, lpos, kpos);
            rval = R[rk] + cnt;
        }
        if (lk != INF) {
            int kpos = idx(x[lk]);
            int cnt = qsum(1,1,m, kpos, rpos2);
            lval = L[lk] + cnt;
        }
        R[i] = rval;
        L[i] = lval;
        ans[i] = M + rval + lval;
        
        upd(1,1,m,pos,i);
    }
    for (int i=1; i<=n; ++i) cout << ans[i] << " \n"[i==n];
    return 0;
}
```
