给出一种利用数据结构而相对的暴力做法

Julia 的策略是：每次选择“其他分数最大的人所选择的队伍”中人数最大的一支队伍；若人数相同则任意选择。

因此可以很自然地想到，最能够针对 Julia 的情况是：**Julia 选择的队伍必输**。

同时，题目要求领先的比赛场数尽可能少，则其他人需要尽可能下注获胜队伍。因此：

- 对于分数最大的一批人（除去 Julia），设有 $x$ 个，其中有 $\left\lfloor\frac{x}{2}\right\rfloor$ 个人可以与 Julia 下注不同队伍。
- 而对于分数严格小于最大一批的人，所有人都可以与 Julia 下注不同队伍。

因此，我们可以考虑**区间修改**来维护分数。

首先将 $p$ 进行降序排序，其中最左侧是 Julia。

设当前分数最大的一批人是区间 $[2,r]$，则：

对于每一场比赛，将区间 $\left[2,1+\left\lfloor\frac{r-1}{2}\right\rfloor\right]$ 加上 $1$，同时对严格小于的一批人 $[r+1,n]$ 也加上 $1$。

何时结束比赛？显然，如果其他人的最大分数达到与 Julia 相等，且人数超过 $2$ 个，则必然有某一个人分数在下一场比赛下注中超过 Julia，Julia 失去领先。

区间修改使用线段树，使用懒标记可以做到单次 $O(\log n)$。

而 $r$ 可以通过二分求取，每次用线段树单点查询，查找复杂度为 $O(\log^2 n)$。

总时间复杂度为 $O(A\log^2 n)$，其中 $A$ 是 $p$ 的值域范围。

然而本题 $A$ 达到了 $10^{16}$，这样的复杂度显然无法通过。

考虑优化。

其实容易发现，对于分数最大的一批人，他们在进行若干次修改后又会达到同一分数（如果没有胜过 Julia 的话），修改次数实际上是 $len=1+\left\lfloor\log_2x\right\rfloor$，得到的分数是 $w=\left\lfloor\log_2x\right\rfloor$，其中 $x=1$ 的情况需要特判。

因此，如果其他最大分数 $ma$ 在加上 $w$ 后仍然不超过 $p_1$，可以直接对 $[2,r]$ 加上 $w$，而对 $[r+1,n]$ 加上 $len$，这样能够得到一点优化：

```cpp
void quick(int len, int r) {
    update(1, 1, n, 2, r, len - 1);
    update(1, 1, n, r + 1, n, len);
    ans += len;
}
```

但是这样优化的量级与 $A$ 的量级仍然完全不同，需要再优化。

观察上述修改的特点，实际上是落后的人 $[r+1,n]$ 与 $[1,n]$ 的分差缩小了 $1$ 分。

由于 $len$ 只与 $x$ 相关，我们可以直接考虑修改直到下一批人追上的情况（同样前提是没有胜过 Julia）。

设 $\Delta=p_r-p_{r+1}$，则我们只需要修改 $\Delta$ 次就可以让下一批人追上最大的一批。

总共得到的分数为：$[2,r]$ 增加 $\Delta\times w$，$[r+1,n]$ 增加 $\Delta\times len$。

同时需要考虑 $r=n$ 的情况，此时只需要让最大的一批去追赶 Julia 即可：

$\Delta=\left\lfloor\frac{p_1-p_2}{w}\right\rfloor$。

```cpp
void quick(int len, int r) {
    long long a1 = ma, a2 = query(1, 1, n, 2);
    if (r == n) {
        long long k = (a1 - a2) / (len - 1);
        // delta 取值
        update(1, 1, n, 2, n, k * (len - 1));
        ans += k * len;
    } else {
        long long ar = query(1, 1, n, r);
        long long ark = query(1, 1, n, r + 1);
        long long k = min(len == 1 ? a1 - a2 : (a1 - a2) / (len - 1), ar - ark);
        // 取 min 是为了特判胜过 Julia 的情况
        if (k == 0) k = ar - ark; // 此处特判 x=1 的情况
        update(1, 1, n, 2, r, k * (len - 1));
        update(1, 1, n, r + 1, n, k * len);
        ans += k * len;
    }
}
```

通过这种方法，我们可以保证每次要么逼近胜过 Julia 的条件，要么必定使下一批人赶上前面一批。

修改次数不超过 $n$，即总时间复杂度为 $O(n\log^2 n)$，可以通过本题。

参考代码：

```cpp
#include<iostream>
#include<cmath>
#include<algorithm>
#define mid ((l + r) >> 1)
#define son (root << 1)
using namespace std;

const int MAXN = 1e5 + 7;
long long tr[MAXN << 2], lazy[MAXN << 2];

// 习惯用 a 代替了原题面中的 p
long long a[MAXN];

inline void pushup(int root) {
    tr[root] = max(tr[son], tr[son + 1]);
}

inline void fun(int root, long long v) {
    tr[root] += v;
    lazy[root] += v;
}

inline void pushdown(int root) {
    fun(son, lazy[root]);
    fun(son + 1, lazy[root]);
    lazy[root] = 0;
}

void build(int root, int l, int r) {
    if (l == r) {
        tr[root] = a[l];
    } else {
        build(son, l, mid);
        build(son + 1, mid + 1, r);
        pushup(root);
    }
}

void update(int root, int l, int r, int ll, int lr, long long v) {
    if (r < ll || l > lr) return;
    if (l >= ll && r <= lr) {
        fun(root, v);
        return;
    }
    pushdown(root);
    update(son, l, mid, ll, lr, v);
    update(son + 1, mid + 1, r, ll, lr, v);
    pushup(root);
}

long long query(int root, int l, int r, int x) {
    if (l == r) return tr[root];
    pushdown(root);
    if (x <= mid) return query(son, l, mid, x);
    return query(son + 1, mid + 1, r, x);
}

int n;
long long ans;

bool cmp(long long x, long long y) {
    return x > y;
}

// ma 表示 Julia 的分数 p_1
long long ma;

// quick 快速修改
void quick(int len, int r) {
    long long a1 = ma, a2 = query(1, 1, n, 2);
    if (r == n) {
        long long k = (a1 - a2) / (len - 1);
        update(1, 1, n, 2, n, k * (len - 1));
        ans += k * len;
    } else {
        long long ar = query(1, 1, n, r);
        long long ark = query(1, 1, n, r + 1);
        long long k = min(len == 1 ? a1 - a2 : (a1 - a2) / (len - 1), ar - ark);
        if (k == 0) k = ar - ark;
        update(1, 1, n, 2, r, k * (len - 1));
        update(1, 1, n, r + 1, n, k * len);
        ans += k * len;
    }
}

int main() {
    ios::sync_with_stdio(0);
    cin.tie(0), cout.tie(0);

    cin >> n;
    for (int i = 1; i <= n; i++)
        cin >> a[i];

    ma = a[1];
    sort(a + 1, a + n + 1, cmp);
    build(1, 1, n);

    while (1) {
        long long v = query(1, 1, n, 2);

        // 二分查 r
        int l = 2, r = n;
        while (l <= r) {
            if (query(1, 1, n, mid) < v)
                r = mid - 1;
            else
                l = mid + 1;
        }

        if (v == ma && r > 2) break;

        int len = log2(r - 1) + 1;

        if (len - 1 <= ma - v) {
            quick(len, r);
        } else {
            // 胜过 Julia 的场次小于一次循环
            // 此时每次修改都会让 p_2 增加
            // 则对 ans 的贡献即为 p_1-p_2，追上即可
            ans += (ma - v);
            break;
        }
    }

    cout << ans;
    return 0;
}
```
