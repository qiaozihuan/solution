考察算法：**标记永久化**。

### 形式化题意
有 $n$ 个可重集合，有三种操作：

1. `1 l r k`，在第 $l,l+1\dots r-1,r$ 个集合中插入一个 $k$。

2. `2 l r`，设第 $l,l+1\dots r-1,r$ 个集合的并集中的最大值为 $T$，对于第 $l,l+1\dots r-1,r$ 个集合，如果包含 $T$，就删去恰好一个 $T$。

3. `3 l r`，查询 2 操作中的 $T$。

### 解题思路
我们建一棵线段树，每个节点用一个堆记录永久化标记。对于操作 1 显然好维护，打赏标记，更新最大值即可。对于操作 3，直接查询。注意，如果当前的区间有永久化标记，答案要跟标记取 max。对于操作 2，先用操作 3 查询出最大值，考虑如果一个点有永久化标记，并且需要删除 $T$，分三种情况讨论：

1. 永久化标记中包含 $T$，删掉当前的永久化标记，对于不在删除操作区间内的重新打上标记。

2. 永久化标记中不包含 $T$，往下查找。

3. 当前区间中不包含 $T$，即最大值比 $T$ 小，直接退出，注意**不是不等于 $T$**。（相信你们都比我聪明，不会犯这种低级错误）

### 代码部分
加上了卡常，码风恶臭，勿喷。
```cpp
#include <bits/stdc++.h>
using namespace std;
const int N = 2e5 + 5;
int n, m, op, l, r, k, t[N << 3];
priority_queue <int> q[N << 3];
inline int ls (int x)
    {return x << 1;}
inline int rs (int x)
    {return x << 1 | 1;}
inline void push_up (int x)
{
    t[x] = max (t[ls (x)], t[rs (x)]);
    if (q[x].size ())
        t[x] = max (t[x], q[x].top ());
}
inline void update (int x, int l, int r, int L, int R, int p)
{
    if (L <= l && r <= R)
        return q[x].push (p),
        t[x] = max (t[x], p),
        void ();
    int mid = l + r >> 1;
    if (L <= mid)
        update (ls (x), l, mid, L, R, p);
    if (mid < R)
        update (rs (x), mid + 1, r, L, R, p);
    push_up (x);
}
inline int query (int x, int l, int r, int L, int R)
{
    if (L <= l && r <= R)
        return t[x];
    int mid = l + r >> 1, res = -1;
    if (q[x].size ())
        res = q[x].top ();
    if (L <= mid)
        res = max (res, query (ls (x), l, mid, L, R));
    if (mid < R)
        res = max (res, query (rs (x), mid + 1, r, L, R));
    return res;
}
inline void Erase (int x, int l, int r, int L, int R, int T)
{
    if (T < 0)
        return;
    if (t[x] < T)
        return;
    if (q[x].size () && q[x].top () == T)
    {
        q[x].pop ();
        if (l < L)
            update (x, l, r, l, L - 1, T);
        if (R < r)
            update (x, l, r, R + 1, r, T);
        push_up (x);
        return;
    }
    int mid = l + r >> 1;
    if (L <= mid)
        Erase (ls (x), l, mid, L, R, T);
    if (mid < R)
        Erase (rs (x), mid + 1, r, L, R, T);
    push_up (x);
}
inline int read ()
{
    register int x = 0;
    char c = getchar_unlocked ();
    while (c > '9' || c < '0')
        c = getchar_unlocked ();
    while ('0' <= c && c <= '9')
        x = (x << 3) + (x << 1) + (c ^ '0'),
        c = getchar_unlocked ();
    return x;
}
inline void write (int x)
{
    if (x < 0)
        return putchar ('-'),
        putchar ('1'),
        void ();
    if (x > 9)
        write (x / 10);
    putchar (x % 10 + '0');
}
signed main ()
{
    n = read ();
    m = read ();
    for (int i = 1; i <= (n << 3); ++ i)
        t[i] = -1,
        q[i].push (-1);
    while (m --)
    {
        op = read ();
        l = read ();
        r = read ();
        if (op == 1)
            update (1, 1, n, l, r, read ());
        if (op == 2)
            Erase (1, 1, n, l, r, query (1, 1, n, l, r));
        if (op == 3)
            write (query (1, 1, n, l, r)),
            putchar ('\n');
    }
    return 0;
}
```
