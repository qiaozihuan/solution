哇塞我第一次场切蓝 ds 哎。

哇塞我怎么被卡常了？

哇塞卡单 $\log$ 的出题人真是 $\{109,97,109,97\}$ 爆炸了。

> 如果您是出题人/造数据的容我为我的不文明说句对不起，但确实赛时卡了 1h 没卡过去赛后发现其实就超了 `100ms` 左右有点生气。 

哇塞怎么赛后又给我放过了，我怎么就超时了 $\rm eps$ 秒啊？

哇塞哇塞哇塞哇塞。

首先对每个序列预处理出一个 $tL_i$ 表示：最大的“满足 $tL_i-1 \sim i$ 中有 $k+1$ 个 $\geq a_i$ 的数” 的下标（特别的，这里认为所有 $j<i$ 且 $a_j=a_i$ 的 $a_j$ 不算做 $\geq a_i$）。然后询问就能变成查询所有满足：

$$
\begin{cases}
l \leq i \leq r \\
tL_i \leq l
\end{cases}
$$

的点数量了，这是经典的[二维数点](https://www.luogu.com.cn/problem/P10814)问题，已经单 $\log$ 了，那只需要考虑求 $tL_i$ 了。

然后你会发现上一个[线段树二分](https://zhuanlan.zhihu.com/p/573489802)就做完了，但场上过不去。你还需要学习一个叫做[树状数组倍增](https://www.cnblogs.com/RuntimeErr/p/16599951.html)的东西，但是既然它赛后放过了那就不展开讲了，你直接线段树二分吧，他的优势在于这个算法只有五个字，比树状数组倍增少一个字，有很大的写题解时间的开销节省。

时间复杂度：$O(n \log n)$。

code：

```cpp

#include <bits/stdc++.h>

namespace IO
{
    template <typename Type>
    void read(Type &x)
    {
        char ch = getchar_unlocked();
        x = 0;
        bool f = 0;
        while (ch < '0' || ch > '9')
            f |= (ch == '-'), ch = getchar_unlocked();
        while (ch >= '0' && ch <= '9')
            x = ((x << 1) + (x << 3) + (ch ^ 48)), ch = getchar_unlocked();
        x = f ? -x : x;
    }
}

using namespace std;
using namespace IO;

#define N 2000005

int n, k, q, pos, l, r, mid;
int a[N], num[N], tL[N];

bool cmp(int i, int j)
{
    if (a[i] == a[j])
        return i > j;
    return a[i] < a[j];
}

struct SegmentTree
{
#define lson(x) (x << 1)
#define rson(x) (x << 1 | 1)
#define Judge(x) (tree[x].l <= r && tree[x].r >= l)
    int sum[N << 2];
    inline void modify(int t, int idx, int l, int r)
    {
        if (l == idx && r == idx)
        {
            sum[t]++;
            return;
        }
        mid = (l + r) >> 1;
        (idx <= mid) ? (modify(lson(t), idx, l, mid)) : (modify(rson(t), idx, mid + 1, r));
        sum[t] = sum[lson(t)] + sum[rson(t)];
    }
    inline int query(int t, int idx, int &temp, int l, int r)
    {
        if (r <= idx && temp - sum[t] > 0)
        {
            temp -= sum[t];
            return -1;
        }
        if (l == r && temp == sum[t])
            return l;
        int mid = (l + r) >> 1;
        int pos = (mid + 1 >= idx) ? -1 : query(rson(t), idx, temp, mid + 1, r);
        return (pos != -1) ? pos : query(lson(t), idx, temp, l, mid);
    }
} s1;

int ans[N];

struct Answer
{
    int idx, f, l;
};

vector<Answer> v1[N];

#define lowbit(i) (i & (-i))

struct BIT
{
    int tree[N];
    inline void add(int t, int val)
    {
        for (int i = t; i <= n; i += lowbit(i))
            tree[i] += val;
    }
    inline int query(int t)
    {
        int res = 0;
        for (int i = t; i; i -= lowbit(i))
            res += tree[i];
        return res;
    }
} B1;

vector<int> cnt[N];

int main()
{
    read(n), read(k), read(q);
    for (int i = 1; i <= n; i++)
    {
        read(a[i]);
        cnt[a[i]].push_back(i);
    }
    int pos = 0;
    for (int i = 1; i <= n; i++)
        for (int j = (int)cnt[i].size() - 1; j >= 0; j--)
            num[++pos] = cnt[i][j];
    for (int t = 1; t <= n; t++)
    {
        int i = num[t];
        int num = k;
        tL[i] = s1.query(1, i, num, 1, n);
        tL[i] = (tL[i] == -1) ? 1 : tL[i] + 1;
        s1.modify(1, i, 1, n);
    }
    for (int i = 1; i <= q; i++)
    {
        read(l), read(r);
        v1[r].push_back((Answer){i, 1, l});
        if (l > 1)
            v1[l - 1].push_back((Answer){i, 0, l});
    }
    for (int i = 1; i <= n; i++)
    {
        B1.add(tL[i], 1);
        for (int j = 0; j < v1[i].size(); j++)
            ans[v1[i][j].idx] += (v1[i][j].f) ? B1.query(v1[i][j].l) : (-B1.query(v1[i][j].l));
    }
    for (int i = 1; i <= q; i++)
        printf("%d\n", ans[i]);
}
```
