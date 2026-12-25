哎呀，好玩的题，但是出题人题解看不懂，这里给一个无脑的分块做法。

与题面不同，下文中 $f(x)=\lfloor\frac{x}{b}\rfloor$。

upd：2026.6.18 把代码重新修了一下。

# 思路分析

首先，对于每一个询问，可以将 $a\gets a\bmod b$。

证明：假设 $a>b,a=kb+v$，则 $\lfloor\frac{x+a}{b}\rfloor=\lfloor\frac{x+v}{b}\rfloor+kb$，而相邻两项的变化值一样，所以没有影响。

此时 $0\le a<b\le 500$，注意到 $a,b$ 的规模相当小，我们思考从这一点优化。

考虑分块，取块长为 $\sqrt{n}$，设 $s_{i,j,k}$ 表示前 $i$ 块中所有数加上 $k$ 后，除以 $j$ 向下取整，相等的相邻数对个数。我们可以枚举 $j,k$，对每个块分别计算（块中第一个元素特殊处理），然后再加起来。

预处理可以 $nb^2$，单次查询时，我们对两边暴力，中间用处理出来的前缀和计算，单次查询时间复杂度可以做到 $\sqrt{n}$，此时时间复杂度 $O(n(b^2+\sqrt{n}))$，瓶颈在于预处理。

此时，已经可以通过 $b\le 10$ 的测试点了。

在预处理时，每次都要枚举 $j,k$，我们不妨只枚举 $j$，先计算 $s_{i,j,0}$。然后思考当 $k$ 取和值时回对 $s_{i,j,k}$ 产生影响。

首先，若 $|f(A_i)-f(A_{i-1})|\ge 2$，无论 $k$ 取和值，数对 $(i,i-1)$ 都不会产生贡献。

若 $f(A_i)=f(A_{i-1})$，则数对 $(i,i-1)$ 会在 $s_{i,j,0}$ 中产生贡献，不过，随着 $k$ 的增长，$f(A_i+k),f(A_{i-1}+k)$ 也会相应的发生变化。

我们下文假定 $u=A_i\bmod j,v=A_{i-1}\bmod j$ 且 $u>v$。

- 当 $k<b-u$，此时 $f(A_i+k)=f(A_{i}),f(A_{i-1}+k)=f(A_{i-1})$。此时数对仍然会产生贡献。

- 当 $b-u\le k<b-v$，此时 $f(A_i+k)=f(A_{i})+1,f(A_{i-1}+k)=f(A_{i-1})$。因为 $f(A_i+k)\ne f(A_{i-1}+k)$，所以数对不会产生贡献。

- 当 $k\ge b-v$，此时 $f(A_i+k)=f(A_{i})+1,f(A_{i-1}+k)=f(A_{i-1})+1$。因为此时 $f(A_i+k)=f(A_{i-1}+k)$，数对又开始产生贡献。

当 $k\in [b-u,b-v)$ 时，这个数对相对于 $s_{i,j,0}$ 回对 $s_{i,j,k}$ 产生 $-1$ 的贡献。

另外两种情况分别是 $f(A_i)=f(A_{i-1})+1,f(A_i)+1=f(A_i-1)$，读者可自行推理。对于 $[l,r]$ 产生 $c$ 的贡献，可以用差分优化，此时预处理时间复杂度优化到 $nb$。已经可以通过本题。

值得注意的是，$s$ 数组开 `int` 会爆，但是如果开 `short` 不会，所以有两种解决措施。

1. 不记录前缀和，而是在查询时同时累加。

2. 调整块长

我懒得改了，因为虽然理论上前缀和数组开 `short` 会爆，但数据并没有把这种写法卡掉。

由于出题人把我的给 hack 了，所以重新写了一份，理论上不会爆 short 了。


::::info[Code]

```cpp
#include <iostream>
#include <cstdio>
#include <cmath>
using namespace std;
const int N = 1e5 + 10, B = 500;
int n, m, t, block, x[N], L[325], R[325], pos[N], c[505];
short s[325][505][505];
int ask(int l, int r, int b, int a) {
    int p = pos[l], q = pos[r], ans = 0;
    if (p == q) {
        for (int i = l + 1; i <= r; i++)
            if ((x[i] + a) / b == (x[i - 1] + a) / b) {
                ans++;
            }
    } else { 
    	for (int i = p + 1; i < q; i++) {
    		ans += s[i][b][a];
    		if ((x[L[i]] + a) / b == (x[L[i] - 1] + a) / b) {
                ans++;
            }
		}
        for (int i = l + 1; i <= R[p]; i++){
        	if ((x[i] + a) / b == (x[i - 1] + a) / b) {
                ans++;
            }
		}
        for (int i = L[q]; i <= r; i++){
        	if ((x[i] + a) / b == (x[i - 1] + a) / b) {
                ans++;
            }
		}  
    }
    return ans;
}
int main() {
    scanf("%d %d", &n, &m);
    block = sqrt(n), t = n / block;
    for (int i = 1; i <= n; i++) {
        scanf("%d", x + i);
    }
    for (int i = 1; i <= t; i++) {
        L[i] = R[i - 1] + 1, R[i] = i * block;
    }
    if (R[t] < n) {
        t++, L[t] = R[t - 1] + 1, R[t] = n;
    }
    for (int i = 1; i <= t; i++) {
        for (int j = L[i]; j <= R[i]; j++) {
            pos[j] = i;
        }
    }
    int u, v, l, r;
    for (int b = 1; b <= B; b++) {
        for (int p = 1; p <= t; p++) {
            for (int i = L[p] + 1; i <= R[p]; i++) {
                if (x[i] / b == x[i - 1] / b) {
                    s[p][b][0]++;
                    u = x[i] % b, v = x[i - 1] % b;
                    if (u >= v) {
                        l = b - u, r = b - v;
                        c[l]--, c[r]++;
                    } else {
                        l = b - v, r = b - u;
                        c[l]--, c[r]++;
                    }
                } else if (x[i] / b == x[i - 1] / b + 1) {
                    u = x[i] % b, v = x[i - 1] % b;
                    l = b - v, r = b - u;
                    if (l < r) {
                        c[l]++, c[r]--;
                    }
                } else if (x[i] / b + 1 == x[i - 1] / b) {
                    u = x[i] % b, v = x[i - 1] % b;
                    l = b - u, r = b - v;
                    if (l < r) {
                        c[l]++, c[r]--;
                    }
                }
            }
            for (int i = 1; i <= b; i++) {
                c[i] += c[i - 1];
				s[p][b][i] = s[p][b][0] + c[i];
            }
            for (int i = 0; i <= b; i++) {
                c[i] = 0;
            }
        }
    }
    int last = 0;
    while (m--) {
        int l, r, a, b;
        scanf("%d %d %d %d", &l, &r, &a, &b);
        l ^= last, r ^= last, a ^= last, b ^= last;
        a %= b, last = ask(l, r, b, a);
        printf("%d\n", last);
    }
    return 0;
}

```


::::


如有错误，请指出。
