落实同学题单.ing。

难度在于积累 trick。

## 思路

首先介绍一个 trick：将 $>x$ 的数设为 $1$，$\le x$ 的数设为 $0$，则若对于任意 $x$ 都满足所有 $0$ 在 $1$ 前面时，数组升序。这个结论（好像）用在任意数组上都是对的。

于是就简单了，观察到一个 $(u,v)(u<v)$ 的逆序对会在第 $v-u$ 级排序被消除，于是我们只需要找到**对于每个 $x$，前 $x$ 个位置中最后的 $1$ 和后 $n-x$ 个位置中第一个 $0$ 即可。**

以找 $1$ 为例，考虑按 $x$ 从小往大考虑，限制是不断变紧的，因此考虑维护一个值域下标均递增的单调栈，每次弹出不合法状态，要找的 $1$ 即为栈顶。

找 $0$ 同理，于是做完了。

## 代码
有一点小细节。

```cpp
#include <bits/stdc++.h>
using namespace std;
const int N = 4e6 + 7, INF = 1e9 + 7;
int n, ans, p[N], dp[N];
stack<int> s;
void clear() {
    while (s.size())
        s.pop();
}
int main() {
    int T;
    cin >> T;
    while (T --) {
        cin >> n, ans = n;
        for (int i = 1; i <= n; i ++)
            cin >> p[i], dp[i] = n;
        clear();
        for (int i = 1; i <= n; i ++) {
            s.push(i);
            while (!s.empty() && p[s.top()] <= i)
                s.pop();
            if (!s.empty())
                dp[i] = -s.top();
        }
        clear();
        for (int i = n; i >= 1; i --) {
            while (!s.empty() && p[s.top()] > i)
                s.pop();
            if (!s.empty())
                ans = min(ans, s.top() + dp[i]);
            s.push(i);
        }
        cout << n - ans << '\n';
    }
    return 0;
}
```

知更鸟小姐****！
