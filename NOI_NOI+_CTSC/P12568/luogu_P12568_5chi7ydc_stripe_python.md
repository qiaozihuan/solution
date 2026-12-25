> 给出一个长为 $n$ 的序列 $a_i$。一次操作选择一个区间 $[l,r]$ 和任意整数 $x$，令 $\forall i \in [l,r], a_i \gets a_i+x$。求使得 $a_i$ 中元素两两不同的最小操作次数。
>
> $n \le 2 \times 10^5$，2 秒，256 MB。

首先，由于 $x$ 可以选的充分大，我们一定可以让一个区间在操作后与外部不同。贪心地，我们将数组分为若干极长段，使得段内没有重复元素，然后用操作将每段分开。

记段数为 $c$。若 $c$ 为偶数 $2k$，此时 $k$ 次操作产生 $2k$ 个分隔，所以操作够用，直接输出 $k$ 即可。

若 $c$ 为奇数 $2k+1$，此时我们如果再用 $k$ 次操作，序列就不能被完全覆盖。具体来说，极长的前后缀不会被覆盖。因此，能在 $k$ 次操作内解决问题的充要条件为：可以找到合法前缀 $[1,l]$ 和后缀 $[r,n]$，满足：

- $[1,l] \cup [r,n]$ 内元素两两不同；
- 中间剩余部分 $(l,r)$ 的分段数 $\le k-2$。

若无法找到就必须多花一次操作处理前后缀，答案变为 $k+1$。

接下来解决这个问题。我们先预处理 $f_i$ 表示以 $i$ 为起点的合法段，最多能延伸到哪里。形式化地，$f_i$ 为 $i$ 之后第一个出现重复元素的位置。

通过不断令 $i \gets f_i$ 向后跳，我们可以求出覆盖 $[l,r]$ 所需的段数 $f(l,r)$。可以对 $f$ 做倍增优化。

接下来我们可以用双指针来维护 $l,r$。列出 $l,r$ 满足的条件：

- $[1,l]$ 内元素两两不同；
- $[r,n]$ 内元素两两不同；
- $[1,l], [r,n]$ 中元素无交集；
- $f(l+1,r-1) \le k-2$。

对前两个约束，可以直接得到 $l_{\max}$ 和 $r_{\min}$。第三个约束可以通过记录 $[1,l]$ 中所有元素最后出现位置的最大值来解决。通过这些范围取交集得到 $r$ 以后，直接判定 $f(l+1,r-1)$ 即可。

复杂度 $O(n \log n)$。

```cpp line-numbers
const int N = 2e5 + 5;

int n, m, a[N], d[N], nxt[N], pos[N], last[N], f[20][N];

int check(int l, int r) {
    if (l > r) return 0; 
    int res = 1;
    for (int i = lg(n + 1); i >= 0; i--) {
        if (f[i][l] <= r) l = f[i][l], res += 1 << i;
    }
    return res;
}

void _main() {
    cin >> n;
    for (int i = 1; i <= n; i++) cin >> a[i], d[i] = a[i];
    sort(d + 1, d + n + 1), m = unique(d + 1, d + n + 1) - d - 1;
    for (int i = 1; i <= n; i++) a[i] = lower_bound(d + 1, d + m + 1, a[i]) - d;
    bitset<N> S;
    int cnt = 1;
    for (int i = 1; i <= n; i++) {
        if (S.test(a[i])) cnt++, S.reset();
        S.set(a[i]);
    }
    if (cnt == 1) return cout << 0, void();
    if (cnt % 2 == 0) return cout << cnt / 2, void();
    int k = (cnt - 1) / 2;
    if (a[1] == a[n]) return cout << k + 1, void();
    nxt[n + 1] = n + 1;
    for (int i = n; i >= 1; i--) {
        nxt[i] = nxt[i + 1];
        if (pos[a[i]]) nxt[i] = min(nxt[i], pos[a[i]]);
        pos[a[i]] = i;
    }
    copy(nxt + 1, nxt + n + 2, f[0] + 1);
    for (int i = 1; (1 << i) <= n + 1; i++) {
        for (int j = 1; j <= n + 1; j++) f[i][j] = f[i - 1][f[i - 1][j]];
    }
    bitset<N> pre, suf;
    int pmax = n, smin = 1;
    for (int i = 1; i <= n; i++) {
        if (pre.test(a[i])) {pmax = i - 1; break;}
        pre[a[i]] = 1;
    }
    for (int i = n; i >= 1; i--) {
        if (suf.test(a[i])) {smin = i + 1; break;}
        suf[a[i]] = 1;
    }
    pre.reset();
    for (int i = 1; i <= n; i++) last[a[i]] = i;
    int to = 1;
    for (int i = 1; i <= pmax; i++) {
        pre[a[i]] = 1, to = max(to, last[a[i]] + 1);
        int r = max({smin, i, to});
        if (check(i + 1, r - 1) <= cnt - 2) return cout << k, void(); 
    } cout << k + 1;
} 
```
