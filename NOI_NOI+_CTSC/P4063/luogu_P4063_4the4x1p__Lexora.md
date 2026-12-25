一眼计数 dp。

考虑状态怎么设，发现每个数的填法被一个区间限制住，故考虑将这个区间放入状态。

设 $\operatorname{f}_{i,L,R,x}$ 表示从前往后考虑到第 $i$ 个数，前 $i-1$ 个数限制第 $i$ 个数的值在 $[L,R]$，且第 $i$ 个数填了 $x\,(L \le x \le R)$ 的方案数。

令 $M=\max_{i=1}^n r_i$，则 $\Omicron(nM^4)$ 的转移是简单的，每次枚举第 $i$ 位填的数 $y$，讨论 $x$ 与 $y$ 的大小关系更新上下界即可。特别地，当 $y=x/L/R$ 时，限制区间固定为 $[y,y]$，也即整个后缀均为 $y$。

::::success[$\Omicron(nM^4)$]
```cpp
#include <bits/stdc++.h>

using namespace std;
using i64 = long long;

const int N = 60, M = 160, P = 998244353;

int n, B, r[60], f[2][M][M][M];

void add(int &x, int y) { if ((x += y) >= P) x -= P; }

int main() {
    ios::sync_with_stdio(false);
    cin.tie(nullptr);
    cin >> n;
    for (int i = 1; i <= n; i++) cin >> r[i], B = max(B, r[i]);
    for (int a = 1; a <= r[1]; a++) {
        for (int b = 1; b <= r[2]; b++) {
            if (a == b) f[0][a][a][a]++;
            else if (a < b) f[0][a][B + 1][b]++;
            else f[0][0][a][b]++;
        }
    }
    for (int i = 2, o = 0; i < n; i++, o ^= 1) {
        for (int L = 0; L <= B + 1; L++) {
            for (int R = L; R <= B + 1; R++) {
                for (int x = L; x <= R; x++) f[o ^ 1][L][R][x] = 0;
            }
        }
        for (int L = 0; L <= B + 1; L++) {
            for (int R = L; R <= B + 1; R++) {
                for (int x = L; x <= R; x++) {
                    int v = f[o][L][R][x];
                    if (!v) continue;
                    for (int y = max(L, 1); y <= min(R, r[i + 1]); y++) {
                        if (y == x || y == L || y == R) add(f[o ^ 1][y][y][y], v);
                        else if (y > x) add(f[o ^ 1][x][R][y], v);
                        else if (y < x) add(f[o ^ 1][L][x][y], v);
                    }
                }
            }
        }
    }
    int ans = 0;
    for (int L = 0; L <= B + 1; L++) {
        for (int R = L; R <= B + 1; R++) {
            for (int x = 1; x <= B; x++) add(ans, f[n & 1][L][R][x]);
        }
    }
    cout << ans << "\n";
    return 0;
}
```
::::

考虑如何优化至 $\Omicron(nM^3)$，以 $\operatorname{f}_{i,L,R,x} \to \operatorname{f}_{i+1,x,R,y}$ 为例，你发现 $L$ 很没用，于是我们可以直接把 $\operatorname{f}_{i,*,R,x}$ 全部求和，然后不用枚举 $L$，枚举 $y$ 将所求的和贡献即可。

::::success[$\Omicron(nM^3)$]
```cpp
#include <bits/stdc++.h>

using namespace std;
using i64 = long long;

const int N = 60, M = 160, P = 998244353;

int n, B, r[60], f[2][M][M][M];

void add(int &x, int y) { if ((x += y) >= P) x -= P; }

int main() {
    ios::sync_with_stdio(false);
    cin.tie(nullptr);
    cin >> n;
    for (int i = 1; i <= n; i++) cin >> r[i], B = max(B, r[i]);
    for (int a = 1; a <= r[1]; a++) {
        for (int b = 1; b <= r[2]; b++) {
            if (a == b) f[0][a][a][a]++;
            else if (a < b) f[0][a][B + 1][b]++;
            else f[0][0][a][b]++;
        }
    }
    for (int i = 2, o = 0; i < n; i++, o ^= 1) {
        for (int L = 0; L <= B + 1; L++) {
            for (int R = L; R <= B + 1; R++) {
                for (int x = L; x <= R; x++) f[o ^ 1][L][R][x] = 0;
            }
        }
        for (int R = 0; R <= B + 1; R++) {
            for (int x = 0; x <= R; x++) {
                int s = 0;
                for (int L = 0; L < x; L++) add(s, f[o][L][R][x]);
                if (!s) continue;
                for (int y = x + 1; y <= min(R - 1, r[i + 1]); y++) add(f[o ^ 1][x][R][y], s);
            }
        }
        for (int L = 0; L <= B + 1; L++) {
            for (int x = L; x <= B + 1; x++) {
                int s = 0;
                for (int R = x + 1; R <= B + 1; R++) add(s, f[o][L][R][x]);
                if (!s) continue;
                for (int y = L + 1; y <= min(r[i + 1], x - 1); y++) add(f[o ^ 1][L][x][y], s);
            }
        }
        for (int L = 0; L <= B + 1; L++) {
            for (int R = L; R <= B + 1; R++) {
                for (int x = L; x <= R; x++) {
                    int v = f[o][L][R][x];
                    if (!v) continue;
                    int lo = max(L, 1), hi = min(R, r[i + 1]);
                    if (L == R && R == x) {
                        if (lo <= x && x <= hi) add(f[o ^ 1][x][x][x], v);
                    } else {
                        if (lo <= x && x <= hi) add(f[o ^ 1][x][x][x], v);
                        if (lo <= L && L <= hi) add(f[o ^ 1][L][L][L], v);
                        if (lo <= R && R <= hi) add(f[o ^ 1][R][R][R], v);
                    }
                }
            }
        }
	}
	int ans = 0;
	for (int L = 0; L <= B + 1; L++) {
		for (int R = L; R <= B + 1; R++) {
			for (int x = 1; x <= B; x++) add(ans, f[n & 1][L][R][x]);
		}
	}
	cout << ans << "\n";
    return 0;
}
```
::::

