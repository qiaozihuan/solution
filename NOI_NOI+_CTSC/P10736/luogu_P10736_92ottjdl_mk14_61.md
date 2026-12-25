转化有点强强。

## 思路

题目要求构造一条相邻纵坐标之差不超过 $1$ 的折线，我们需要对于每个位置决策升高或降低或不变（即差分数组 $q_i 
\in {1,-1,0}$）。不考虑修改后是否合法， $q_i+1$ 的影响就是 $\sum_{j=i}^n p_j$。

题目还要求折线终点纵坐标为 $0$，这个可以将 $p_i=-1$ 与
$p_i = 1$ 的位置两两配对，贡献就是两者影响之差。这就是反的 [股票交易](https://www.luogu.com.cn/problem/CF865D)，于是做完了。
## 代码
```cpp
#include <bits/stdc++.h>
#define int long long
using namespace std;
const int N = 3e5 + 7;
int n, p[N], a[N], ans;
priority_queue<int> q;
signed main() {
    cin >> n;
    for (int i = 1; i <= n; i ++)
        cin >> p[i];
    for (int i = n; i >= 0; i --)
        a[i] = p[i + 1] + a[i + 1];
    for (int i = 0; i <= n; i ++) {
        q.push(a[i]);
        if (a[i] < q.top()) {
            ans += q.top() - a[i];
            q.pop();
            q.push(a[i]);
        }
    }
    cout << ans;
    return 0;
}
```
