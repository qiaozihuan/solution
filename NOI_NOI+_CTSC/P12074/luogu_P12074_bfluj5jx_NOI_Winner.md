我们先来讨论 $N \le 2000, M \le 2000$ 的做法。我们可以将原问题看成一个如下的过程：有 $n$ 个栈，依次按顺序处理 $m$ 个数，对于每个数我们可以任选一个栈把栈里所有的数符号取反，并把当前数压入栈中。但是这个过程中涉及对之前的数符号的更改，难以直接处理。我们发现，将整个过程按从 $m$ 到 $1$ 的相反方向处理，就不再涉及符号的更改，我们只要考虑当前数符号是否改变，并始终保持未取反的数个数减去取反的数的个数在 $[0,n]$ 范围内即可。我们很容易涉及出一个 dp，设 $dp_{i,j}$ 表示后 $i$ 个数中，取反个数减去未取反个数为 $j$，那么转移方程式为：
$$
dp_{i,j} = \begin{cases} dp_{i-1,j+1} - a_i, & j = 0 \\
max\{dp_{i-1,j-1} + a_i, dp_{i-1,j+1} - a_i\}, & 0 \lt j \lt n \\
dp_{i-1,j-1} + a_i, & j = n
\end{cases}
$$
边界情况：
$$
dp_{0,j} = \begin{cases} 0, & j = 0 \\
-\infty, & 0 \lt j \le n
\end{cases}
$$
再考虑正解，我们考虑优化这个 dp，这看起来很像 slope trick。当 $i$ 固定时，我们可以发现 $dp_{i,j}$ 是一个关于 $j$ 的上凸包，动态规划的转移实际上就是这个凸包与一个点数为 $2$ 的凸包作闵可夫斯基和。我们便可以使用一个 `multiset` 维护相邻节点的差值，并用另一个变量维护第一个点的具体数值是多少，最后对所有点取最大值就可以了。

代码示例：
```cpp
#include <iostream>
#include <functional>
#include <iterator>
#include <set>

using namespace std;

using ll = long long;
constexpr int maxn = 300000;
int a[maxn + 5];

int main()
{
    ios_base::sync_with_stdio(false);
    cin.tie(nullptr);
    
    int t; cin >> t;
    while (t--)
    {
        int n, m; cin >> n >> m;
        for (int i = 1; i <= m; i++)
            cin >> a[m - i + 1];
        
        ll val = 0;       //  维护第一个点的值
        multiset<int, greater<int>> st;
        for (int i = 1; i <= m; i++)
        {
            st.insert(2 * a[i]);
            val -= a[i];
            if (i & 1)
            {
                val += *st.begin();
                st.erase(st.begin());
            }
            while (st.size() >= (i & 1 ? (n + 1) >> 1 : (n + 2) >> 1))
                st.erase(prev(st.end()));
        }
        
        ll ans = val;
        for (int i : st)
        {
            val += i;
            ans = max(ans, val);
        }
        cout << ans << endl;
    }
    
    return 0;
}
```
