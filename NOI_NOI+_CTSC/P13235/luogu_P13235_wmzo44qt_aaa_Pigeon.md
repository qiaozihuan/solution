这种题 01 子串求比例/最大一般都是套路前缀和。

设一个子串 $ 1 $ 的数量为 $ x $，$ 0 $ 的数字为 $ 1 $，则可以推出：
$$
\frac{x}{x + y} = F \iff (1 - F)x - F y = 0
$$
考虑前缀和，若 $ s_i = 1 $ 则这个位置为 $ 1 - F $，否则为 $ 0 $。

设 $ p_i = i, i \in [0, n] $，可以发现将 $ p $ 按照前缀和从小到大（若相同则按编号从小到大）排序后，答案区间的左端点的最小值可以由子串 $ [p_i, p_{i + 1}] $ （注：这里若 $ l > r $ 我们认为 $ [l, r] $ 等价于 $ [r, l] $，下同）得出。

> 下面给一个不太严谨的证明，忽略了数学推导：
>
> 首先容易发现链接 $ (p_x, sum_x) $ 和 $ (p_y, sum_y) $ 的斜率越接近 $ 0 $，就越接近 $ F $（数学推导略）。
>
> 对于原本的命题，换句话来说，我们要证明不存在 $ x, y $ 满足 $ x + 1 < y $ 且在子串 $ [p_x, p_y] $ 比例最接近 $ F $ 的同时不存在子串 $ [p_i, p_{i + 1}] $ 满足 $ [p_i, p_{i + 1}] $  一样接近同时 $ \min \{ p_i, p_i + 1 \} > \min \{ p_x, p_y \} $，或者 $ [p_i, p_{i + 1}] $ 更接近 $ F $。
>
> 我们考虑归纳证明，从对于 $ [p_x, p_y], y - x + 1 \leq k $ 成立推出对于 $ [p_x, p_y], y - x + 1 \leq k $ 成立
>
> 设 $ y = x + k $，则若 $ sum_{p_x} = sum_{p_y} $，则 $ sum_{p_x} = sum_{p_{x + 1}} = \cdots = sum_{p_y} $，这种情况肯定是成立（因为 $ \min \{ p_x, p_y \} \geq \min \{ p_x, p_{x + 1}, \cdots, p_{y} \} $）。
>
> 令 $ z = x + 1 $，则若 $ sum_{p_x} = sum_{p_z} $ 或者 $ sum_{p_z} = sum_{p_y} $ 则存在子串间比 $ [p_x, p_y] $ 更接近 $ F $（都相等了肯定比不相等更接近啊）。
>
> 所以接下来我们只需要讨论 $ sum_x < sum_z < sum_y $ 的情况，不妨设 $ p_x < p_y $。
>
> - 若 $ p_z < p_x $，则可以发现 $ [p_z, p_y] $ 比 $ [p_x, p_y] $ 更接近 $ F $。
> - 若 $ p_y < p_z $，同理可以发现 $ [p_z, p_x] $ 比 $ [p_x, p_y] $ 更接近 $ F $。
> - 若 $ p_x < p_z < p_y $，则可以发现若 $ [p_x, p_z] $ 对应直线斜率大于 $ [p_x, p_y] $ 对应直线的斜率，则 $ [p_z, p_y] $ 对应直线的斜率小于 $ [p_x, p_y] $ 对应直线，反之同理（这个画个三角形就理解了）。若斜率相同，则显然成立（对 $ [p_x, p_y] $ 取 min 显然不如 $ [p_x, p_z] $ 和 $ [p_z, p_y] $）。
>
> 然后应该就证毕了，可能写的不太清楚，理解就行。

然后就做完了，时间复杂度 $ O(n \log n) $。

注意代码有点卡精度，要用 long double。

```cpp
#include <bits/stdc++.h>
using namespace std;

const int N = 1000000;
const long double eps = 1e-12;

int T, n; string s; double F;
pair<long double, int> sum[N + 10];
long double mi; int ans;

void init() {
    mi = 1e9; ans = n + 1;
    sum[0].first = 0.0; sum[0].second = 0;
}

bool cmp(pair<long double, int> u, pair<long double, int> v) {
    if (abs(u.first - v.first) <= eps) return u.second < v.second;
    if (u.first - v.first > eps) return false; return true;
}

void work() {
    cin >> n >> F >> s;
    init(); s = " " + s;
    for (int i = 1; i <= n; ++i) {
        if (s[i] == '1') sum[i].first = sum[i - 1].first + (long double)(1.0 - F);
        else sum[i].first = sum[i - 1].first - (long double)F;
        sum[i].second = i;
    }
    sort(sum, sum + n + 1, cmp);
    for (int i = 1; i <= n; ++i) {
        long double val = (long double)abs(sum[i].first - sum[i - 1].first) / (long double)abs(sum[i].second - sum[i - 1].second);
        mi = min(mi, val);
    }
    for (int i = 1; i <= n; ++i) {
        long double val = (long double)abs(sum[i].first - sum[i - 1].first) / (long double)abs(sum[i].second - sum[i - 1].second);
        if (-eps <= val - mi && val - mi <= eps) ans = min(ans, min(sum[i - 1].second, sum[i].second));
    }
    cout << ans;
}

int main() {
    ios::sync_with_stdio(0); cin.tie(0); cout.tie(0);
    cin >> T;
    for (int i = 1; i <= T; ++i) {
        cout << "Case #" << i << ": ";
        work();
        cout << '\n';  
    }
    return 0;
}
```
