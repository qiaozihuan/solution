[题目传送门](https://www.luogu.com.cn/problem/P3564)

## 分析
把 $\texttt{p}$ 视为 $1$，$\texttt{j}$ 视为 $-1$，做前缀和记为 $s$，则一个区间 $[l, r]$ 符合要求当且仅当 $s_{l - 1}$ 为 $s[l, r]$ 的最小值且 $s_r$ 为 $s[l, r]$ 的最大值。也就是求一个最长的区间，使得左端点是区间最小值，右端点为区间最大值，答案即为这个区间的长度减 $1$。

首先容易发现任意两个合法极大区间不交。包含的情况过于平凡，略去。设两个区间 $[a, b], [c, d](a < c < b < d)$ 都是合法极大区间，则 $s_a = \min s[a, b], s_c = \min s[c, d]$。注意到 $a < c < b$，所以 $s_a \leq s_c = \min s[c,d]$，即 $s_a = \min s[a, d]$。最大值也同理。所以 $[a, d]$ 也是合法区间，与 $[a, c]$ 和 $[b,d]$ 的极大性矛盾。

注意到单独一个点也是合法区间，所以我们枚举左端点 $l$，求出最大的 $r$ 使得 $[l, r]$ 为合法区间。求完之后 $l \leftarrow r + 1$（虽然不这样时间复杂度也是对的~~而且也不用上面那个证明写得一坨的性质了~~）。

有了 $l$ 之后，根据区间中所有数 $\ge l$ 我们可以知道 $r$ 的范围。设 $v_i$ 为 $i$ 右边第一个比 $i$ 小的数的位置，则 $r \in [l, v_l - 1]$。接下来根据贪心的原则，我们选择 $[l, v_l - 1]$ 之内的最后一个最大值的位置作为 $r$。设这个位置是 $t$，则若 $r \in [l, t)$，则将 $r$ 放在 $t$ 仍然合法且会更优。若 $r \in (t, v_l - 1]$，则易得 $[l, r]$ 不是合法区间。所以 $r = t$ 即为当前 $l$ 的答案。

然后求 $v_i$ 使用单调栈，区间最大值位置使用 ST 表维护，时间复杂度 $\mathcal{O}(n \log n)$。

最后只需要把所有枚举到的 $l$ 的 $r - l$ 取 $\max$ 即为所求。

注意到由于空间限制很小，ST 表里面同时存区间最大值及其位置会爆空间。我们只存区间最大值位置即可。

## 代码
```cpp
#include <iostream>
using namespace std;
int n;
int s[1000005];
string str;
int stk[1000005], sz;
int lg2[1000005];
int v[1000005];
int mx[21][1000005];
int Max(int x, int y) { return (s[x] < s[y] ? y : (s[x] > s[y] ? x : max(x, y))); }
int Query(int l, int r) {
    int k = lg2[r - l + 1];
    return Max(mx[k][l], mx[k][r - (1 << k) + 1]);
}
int main() {
    cin >> n;
    cin >> str;
    str = ' ' + str;
    for (int i = 1; i <= n; i++) s[i] = s[i - 1] + (str[i] == 'p' ? 1 : -1);
    for (int i = 0; i <= n; i++) {
        while (sz && s[stk[sz]] > s[i]) v[stk[sz--]] = i;
        stk[++sz] = i;
        mx[0][i] = i;
    }
    for (int i = 1; i <= 20; i++) {
        for (int j = 0; j + (1 << i) - 1 <= n; j++) 
            mx[i][j] = Max(mx[i - 1][j], mx[i - 1][j + (1 << (i - 1))]);
    }
    for (int i = 1; i <= sz; i++) v[stk[i]] = n + 1;
    lg2[0] = -1;
    for (int i = 1; i <= n; i++) lg2[i] = lg2[i - 1] + ((i & (i - 1)) == 0);
    int ans = 0;
    for (int i = 0; i <= n; ) {
        int t = Query(i, v[i] - 1);
        ans = max(ans, t - i);
        i = t + 1;
    }
    cout << ans << "\n";
    return 0;
}
```

线段树维护区间最大值位置可能会更快，因为查询次数不一定跑满，而 ST 表是满的。我比较懒，并没有实现，所以只是猜测。但是实际上也可以卡满。
