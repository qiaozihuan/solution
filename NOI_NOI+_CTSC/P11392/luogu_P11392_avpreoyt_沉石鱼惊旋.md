# 题目思路

以下用 $a$ 表示原数组 $A$，$i,j,k$ 对应原文的 $a,b,c$。

模拟赛题，一个一个 sub 想可能简单点？

sub 1 直接暴力枚举所有情况就能过。

sub 2 **如果**是单测 $[1,n]$ 的情况下（话说我做出这题之后都不知道这档分咋做？？），可以发现我们只要枚举 $i,j$。合法的 $k$ 是一段后缀。直接用树状数组或者线段树维护后缀 $\max$ 即可。

考虑 sub 3。发现这个 $i,j$ 如果缩小到 $i\leq i'\leq j'\leq j$，那么 $k$ 的可行范围只会增大。$a_k$ 的选择是不劣的，我们尝试把 $i,j$ 缩小到一个最优的情况。只要中间有比 $\min\{a_i,a_j\}$ 大的数，就一定可以把 $i$ 或 $j$ 挪过去。递归地考虑这个过程，结束情况代表 $a_i,a_j$ 都比 $[i+1,j-1]$ 中间的大。

这个结束状态相当于是，前方第一个比自己大的 $pre_i$ 和自己 $i$，自己 $i$ 和后方第一个比自己大的 $nxt_i$，这两对区间。单调栈不难求出。**这样的区间只有 $\mathcal O(n)$ 个**。

考虑多测的情况。根据 sub 2 的做法，我们先求出每组 $i,j$ 对应的 $k$ 的范围。移项得到 $k\geq 2j-i$。加入的时候要保证 $i,j,k$ 至少都要 $\geq l$，所以倒序枚举 $l$。加入的时候就是对一个后缀 $[2j-i,n]$ 打标记，$tag_k\gets \max\{tag_k,a_i+a_j\}$。之后要求的是 $[l,r]$ 之间最大的 $tag_k+a_k$。通过线段树不难实现。这里线段树实现需要一个附加一个静态区间 $\max$，但是可以发现求的范围一定是线段树的一个节点的范围。在建树的时候多求一个 $mxk_i$ 表示这个节点内最大的 $a_k$ 即可。代码除去快读快写还是很短的。

# 完整代码

[洛谷 record 198020029](https://www.luogu.com.cn/record/198020029)

```cpp
#include <bits/stdc++.h>
using namespace std;
#define getchar() p1 == p2 && (p2 = (p1 = buf) + fread(buf, 1, 1000000, stdin), p1 == p2) ? EOF : *p1++
char buf[1000000], *p1 = buf, *p2 = buf;
template <typename T>
void read(T &x)
{
    x = 0;
    int f = 1;
    char c = getchar();
    for (; c < '0' || c > '9'; c = getchar())
        if (c == '-')
            f = -f;
    for (; c >= '0' && c <= '9'; c = getchar())
        x = x * 10 + c - '0';
    x *= f;
}
template <typename T, typename... Args>
void read(T &x, Args &...y)
{
    read(x);
    read(y...);
}
template <class T>
void write(T x)
{
    static int stk[30];
    if (x < 0)
        putchar('-'), x = -x;
    int top = 0;
    do
    {
        stk[top++] = x % 10, x /= 10;
    } while (x);
    while (top)
        putchar(stk[--top] + '0');
}
template <class T>
void write(T x, char lastChar) { write(x), putchar(lastChar); }
template <typename T>
void chkmx(T &x, T y) { x = max(x, y); }
template <typename T>
void chkmn(T &x, T y) { x = min(x, y); }
#define FIO(s)                    \
    freopen(s ".in", "r", stdin); \
    freopen(s ".out", "w", stdout);
int n, Q;
int a[500020];
int ans[500020];
vector<array<int, 2>> q[500020];
int stk[500020], top;
int pre[500020];
int nxt[500020];
vector<int> vec[500020];
struct SegTree
{
    struct node
    {
        int mx, mxk, lzy;
    } t[500020 << 2];
#define ls id << 1
#define rs id << 1 | 1
    void push_up(int id) { t[id].mx = max(t[ls].mx, t[rs].mx); }
    void push_down(int id, int l, int r)
    {
        chkmx(t[ls].lzy, t[id].lzy);
        chkmx(t[rs].lzy, t[id].lzy);
        t[ls].mx = max(t[ls].mx, t[ls].mxk + t[ls].lzy);
        t[rs].mx = max(t[rs].mx, t[rs].mxk + t[rs].lzy);
    }
    void build(int id = 1, int l = 1, int r = n)
    {
        t[id].lzy = 0;
        if (l == r)
            return t[id].mx = t[id].mxk = a[l], void();
        int mid = l + r >> 1;
        build(ls, l, mid);
        build(rs, mid + 1, r);
        push_up(id);
        t[id].mxk = max(t[ls].mxk, t[rs].mxk);
    }
    void modify(int ql, int qr, int k, int id = 1, int l = 1, int r = n)
    {
        if (r < ql || l > qr)
            return;
        if (ql <= l && r <= qr)
            return chkmx(t[id].lzy, k), t[id].mx = max(t[id].mx, t[id].mxk + t[id].lzy), void();
        push_down(id, l, r);
        int mid = l + r >> 1;
        modify(ql, qr, k, ls, l, mid);
        modify(ql, qr, k, rs, mid + 1, r);
        push_up(id);
    }
    int query(int ql, int qr, int id = 1, int l = 1, int r = n)
    {
        if (r < ql || l > qr)
            return 0;
        if (ql <= l && r <= qr)
            return t[id].mx;
        push_down(id, l, r);
        int mid = l + r >> 1;
        return max(query(ql, qr, ls, l, mid), query(ql, qr, rs, mid + 1, r));
    }
} T;
int main()
{
    // FIO("triple");
    read(n);
    for (int i = 1; i <= n; i++)
        read(a[i]);
    read(Q);
    for (int i = 1; i <= Q; i++)
    {
        int l, r;
        read(l, r);
        q[l].push_back({r, i});
    }
    a[0] = a[n + 1] = 1e9;
    stk[top = 1] = 0;
    for (int i = 1; i <= n; i++)
    {
        while (top && a[stk[top]] < a[i])
            top--;
        pre[i] = stk[top];
        stk[++top] = i;
    }
    stk[top = 1] = n + 1;
    for (int i = n; i >= 1; i--)
    {
        while (top && a[stk[top]] < a[i])
            top--;
        nxt[i] = stk[top];
        stk[++top] = i;
    }
    // for (int i = 1; i <= n; i++)
    //     cout << pre[i] << ' ';
    // cout << '\n';
    // for (int i = 1; i <= n; i++)
    //     cout << nxt[i] << ' ';
    // cout << '\n';
    for (int i = 1; i <= n; i++)
    {
        if (pre[i] != 0)
            vec[pre[i]].push_back(i);
    }
    for (int i = 1; i <= n; i++)
    {
        if (nxt[i] != n + 1)
            vec[i].push_back(nxt[i]);
    }
    T.build();
    for (int l = n; l >= 1; l--)
    {
        for (int r : vec[l])
        {
            if (r + r - l <= n)
                T.modify(r + r - l, n, a[l] + a[r]);
        }
        // cout << l << '\n';
        for (auto [r, id] : q[l])
            ans[id] = T.query(l, r);
        // for (int i = 1; i <= n; i++)
        //     cout << T.query(i, i) << ' ';
        // cout << '\n';
    }
    for (int i = 1; i <= Q; i++)
        write(ans[i], '\n');
    return 0;
}
```
