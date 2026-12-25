套路的最大流等于最小割，$k$ 很小考虑状压，设 $f_{i,S}$ 表示处理到 $i$ 点，记录往前 $k$ 个点和源点在一侧还是和汇点在一侧前缀最小权值是多少。转移枚举当前点是否和源点在一侧，如果是则不产生新的割边，代价为 $0$，否则枚举前面 $k$ 个点代价累加所有从 $S$ 中的点连向 $i$ 的边的容量即可。一个细节是必须保证 $1\in S,n\in T$。答案就是 $\min f_{n,*}$。时间复杂度 $O(nk2^k)$ 可以通过该题。

```cpp line-numbers
namespace lowspeed_song {

mt19937_64 mt(time(0));

inline void init() {
}

int mp[80010][10], f[80010][128];

inline void chkmin(int &x, int v) { if (x > v) x = v; }

inline void sol([[maybe_unused]]int __testcase_id, [[maybe_unused]]int __testcase_sum) {
    int n, m, k; cin >> n >> m >> k;
    while (m--) {
        int a, b, c; cin >> a >> b >> c;
        if (a != b) mp[b][b - a] += c;
    } memset(f, 0x3f, sizeof f), f[0][0] = 0;
    for (int i = 1; i <= n; ++i) for (int j = 0; j < (1 << k); ++j) {
        if (i != n) chkmin(f[i][(j << 1) & ((1 << k) - 1)], f[i - 1][j]);
        if (i != 1) {
            int cst = 0;
            for (int o = 0; o < k; ++o)
                if (~j >> o & 1) cst += mp[i][o + 1];
            chkmin(f[i][(j << 1 | 1) & ((1 << k) - 1)], f[i - 1][j] + cst);
        }
    } cout << *min_element(f[n], f[n] + (1 << k)) << '\n';
}

} // namespace lowspeed_song
```
