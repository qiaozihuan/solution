## 分析

每个下标有限制 $1 \le a_i \le b_i$。

容斥。定义状态 $g(x)$ 为钦定有 $x$ 个不下降的位置的方案数。

那么对于 $k$ 的答案就是 $\sum\limits_{x\ge n-k}^{}(-1)^{x-(n-k)}\binom{x}{n-k}g(x)$。

根据钦定的位置，可以把序列分成若干个区间 $[l_i,r_i]$。

考虑对一个区间计数，重编号为 $1\sim k$。因为 $a_i \le a_{i+1}$，所以 $i+1$ 的上界实际上是 $\min\limits_{j\ge  i}^{} b_j$。设这个后缀 $\min$ 数组为 $c_{1\sim k}$。

定义状态函数 $f(l,r)$ 为钦定区间 $[l,r]$ 是不下降的方案数。枚举 $r$，得到数组 $c_{1\sim r}$。有 $f(l,r) = \sum\limits_{k=l+1}^{r+1}(-1)^{k-l-1}f(k,r)\binom{c_l}{k-l}$。这个是简单的，因为在只考虑 $a_{l}$ 时会出现 $a_{l}> a_{l+1}$ 的情况；在只考虑 $a_l > a_{l+1}$ 时会出现 $a_{l}>a_{l+1}>a_{l+2}$ 的情况……

再维护 $dp_i(x)$ 为考虑完 $[1,i]$，一共有 $x$ 个位置钦定不下降的方案数。有 $dp_{i}(x) = \sum\limits_{j<i}^{}dp_{j}(x - (i-j-1))f(j+1,i)$。

最后 $g(x) = dp_n(x)$。时间复杂度 $O(\sum n^3)$。



## 代码

```cpp
const int N = 505, mod = 998244353;
int n, m, V;
int b[N], c[N];
int f[N][N], dp[N][N];
int Inv[N];
int C[N][N];

il void add(int &x, int y){ x = (x + y % mod + mod) % mod; }
il void mul(int &x, int y){ x = (x * y % mod + mod) % mod; }

il void solve(){ 
    n = rd, m = rd, V = rd;
    U(i, 1, n) b[i] = V;
    {
        C[0][0] = 1;
        U(i, 1, n + 1){
            C[i][0] = 1;
            U(j, 1, i){
                C[i][j] = C[i - 1][j];
                if(j) add(C[i][j], C[i - 1][j - 1]);
            }
        }
        Inv[0] = 1;
        U(i, 1, n + 1) Inv[i] = qmi(i, mod - 2, mod);
        U(l, 0, n + 1) U(r, 0, n + 1) f[l][r] = dp[l][r] = 0;
    }
    U(i, 1, m){
        int x = rd, y = rd;
        b[x] = min(b[x], y);
    }
    U(r, 1, n){
        c[r] = b[r];
        D(l, r - 1, 1) c[l] = min(c[l + 1], b[l]);
        f[r + 1][r] = 1;
        D(l, r, 1){
            if(l == r){
                f[l][r] = c[l] % mod;
                continue;
            }
            int C = 1, x = c[l], y = 1;
            U(k, l + 1, r + 1){
                int w = (((k - l - 1) & 1) ? mod - 1 : 1);
                mul(C, x), --x;
                mul(C, Inv[y]), ++y;
                if(k - l > c[l]) break;
                add(f[l][r], w * C % mod * f[k][r]);
            }
        }
    }
    dp[0][0] = 1;
    U(i, 1, n) U(x, 0, n) U(j, 0, i - 1){
        if(x - (i - j - 1) >= 0){
            add(dp[i][x], dp[j][x - (i - j - 1)] * f[j + 1][i]);
        }
    }
    U(k, 1, n){
        int res = 0;
        U(x, n - k, n){
            int w = (((x - (n - k)) & 1) ? mod - 1 : 1);
            add(res, w * C[x][n - k] % mod * dp[n][x]);
        }
        cout << res << " ";
    }
    puts("");
	return ;
}
```
