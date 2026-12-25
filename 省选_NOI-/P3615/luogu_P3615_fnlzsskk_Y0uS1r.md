每次上厕所相当于进行如下操作：
1. 若队头是女生，删掉队头的两个人（无论性别）
2. 否则，删掉队头和队列里下一个女生

由于有 $n$ 个时间和 $2n$ 个人，每一时刻两个厕所都必须是满的，那么进行操作 $2$ 时必然有女生仍在队列里。我们发现这个限制相当于对于每个男生，其后面都有女生仍在队列里。

我们从后往前考虑，对于一个后缀区间，其中的男生数减女生数 $\leq 1$。令男生是 $+1$，女生是 $-1$，那么对于一个后缀区间，其的和必然 $\leq 1$。

现在我们考虑如何可以让这个序列变得合法。我们把后面的男生往前移，这样能够让后面的后缀和都 $-1$，且让答案 $+1$（因为相当于在现在的位置和原来的位置之间的女生后移一位）。所以说我们的答案就是最大的后缀和 $- 1$，从后往前扫一遍即可。

:::success[代码]
```cpp
#include <bits/stdc++.h>
using namespace std;
const int N = 1e5 + 5;
typedef long long ll; ll n, k[N], sum, p[N], mxp[N]; int m;
int main() {
    cin >> n >> m;
    for(int i = 1; i <= m; i++) mxp[i] = INT_MIN;
    for(int i = 1; i <= m; i++) {
        string s; cin >> s >> k[i];
        int len = s.size(); s = '@' + s;
        for(int j = len; j >= 1; j--)
            p[i] += (s[j] == 'F' ? -1 : 1), mxp[i] = max(mxp[i], p[i]);
        sum += p[i] * k[i];
    }
    if(sum > 0) return printf("-1\n"), 0;
    sum = 0; ll ans = 1;
    for(int i = m; i >= 1; i--) {
        if(p[i] > 0) ans = max(ans, sum + p[i] * (k[i] - 1) + mxp[i]);
        else ans = max(ans, sum + mxp[i]);
        sum += p[i] * k[i];
    }
    printf("%lld\n", ans - 1);
    return 0;
}
```
