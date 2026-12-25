不太赞成将此题做法归为 dp。实际上只是在**贪心**的过程中记录辅助信息。

首先显然二分答案，转成求达成某时间，最少点燃的点数。

考虑从下往上，对子树贪心。考虑合并子树时的事件：某子树内点燃的点可以跨过根影响到另一子树。因此，记子树内未被影响到的，距离根最远的点；子树内已经点燃的，距离根最近的点。

- 当合并时，若最近的点燃点可以影响到最远的未被影响的点，则这个点被影响了。
- 若没有点能影响到根，而根需要被影响，则用 $0$ 更新未被影响的最远点。
- 若此时还有点距离根达到 $mid$，则根必须点燃，计数器增加。

注意最后要特判根。

时间复杂度 $\mathcal O(n\log n)$。直接用 vector 遍历易被卡常。这种简单的 dfs 可以预处理后直接用 dfs 序循环处理，最慢点约 200ms。

[AC record](https://www.luogu.com.cn/record/217878532)

```cpp
int n, m, cnt, t, stp, d[MAXN], f[MAXN], g[MAXN], to[MAXN], pa[MAXN];
vector <int> lnk[MAXN];

il void add(const int &x, const int &y) {
    lnk[x].eb(y); lnk[y].eb(x);
}

il void init(int x, int p) {
    to[++stp] = x; pa[x] = p;
    for (auto v : lnk[x]) if (v ^ p) init(v, x);
}

il void dfs() {
    rep1(i, 1, n) f[i] = -inf, g[i] = inf;
    rep2(i, n, 1) {
        int x = to[i];
        if (f[x] + g[x] <= t) f[x] = -inf;
        if (g[x] > t && d[x]) gmax(f[x], 0);
        if (f[x] == t) f[x] = -inf, g[x] = 0, ++cnt;
        gmax(f[pa[x]], f[x] + 1); gmin(g[pa[x]], g[x] + 1);
    }
}

int main() {
    read(n, m); rer(i, 1, n, d);
    rep1(i, 2, n) add(read(), read());
    init(1, 0); int l = 0, r = n;
    while (l ^ r) {
        int mid = l + r >> 1;
        if (cnt = 0, t = mid, dfs(), (cnt + (f[1] >= 0)) <= m) r = mid;
        else l = mid + 1;
    } printf("%d", l);
    return 0;
}
```
