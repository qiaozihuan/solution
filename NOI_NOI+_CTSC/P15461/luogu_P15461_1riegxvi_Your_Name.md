## 题解
显然地，我们要把货币尽可能得往后兑换。

首先，我们设 $c_i$ 为兑换到第 $i$ 种货币时最多能换多少次。

有如下递推式：$c_{i+1}=\lfloor \frac{c_i\times a}{b}\rfloor$，其中 $c_1=\lfloor \frac{n}{b}\rfloor$。

再考虑答案是 $n-\sum c_i \times b-c_{i+1}\times a=n-(b-a)\times \sum c_{i}$，其实也就是每次操作后货币总数减少 $d=b-a$。

那么问题转化为求 $\sum c_i$。再次观察一下递推式：

$c_{i+1}=\lfloor \frac{c_i\times a}{b}\rfloor=\lfloor \frac{c_i\times (b-d)}{b}\rfloor=c_i-\lceil\frac{c_i\times d}{b}\rceil$

考虑每次减少的 $D=\lceil\frac{c_i\times d}{b}\rceil$ 很容易一直是一个数导致复杂度爆炸。于是我们考虑把 $D$ 相同的一段一起计算。

我们假设 $c$ 减去若干个 $D$ 之后变成 $cm$，并且他对应的 $D$ 不变。那么他应该要满足：

$\lceil\frac{cm\times d}{b}\rceil=D$，即为：$cm>\lfloor \frac{b\times (D-1)}{d}\rfloor$。

那么求出 $cm$ 之后，我们就知道他能减去 $s=\max(1,\lfloor \frac{c-cm}{d}\rfloor)$ 个相同的 $D$ 了。

之后对这一段的 $c$ 求和，使用等差数列求和公式即可（注意这里是左闭右开） $sum\leftarrow sum+s\times c-\frac{D\times s\times (s-1)}{2}$。

新的 $c$ 也就变成 $c-s\times D$。

---

接下来我们考虑这么做的复杂度。首先前提是我们考虑 $d$ 越小，换到的种数一定更多，所以下面默认 $d=1$。

首先考虑是我们能换到第多少种。这个是简单的，最简单的暴力就是这个复杂度：$O(\log_{\frac{b}{a}} n)$。
当 $n=10^{18}$ 时 $\frac{b}{a}$ 要大于 $1+10^{-6}$ 也就是 $b<10^6$。那么只要 $b$ 满足这个条件，怎么做复杂度都是对的。

那么再考虑我们的做法。因为我们每次的 $D$ 都不一样，也就是严格递减，所以我们循环的次数差不多就是 $D$ 的初始值。那么我们考虑他最大是多少。

$D=\lceil\frac{c_i\times d}{b}\rceil=\lceil\frac{\lfloor \frac{n}{b}\rfloor\times d}{b}\rceil\approx \frac{n}{b^2}$。

排除掉我们刚刚说过的情况，那么现在的 $b>10^6$，那么 $D$ 也就是 $10^6$ 量级，完全可以通过，而且大概率跑不满。

代码当然是很好写的啦。
## AC_Code
```cpp
#include <bits/stdc++.h>
using namespace std;
#define int long long
void sol(){
    int n, a, b;
    cin >> n >> a >> b;
    int d = b - a, c = n / b, sum = 0;
    while(c){
        int D = (c * d + b - 1) / b;
        int cm = (b * (D - 1)) / d + 1;
        int s = max(1ll, (c - cm) / D);
        sum += s * c - D * s * (s - 1) / 2;
        c -= s * D;
    }
    int ans = n - d * sum;
    cout << ans << '\n';
}
signed main(){
    ios::sync_with_stdio(0);
    cin.tie(0), cout.tie(0);
    int T;
    cin >> T;
    while(T --)sol();
    return 0;
}
```
_完结撒花。_
