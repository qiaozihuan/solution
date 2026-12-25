怎么没人交复杂度 $O(TV \log V)$ 的做法？

首先涉及到异或先拆位统计，目前只看第 $k$ 位。

假设我们已经知道了最大差，那么六个数总异或的第 $k$ 位要等于最大差第 $k$ 位取反就能对答案造成贡献。

因此问题现在就变成了：如何统计最大差恰好为 $d$、且六个数这一位异或为 $p$ 的方案数？

最大差恰好为 $d$ 显然可以拆成三组数的差都 $\le d$ 的方案数和三组数的差都 $\le d-1$ 的方案数的差，这样就能将三组数分开做了，现在由于值域很小对于每一组直接枚举其中一个算另一个的范围都可以了，复杂度 $O(TV^2 \log V)$，可以通过这道题。

但是有没有更快的做法呢？

我们要找到更快的做法实现对于所有的 $d$，查询有多少对 $(x,y)$ 满足 $0 \le x \le A$，$0 \le y \le B$，$|x-y| \le d$，$x \oplus y$ 的第 $k$ 位为 $0$ 或 $1$。很显然 $|x-y| \le d$ 这个条件也可以固定一个方向，即条件为 $x-y=d$。

然后玩一玩发现很多优美的性质：

$y \oplus (y + d)$ 的第 $k$ 位随 $y$ 变化是一个周期：$y$ 和 $y + d$ 都加上 $2^{k}$ 时，两者的第 $k$ 位同时翻转，因此两者的异或的第 $k$ 位不变。因此 $O(1)$ 求 $1$ 或 $0$ 的数量的基本思路就是求若干周期加一段前缀。

$d$ 可以对 $2^{k+1}$ 取模。因为取模之后 $y+d$ 的第 $k$ 位是不变的，$y \oplus (y + d)$ 的第 $k$ 位自然也不变。

$y \oplus (y + d)$ 的第 $k$ 位随 $d$ 变化的变化也是有规律的，这里以 $k=2$ 为例，对每个 $0\le d < 2^{k+1}$ 打表得到类似这样的表：

```
y:           0 1 2 3

y xor (y+0): 0 0 0 0
y xor (y+1): 0 0 0 1
y xor (y+2): 0 0 1 1
y xor (y+3): 0 1 1 1
y xor (y+4): 1 1 1 1
y xor (y+5): 1 1 1 0
y xor (y+6): 1 1 0 0
y xor (y+7): 1 0 0 0
```

当 $0 \le d < 2^{k}$，$1$ 出现在 $[2^{k}-d,2^{k}-1]$，对于 $2^{k} \le d < 2^{k+1}$ 来说则是 $0$ 出现在这些位置。与前缀取交就能算出这一段的 $1$ 或 $0$ 数量。

所以对于一个 $d$ 是 $O(1)$ 的。注意 $x$ 和 $y$ 分别的限制。

这个代码目前最大点用时 13ms。代码中的变量名解释：

- `cnt[j][p]`：第 $j$ 组两个数差的绝对值不超过当前 $d$，且两数第 $k$ 位异或为 $p$ 的方案数。
- `f[p]`：三组合起来，最大差不超过 $d$，且六个数第 $k$ 位异或为 $p$ 的方案数。
- `pre[p]`：$d - 1$ 对应的 `f[p]`。

```cpp
#include <cstdio>
#include <cstring>
#include <algorithm>

using namespace std;

typedef long long LL;
typedef unsigned long long ULL;
typedef __int128 I128;

int T, a[6];

// 统计 0 <= y < n 中，y xor (y + d) 第 k 位为 1 的数量
LL calc(int n, int d, int k){
    int h = 1 << k;
    int s = d % h;
    LL ans = 1LL * (n / h) * s;
    ans += max(0, n % h - (h - s));
    return ((d / h) & 1) ? n - ans : ans;
}

// x = y + d, 0 <= x <= A, 0 <= y <= B
void count_pair(int A, int B, int d, int k, LL cnt[2]){
    if(d > A) return;
    int n = min(B, A - d) + 1;
    LL one = calc(n, d, k);
    cnt[0] += n - one;
    cnt[1] += one;
}

int main(){
    scanf("%d", &T);
    for(int ts = 1; ts <= T; ts++){
        int lim = 0;
        for(int i = 0; i < 6; i++){
            scanf("%d", &a[i]);
            lim = max(lim, a[i]);
        }
        I128 ans = 0;
        for(int k = 0; (1 << k) <= lim; k++){
            LL cnt[3][2] = {};
            I128 pre[2] = {};
            for(int d = 0; d <= lim; d++){
                for(int j = 0; j < 3; j++){
                    int A = a[j], B = a[j + 3];
                    count_pair(A, B, d, k, cnt[j]);
                    if(d) count_pair(B, A, d, k, cnt[j]);
                }
                I128 f[2] = {1, 0};
                for(int j = 0; j < 3; j++){
                    I128 g[2];
                    g[0] = f[0] * cnt[j][0] + f[1] * cnt[j][1];
                    g[1] = f[0] * cnt[j][1] + f[1] * cnt[j][0];
                    f[0] = g[0];
                    f[1] = g[1];
                }
                int p = ((d >> k) & 1) ^ 1;
                ans += (f[p] - pre[p]) * (1LL << k);
                pre[0] = f[0];
                pre[1] = f[1];
            }
        }
        printf("Case #%d: %llu\n", ts, (ULL)ans);
    }
    return 0;
}
```
