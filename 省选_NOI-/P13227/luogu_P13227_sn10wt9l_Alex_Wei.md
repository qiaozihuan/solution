### [P13227 [GCJ 2015 #2] Drum Decorator](https://www.luogu.com.cn/problem/P13227)

首先考虑刻画合法装饰方式。

通过打表找规律或简单分析可知：

- 如果一个位置填入 $4$，则所有相邻位置都要填入 $4$，导致所有位置都要填入 $4$。但上下边界的 $4$ 不合法。所以每个位置只会填入 $1, 2$ 或 $3$。
- 如果一个位置填入 $3$，考虑这个连通块的上边界，一定是水平的。如果相邻两列的上边界高度不同，则较高的位置只和最多两个 $3$ 连通，不合法。同理可证下边界是水平的。于是每个 $3$ 的连通块一定恰好占据两行。
- $2$ 的连通块会形成环状结构。

用相邻的两个 $1$ 覆盖一些位置（但不能和其它的 $1$ 连通），使得剩下的位置形成若干个环。根据总度数的限制容易证明只有以下四种情况：

```
222222

222211
211222

221221
221221

2221
2121
2122
```

每若干行一定是以上元素的不断重复，不同的若干行之间由 $3$ 连通块隔开。

题目要求循环同构，Burnside 引理 + DP 即可。因为 $12$ 一定是一行的循环节，所以对于循环移位 $i$，我们只关心 $\gcd(i, C, 12)$。

因为循环节很短，也可以根据实际意义简单计算。题目的关键在于发现合法装饰方案的规律。

时间复杂度 $\mathcal{O}(n)$。

```cpp
#include <bits/stdc++.h>
using namespace std;
using ll = long long;
using ull = unsigned long long;
using LL = __uint128_t;
mt19937 rnd(1064);
int rd(int l, int r) {return rnd() % (r - l + 1) + l;}
LL read() {
  LL x = 0;
  char s = getchar();
  while(!isdigit(s)) s = getchar();
  while(isdigit(s)) x = x * 10 + s - '0', s = getchar();
  return x;
}
void print(LL x) {if(x >= 10) print(x / 10); putchar(x % 10 + '0');}
bool Mbe;

constexpr int N = 100 + 10;
constexpr int mod = 1e9 + 7;
void add(int &x, int y) {
  x += y, x >= mod && (x -= mod);
}

int ksm(int a, int b) {
  int s = 1;
  while(b) {
    if(b & 1) s = 1ll * s * a % mod;
    a = 1ll * a * a % mod, b >>= 1;
  }
  return s;
}

int n, m, t[4], f[N], g[20];
int solve() {
  cin >> n >> m;
  int ans = 0;
  memset(g, -1, sizeof(g));
  for(int i = 0; i < m; i++) {
    int d = __gcd(12, __gcd(m, i));
    if(g[d] == -1) {
      int res = 0;
      t[1] = 1, t[2] = t[3] = 0;
      if(d % 3 == 0) t[2] += 3;
      if(d % 6 == 0) t[2] += 6;
      if(d % 4 == 0) t[3] += 4;
      if(n == 2) res = 1 + t[2];
      if(n == 3) res = 2 + t[3];
      if(n >= 4) {
        memset(f, 0, sizeof(f));
        f[0] = f[2] = 1;
        for(int i = 0; i < n; i++) {
          for(int j : {1, 2, 3}) {
            int prod = 1ll * f[i] * t[j] % mod;
            add(f[i + j + 2], prod);
            if(i + j == n) add(res, prod);
          }
        }
        add(res, f[n]);
        g[d] = res;
      }
    }
    add(ans, g[d]);
  }
  ans = 1ll * ans * ksm(m, mod - 2) % mod;
  return ans;
}

bool Med;
int main() {
  fprintf(stderr, "%.3lf MB\n", (&Mbe - &Med) / 1048576.0);
  ios::sync_with_stdio(0), cin.tie(0), cout.tie(0);
#ifdef ALEX_WEI
  freopen("1.in", "r", stdin);
  freopen("1.out", "w", stdout);
#endif

  int T;
  cin >> T;
  for(int i = 1; i <= T; i++) {
    printf("Case #%d: %d\n", i, solve());
  }
  fprintf(stderr, "%.3lf s\n", 1.0 * clock() / CLOCKS_PER_SEC);
  return 0;
}
```
