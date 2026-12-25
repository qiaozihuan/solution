> 给定长为 $n$ 的序列 $a_i$，$a_i=-1$ 表示空位。在空位中填入若干整数，使得 $a_1\sim a_n$ 是某根有根树的 DFS 深度序列，求方案数。
>
> $n \le 10^6$，1 秒，512 MB。

不难发现 $a_i$ 的合法条件是 $a_1=0$ 且 $\forall i\in [2,i], 1 \le a_i \le a_{i-1}+1$。

DP 是简单的，设 $f_{i,j}$ 表示仅考虑 $a_1\sim a_i$ 且 $a_i=j$ 的方案数，转移
$$
f_{i,j}=\sum_{j \le k+1}f_{i-1,k}
$$
由 $[k \ge j-1]=[k \ge j]+[k=j-1]$ 我们有
$$
f_{i,j}=f_{i,j+1}+f_{i-1,j-1}
$$
转 $(i,j)$ 二维平面分析。不妨设 $a_n\ne -1$，问题转化为，从 $(1,0)$ 开始由 $(x,y) \to (x,y-1)$ 或 $(x,y)\to (x+1,y+1)$ 走到 $(n,a_n)$ 的方案数。要求 $y \ge 1$ 恒成立。

坐标变换 $(x,y) \to (x,x-y)$。行动变为 $(x,y) \to (x,y+1)$ 和 $(x,y) \to (x+1,y)$，限制 $x-y \ge 1$ 下从 $(2,1)$ 走到 $(n,n-a_n)$。

将终点关于 $y=x$ 对称到 $(n-a_n,n)$。由单线反射容斥，答案就是
$$
\boxed{\binom{2n-a_n-3}{n-2}-\binom{2n-a_n-3}{n-1}}
$$
对于一般情况，判掉无解并计算将 $-1$ 段的贡献相乘即可，推导同理。若 $a_n=-1$ 只要枚举 $a_n$ 取值。注意特判 $a_1=0,a_2=1$。

复杂度 $O(n)$。

```cpp
const int N = 2e6 + 5;
int n, a[N];
comb<mint, N+5> C(N);

void _main() {
    cin >> n;
    for (int i = 1; i <= n; i++) cin >> a[i];
    if (a[1] != -1 && a[1] != 0) return cout << 0, void();
    a[1] = 0;
    if (n == 1) return cout << 1, void();
    if (a[2] != -1 && a[2] != 1) return cout << 0, void();
    a[2] = 1;
    for (int i = 3; i <= n; i++) 
        if (a[i-1] != -1 && a[i] != -1 && a[i] > a[i-1] + 1) return cout << 0, void();
    mint res = 1;
    for (int l = 2, r; l <= n; l = r) {
        for (r = l+1; r <= n && a[r] == -1; ) ++r;
        int m = r-l+1;
        // (1, a[l]) -> (m, a[r])
        // (2, 1-a[l]) -> (m, m-a[r]) => (m-a[r], m)
        if (r <= n) {
            res *= C(2*m-3-a[r]+a[l], m-2) - C(2*m-3-a[r]+a[l], m-a[r]-2);
            continue;
        }
        if (l == n) break;
        mint sum = 0; --m;
        for (int i = 1; i <= n; i++) 
            sum += C(2*m-3-i+a[l], m-2) - C(2*m-3-i+a[l], m-i-2);
        res *= sum;
    }
    cout << res;
} 
```
