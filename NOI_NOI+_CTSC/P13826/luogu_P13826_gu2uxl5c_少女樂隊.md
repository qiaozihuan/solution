第一道 Ynoi 分块。写个题解记录一下思路。



有个小难点是注意到数据范围：$m^2 \geq n$ 以及 $x,y \leq n$。



我们套路的对 $x$ 扫描线，即在 $y$ 维度上维护：



对于长度为 $n$ 的序列，维护以下操作：

- $n \times 2$ 次，每次将区间 $[l,r]$ 加 $1$ 或者减 $1$。

- $n$ 次，每次对整个序列统计贡献，即分别统计序列中等于 $m,2m,3m,\ldots$ 的数的个数。



令 $tmp_i$ 表示当前序列中，等于 $i\times m$ 的元素的数量。我们只需要维护这个 $tmp$。在修改的时候在 $tmp$ 上增删贡献，每次让 $ans$ 从 $tmp$ 中累加答案。



考虑对序列进行分块，块长取 $\sqrt{n}$。对于每个块，维护：

- 计数数组 $cnt[b][k]$ 表示 $k$ 这个值在块 $b$ 中出现的次数。
- $lzy[b]$ 表示块 $b$ 被整体修改时的懒标记。
- $val[i]$ 表示实际位置 $i$ 在散块修改的值。



在我们想结算一个块对于值 $i \times m$ 的贡献的时候，就是查看 $cnt[b][i\times m - lzy[i]]$ 就可以了。因为一个位置上的真实值是 $lzy[i] + val[i]$，而 $cnt$ 实际上是散块修改计数器。



当出现一个操作 $[l,r,x]$ 的时候，维护 $tmp$ 数组：

重构散块。先清除散块的贡献、重置计数数组，随后对散块的 $val$ 进行修改，最后重新统计计数数组。

对于整块，清除贡献，更新懒标记，计算贡献即可。



但是这样做有个问题，就是每次删除贡献和统计贡献的代价太大了。每次要增删贡献统计 $\frac{n}{m}$ 个数，复杂度可以认为是 $O(\sqrt{n})$ 的，然后每次修改至多需要在 $\sqrt{n}$ 个位置进行贡献的增删，那么每次修改的复杂度就是 $O(n)$，总复杂度变为 $O(n^2)$，不可接受。



所以怎么办呢？我们发现，其实每次统计的时候，有很多 $i \times m$ 是不贡献的，尝试维护区间中，真实值的范围（也就是真实值的最大值、最小值），然后我们每次只对在真实值范围中的 $i \times m$ 统计贡献。



为什么这样做是对的呢？这是因为，令最大值和最小值的差值为 $d$，每次操作，$d$ 最多增加 $1$，$n$ 次操作，$d$ 最多为 $n$。每次需要统计的贡献数量为 $\frac{d}{m}$，那么当 $d$ 从 $1$ 取到 $n$ 的过程中，贡献数量最多为 $\sqrt{n}$，贡献数量的和 $1+2+\ldots+\sqrt{n}=n$，即每个块的操作次数之和为 $O(n)$，共有 $\sqrt{n}$ 个块，总复杂度为 $O(n\sqrt{n})$ 可以接受。



这道题需要卡常，这里给一份能波动通过的代码，块长取得是 $B=550$。



::::success[代码及注释]
```cpp
const int N = 3e5 + 10, B = 600, inf = 0x3f3f3f3f;
int n, m;
int blg[N];
int val[N];
int lzy[N];
int mx[N], mn[N];
ll ans[N], tmp[N];
short cnt[N / B + 10][N];

struct cute {
    int l, r, v;
};
vector<cute> ev[N]; 

void init() {
    For (i, 1, n) blg[i] = (i - 1) / B + 1;
    For (i, 1, blg[n]) cnt[i][0] = min(B, n - (i - 1) * B);
}

void del(int x) { // 需要更新，删除旧贡献
    int tmn = mn[x] + lzy[x], tmx = mx[x] + lzy[x];
    for (int i = (tmx / m) * m; i >= tmn; i -= m)
        tmp[i / m] -= cnt[x][i - lzy[x] - mn[x]]; 
}

void add(int x) { // 在更新完之后重新统计贡献
    int tmn = mn[x] + lzy[x], tmx = mx[x] + lzy[x];
    for (int i = (tmx / m) * m; i >= tmn; i -= m)
        tmp[i / m] += cnt[x][i - lzy[x] - mn[x]];
}

void del0(int x) { // 散块重建前清空计数器
    int l = (x - 1) * B + 1, r = min(n, B * x);
    For (i, l, r) cnt[x][val[i] - mn[x]] -- ;
}

void rebuild(int x) { // 重建散块
    mn[x] = inf, mx[x] = -inf;
    int l = (x - 1) * B + 1, r = min(n, B * x);
    For (i, l, r) {
        mn[x] = min(mn[x], val[i]);
        mx[x] = max(mx[x], val[i]);
    }
    For (i, l, r) cnt[x][val[i] - mn[x]] ++ ;
    // 这里实现的时候整体平移了一个 mn[x]
}

void upd(int l, int r, int v) {
    int bl = blg[l], br = blg[r];
    if (bl == br) { // 在同一个块内
        del(bl), del0(bl);
        For (i, l, r) val[i] += v;
        rebuild(bl), add(bl);
        return ;
    }
    // 更新左边的散块
    del(bl), del0(bl);
    For (i, l, min(n, B * bl)) val[i] += v;
    rebuild(bl), add(bl);
    // 更新右边的散块
    del(br), del0(br);
    For (i, (br - 1) * B + 1, r) val[i] += v;
    rebuild(br), add(br);
    // 更新中间的整块
    For (i, bl + 1, br - 1) { del(i); lzy[i] += v; add(i); }
}
int main() {
    ios::sync_with_stdio(0);
    cin.tie(0), cout.tie(0);
    cin >> n >> m;
    For (i, 1, n) {
        int x1, y1, x2, y2;
        cin >> x1 >> x2 >> y1 >> y2;
        ev[x1].eb((cute){y1, y2 - 1, 1});
        ev[x2].eb((cute){y1, y2 - 1, -1});
    }
    init();
    For (i, 1, n) {
        for (auto [l, r, v] : ev[i]) upd(l, r, v);
        for (int j = 1; j <= n / m; ++ j) ans[j] += tmp[j]; // 每次从 tmp 中统计贡献
    }
    for (int i = 1; i <= n / m; ++ i) cout << ans[i] << '\n';
    return 0;
}
```
::::