这个数量级在 $\operatorname{O2}$ 下可接受，但是我们不满足于此，考虑用后缀 dp 优化至 $\Omicron(nM^2)$。令 $\operatorname{f}_{i,L,R}$ 表示填写 $A_i \sim A_n$ 的方案数：后续取值限制在 $[L,R]$，两个端点都出现过（或为哨兵），区间内部的数尚未出现，上一个数为某个端点。

选择内部值 $x$ 后，后续只能全部位于 $[L,x]$ 或全部位于 $[x,R]$。此时 $x$ 成为子问题的端点；在上述限制下，最后选的是哪个端点不影响后续方案，因此无需单独记录 $x$。两个分支的交集是“后面全填 $x$”，若该方案合法，应减去一次。

::::info[对于倒着 dp 可能有疑惑的点]
反向 dp 可以类似地理解为**记忆化搜索**，表示从当前状态出发，有多少种合法的**后缀**，并且更容易处理重复的情况。

正向 dp 则是计算有多少种**前缀**到达这个状态，区间约束与反向 dp 是相同的，但此时左右分支对完整方案存在重复计数，是处理的难点，故不采取这种方法。
::::

容易推出转移：
$$
\operatorname{f}_{i,L,R}=[1 \le L \le s_i] + [1 \le R \le s_i] + \sum_{x=L+1}^{\min(R-1,r_i)} (\operatorname{f}_{i+1,L,x}+\operatorname{f}_{i+1,x,R}-[1 \le x \le s_i])
$$
其中 $s_i=\min_{j=i}^n A_j$，对转移中的求和使用行、列前缀和，即可将复杂度优化至 $\Omicron(nM^2)$。

::::success[$\Omicron(nM^2)$]
```cpp
#include <bits/stdc++.h>

using namespace std;
using i64 = long long;

const int N = 60, M = 160, P = 998244353;

int n, B, r[N], s[N], f[2][M][M], g[M][M], h[M][M];
void add(int &x, int y) { if ((x += y) >= P) x -= P; }

int main() {
    ios::sync_with_stdio(false);
    cin.tie(nullptr);
    cin >> n;
    for (int i = 1; i <= n; i++) cin >> r[i], B = max(B, r[i]);
    for (int L = 0; L <= B + 1; L++) {
        for (int R = L; R <= B + 1; R++) f[n + 1 & 1][L][R] = 1;
    }
    for (int L = 0; L <= B + 1; L++) {
        for (int R = L; R <= B + 1; R++) g[L][R] = ((R ? g[L][R - 1] : 0) + f[n + 1 & 1][L][R]) % P;
    }
    for (int R = 0; R <= B + 1; R++) {
        for (int L = 0; L <= R; L++) h[R][L] = ((L ? h[R][L - 1] : 0) + f[n + 1 & 1][L][R]) % P;
    }
    s[n + 1] = 200;
    for (int i = n, o = n & 1; i >= 1; i--, o ^= 1) {
        s[i] = min(s[i + 1], r[i]);
        for (int L = 0; L <= B + 1; L++) {
            for (int R = L; R <= B + 1; R++) f[o][L][R] = 0;
        }
        for (int L = 0; L <= B + 1; L++) {
            for (int R = L; R <= B + 1; R++) {
                f[o][L][R] = (1 <= L && L <= s[i]) + (1 <= R && R <= s[i]);
                int t = min(R - 1, r[i]);
                if (L < t) add(f[o][L][R], (g[L][t] - g[L][L] + P) % P), add(f[o][L][R], (h[R][t] - h[R][L] + P) % P);
                add(f[o][L][R], P - max(0, min(t, s[i]) - L));
            }
        }
        for (int L = 0; L <= B + 1; L++) {
            for (int R = L; R <= B + 1; R++) g[L][R] = ((R ? g[L][R - 1] : 0) + f[o][L][R]) % P;
        }
        for (int R = 0; R <= B + 1; R++) {
            for (int L = 0; L <= R; L++) h[R][L] = ((L ? h[R][L - 1] : 0) + f[o][L][R]) % P;
        }
    }
    cout << f[1][0][B + 1] << "\n";
    return 0;
}
```
::::
