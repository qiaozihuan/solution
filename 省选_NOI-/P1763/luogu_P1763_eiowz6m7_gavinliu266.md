# Subtask 0
## 思路
可以使用 IDDFS。

在枚举分母时，设还有 $h$ 层，还要加 $\frac{a}{b}$，则接下来的数最小是 $\frac{a}{hb}$，否则所有数加起来一定小于所求分数。

注意判断一下序列是否合法（是否存在负数），不然会错 Subtask 0 一个点。

这样就可以通过 Subtask 0，但是无法通过 hack 数据。

## 代码实现
```cpp
#include <cstdio>
#include <algorithm>
#include <cmath>
#include <cstring>
using namespace std;
typedef long long ll;
#define __gf(ax, bx) (int)ceil(double(bx) / double(ax))
int a, b, mh = 1;
int d[1000005], ans[1000005];
bool dfs(int h, int m, ll ax, ll bx) {
    if(h == mh) {
        if(bx % ax) return false;
        d[h] = bx / ax;
        if((ans[h] == -1 || d[h] < ans[h]) && d[h] > 0 /* 这里不加会 WA 一个点 */) memcpy(ans, d, (h + 1) << 2);
        return true;
    }
    bool f = false;
    int ff = max(m, __gf(ax, bx));  // 分母 ff 必须大于上一个的分母，并且 1/ff <= ax/bx
    for(int i = ff; bx * (mh + 1 - h) > i * ax; ++i) { // 若接下来所有分母都是 1/bx，还无法达到需要的水平，则停止
        d[h] = i;
        ll by = bx * i;         // 通分
        ll ay = ax * i - bx;
        ll gcd = __gcd(ay, by);
        if(dfs(h + 1, i + 1, ay / gcd, by / gcd)) f = true;
    }
    return f;
}
int main() {
    scanf("%d%d", &a, &b);
    memset(ans, -1, sizeof(ans));
    while(++mh) {   // 迭代加深搜索
        if(dfs(0, __gf(a, b), a, b)) {    // 如果成功，则打印答案，这样可以最小化长度，使得答案最优
            for(int i = 0; ans[i] != -1; ++i)
                printf("%d ", ans[i]);
            return 0;
        }
    }
}
```
# 正解
## 思路
很明显，每一层的搜索量都是指数级增长的。

所以，考虑优化最后两层。

设剩下来 $\frac{a}{b}$，接下来两个分数为 $\frac{1}{x}$，$\frac{1}{y}$，则 $\frac{1}{x} + \frac{1}{y} = \frac{a}{b}$，即 $\frac{x + y}{xy} = \frac{a}{b}$。

设 $\begin{cases} x + y = ak \\ xy = bk\end{cases}$，则 $-y^2 + aky - bk= 0$。

判别式为 $\Delta = a^2k^2 - 4bk \ge 0$。

解该方程组，得 $\begin{cases} x = \frac{ak \mp \sqrt{\Delta}}{2} \\ y = \frac{ak \pm \sqrt{\Delta}}{2} \end{cases}$。

由题意，$\frac{1}{x} > \frac{1}{y}$，所以 $\begin{cases} x = \frac{ak - \sqrt{\Delta}}{2} \\ y = \frac{ak + \sqrt{\Delta}}{2} \end{cases}$。

接下来考虑 $k$ 的范围。

该方程有解，所以 $\Delta > 0$，但当 $\Delta = 0$ 时 $\frac{1}{x} = \frac{1}{y}$，加数相等。

所以只能 $\Delta = a^2k^2 - 4bk > 0$。又因为 $k > 0$（不然两个分数的分子或分母会出现负数或 $0$），所以 $k > \frac{4b}{a^2}$。

因为 $x, y < 10^7$，所以设 $M = 2 \times 10^7$，则 $x+y=ak<2M$，$x y = bk < M(M - 1)$。

所以 $\frac{4b}{a^2} < k < \operatorname{min}(\frac{M}{a}, \frac{M(M - 1)}{2})$。

再加一些关于整数的判断即可。

## 代码实现
```cpp
#include <cstdio>
#include <algorithm>
#include <cmath>
#include <cstring>
using namespace std;
typedef long long ll;
#define __gf(ax, bx) (int)ceil(double(bx) / double(ax))
const ll M = 1e7;
int a, b, mh = 1;
int d[105], ans[105];
bool dfs(int h, int m, ll ax, ll bx) {
    if(h == mh) {
        if(bx % ax) return false;
        d[h] = bx / ax;
        if((ans[h] == -1 || d[h] < ans[h]) && d[h] > 0) memcpy(ans, d, (h + 1) << 2);
        return true;
    }
    if(h == mh - 1) {
        for(ll k = 4 * bx / ax / ax + 1; k <= min(M / ax, M * (M - 1) / bx); ++k) {
            ll dt = ax * ax * k * k - 4 * bx * k;
            ll sd = sqrt(dt);
            if(sd * sd != dt) continue;  // sqrt(dt) 为小数
            if((ax * k - sd) & 1) continue; // 分母为小数
            ll ta = (ax * k - sd) >> 1;
            ll tb = (ax * k + sd) >> 1;
            if(ta > M || tb > M) return false;
            d[h] = ta;
            d[h + 1] = tb;
            if((ans[h + 1] == -1 || d[h + 1] < ans[h + 1]) && d[h + 1] > 0)
             	memcpy(ans, d, (h + 2) << 2);
            return true;
        }
        return false;
    }
    int ff = max(m, __gf(ax, bx));
    bool f = false;
    for(int i = ff; i * ax < bx * (mh + 1 - h)  && i <= (int)1e7; ++i) {
        d[h] = i;
        ll by = bx * i;
        ll ay = ax * i - bx;
        ll gcd = __gcd(ay, by);
        if(dfs(h + 1, i + 1, ay / gcd, by / gcd)) f = true;
    }
    return f;
}
int main() {
    scanf("%d%d", &a, &b);
    memset(ans, -1, sizeof(ans));
    while(++mh) {
        if(dfs(0, __gf(a, b), a, b)) {
            for(int i = 0; ans[i] != -1; ++i)
                printf("%d ", ans[i]);
            return 0;
        }
    }
}
```
