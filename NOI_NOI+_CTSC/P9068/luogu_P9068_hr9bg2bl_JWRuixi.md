### 题意

给定长度为 $n$ 的序列，定义两个逆序对 $(i,j),(i^\prime,j^\prime)$ **本质不同**当且仅当 $a_i \not= a_{i^\prime} \lor a_j \not= a_{j^\prime}$。

给定 $m$ 此修改 `x y`：$a_x \gets y$，对于每次修改输出序列本质不同逆序对数。 

$n,m \le 10^5,a_i \le n$。

### 分析

如果没有本质不同，那么这道题就是一个 CDQ 分治板子题。考虑加入本质不同的限制后为什么会影响正确性，那是因为同一个值会进行多次贡献，那么我们只要钦定每个值只有一个位置贡献答案就解决了！

考虑位置 $i$，设 $a_i = p$，那么贡献分为两种：

1. $j \in [1, i - 1], a_j > p$；
2. $j \in [i + 1, n], a_j < p$。

要求每个值之贡献一次。

两种贡献本质相同，我们只考虑第一种。

为了不算漏，我们显然想要 $[1, i - 1]$ 这个区间尽可能大，所以我们只在每个值最后出现的位置统计答案；除此之外，还要保证同一种 $j$ 只有一个算进贡献中，所以只在每个值最先出现的位置加点。，形式化的：对于 $p = 1 \sim n$，令 $i$ 为最大的满足 $a_i = p$ 的位置，在 $i$ 处统计答案；令 $j$ 为最小的满足 $a_j = p$，在 $j$ 处加入 $p$ 这个值。

于是所有修改都可以写成加点和删点的过程，相当于改变一种值贡献的位置，要判断 $x$ 是否是 $y$ 第一次或最后一次出现，对每个值开一个 `std::set` 维护即可。

### Code

```cpp
inline void add (int x, int y, int id) {
    bool fl = 0, fr = 0;
    if (st[y].empty()) fl = fr = 1;
    else {
        if (x < *st[y].begin()) 
            fl = 1, qr[++totr] = {y, *st[y].begin(), 0, 0, -1};
        if (x > *st[y].rbegin()) 
            fr = 1, ql[++totl] = {y, *st[y].rbegin(), 0, 0, -1};
    }
    if (fl) {
        qr[++totr] = {y, x, 0, 0, 1};
        int z = st[y].empty() ? n + 1 : *st[y].begin();
        if (x + 1 <= z - 1)
            ql[++totl] = {y, x + 1, z - 1, id, 1};
    }
    if (fr) {
        ql[++totl] = {y, x, 0, 0, 1};
        int z = st[y].empty() ? 0 : *st[y].rbegin();
        if (z + 1 <= x - 1)
            qr[++totr] = {y, z + 1, x - 1, id, 1};
    }
    st[y].insert(x);
}

inline void del (int x, int y, int id) {
    st[y].erase(x);
    bool fl = 0, fr = 0;
    if (st[y].empty()) fl = fr = 1;
    else {
        if (x < *st[y].begin())
            fl = 1, qr[++totr] = {y, *st[y].begin(), 0, 0, 1};
        if (x > *st[y].rbegin())
            fr = 1, ql[++totl] = {y, *st[y].rbegin(), 0, 0, 1};
    }
    if (fl) {
        qr[++totr] = {y, x, 0, 0, -1};
        int z = st[y].empty() ? n + 1 : *st[y].begin();
        if (x + 1 <= z - 1)
            ql[++totl] = {y, x + 1, z - 1, id, -1};
    }
    if (fr) {
        ql[++totl] = {y, x, 0, 0, -1};
        int z = st[y].empty() ? 0 : *st[y].rbegin();
        if (z + 1 <= x - 1)
            qr[++totr] = {y, z + 1, x - 1, id, -1};
    }
}

int main() {
    n = read();
    for (int i = 1; i <= n; i++) a[i] = read(), add(i, a[i], 1);
    m = read() + 1;
    for (int i = 2; i <= m; i++) {
        int x = read(), y = read();
        del(x, a[x], i), a[x] = y, add(x, a[x], i);
    }
    cdq(1, totl, ql, [&] (const qNode u, const qNode v) -> bool { return u.x < v.x; });
    cdq(1, totr, qr, [&] (const qNode u, const qNode v) -> bool { return u.x > v.x; });
    for (int i = 2; i <= m; i++) ans[i] += ans[i - 1];
    for (int i = 1; i <= m; i++) write(ans[i]), puts("");
}
// I love WHQ!
```
