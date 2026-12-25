## 分析

观察题目，发现实际上这个置换构成一堆环，要求所有环长度和为 $n$，然后求这些环长的 $\operatorname{lcm}$ 的最大值。我们先考虑如何最小化一个环的字典序。设环长为 $k$，环上最小的点为 $a$，则最小的字典序一定分别是 $a + 1, a + 2, \cdots, a + k - 1, a$。然后来观察性质。

1. 在合法且 $\operatorname{lcm}$ 相同的方案中，自环个数越多的方案一定更好。设某方案中自环的个数为 $cnt$。首先肯定把所有自环往前扔，不然一定不优。这样两个方案最终排出来一定是 $1, 2, \cdots, cnt_1, \cdots$ 和 $1, 2, \cdots, cnt_2, \cdots$，然后 $cnt$ 的后一项和 $cnt$ 的差就不再是 $1$ 了。根据字典序，可以发现 $cnt$ 更大的更优。

2. 设某最优方案中所有环长为 $x_1, x_2, \cdots, x_n$，则每两个 $x$ 都是互质的。如果有两个 $x$ 不互质，就可以把其中一个除掉它们的 $\gcd$，使得整个方案的 $\operatorname{lcm}$ 不变，而多出来的这些可以全填上自环，这样根据上一个性质，新方案更优。所以最优方案中所有环长两两互质。

3. 最优方案中所有环长一定都只有 $1$ 种质因子。假设某个环长 $x$ 有两种或更多质因子，那我们一定可以把 $x$ 写成 $p^a \times q^b \times c$ 的形式，其中 $p, q$ 为质数，$a, b, c$ 为正整数。注意到此时我们有 $p^a \ge 2$，$q^b \times c \ge 2$。所以我们可以得出 $p^a \times q^b \times c > p^a + q^b \times c$（$a, b > 1 \implies (a - 1)(b - 1) > 0 \implies ab \ge a + b$）。这样我们就可以把一个长度为 $x$ 的环拆成两个长度分别为 $p^a$ 和 $q^b\times c$ 的环，而保证所有数的和变小。这样多出来的这些和我们就又可以拿来当自环，从而根据性质 $1$ 使得答案更优。

这样我们就发现所有答案中的环长一定是 $p^a$ 次方的形式，其中 $p$ 为质数，$a$ 为自然数。这样我们就可以进行一个 dp。先筛出 $10^4$ 以内的所有素数，然后设 $dp[i][j]$ 表示使用了前 $i$ 个素数，所有环长和为 $j$ 时的最大 $lcm$。转移时枚举所有素数，再枚举所有和，然后枚举所有这个素数的次方进行转移，方程为 $dp[i][j] = \max\limits_{k}^{p_i^k \le j} \{ dp[i - 1][j - p_i^k] \times p_i^k \}$，其中 $p_i$ 表示从小往大第 $i$ 个素数。然后由于要输出方案，所以要记录转移路径。

输出方案就是把最优方案中的所有环长搞出来，排个序，从小往大依次往里填即可。

有几个地方要注意：
1. 一个质数可以不选，也可以选择其 $0$ 次方，这两者是不同的。具体见代码。

2. 由于 dp 值可能过于巨大，需要开 long double 存 dp 值。我开的是 long double，所以不知道开 double 能不能过。实际上也可以取对所有 dp 值对数。

3. 虽然 $10^4$ 以内有将近 $3000$ 个素数，但是我们 dp 时只取前 $200$ 个即可通过，否则数组不一定开的下。

## 代码
```cpp
#include <iostream>
#include <algorithm>
#define int long long
using namespace std;
const int N = 10000;
int p[100005], pcnt;
bool mark[100005];
void F(int n) {
    for (int i = 2; i <= n; i++) {
        if (!mark[i]) {
            p[++pcnt] = i;
        }
        for (int j = 1; j <= pcnt && i * p[j] <= n; j++) {
            mark[i * p[j]] = 1;
            if (i % p[j] == 0) 
                break;
        }
    }
}
long double f[205][10005];
int g[205][10005];
void ini() {
    F(N);
    f[0][0] = 1;
    pcnt = 200;
    for (int i = 1; i <= pcnt; i++) {
        for (int j = 0; j <= N; j++) { // 不选这个质数
            f[i][j] = f[i - 1][j];
            g[i][j] = 0;
        }
        for (int j = 1; j <= N; j *= p[i]) { // j = 1 即为选 0 次方
            for (int k = j; k <= N; k++) {
                if (f[i - 1][k - j] * j > f[i][k]) 
                    f[i][k] = f[i - 1][k - j] * j, g[i][k] = j;
            }
        }
    }
}
int c[10005], ccnt;
void Answer(int n) {
    int s = n;
    ccnt = 0;
    for (int i = pcnt; i; i--) {
        c[++ccnt] = g[i][s];
        s -= c[ccnt];
    }
    sort(c + 1, c + ccnt + 1);
    int cur = 1;
    for (int i = 1; i <= ccnt; i++) {
        if (c[i] == 0) 
            continue;
        for (int j = 1; j < c[i]; j++) cout << cur + j << " ";
        cout << cur << " ";
        cur += c[i];
    }
    cout << "\n";
}
signed main() {
    ios::sync_with_stdio(false);
    cin.tie(0);
    cout.tie(0);
    int tc;
    cin >> tc;
    ini();
    while (tc--) {
        int n;
        cin >> n;
        Answer(n);
    }
    return 0;
}
```
