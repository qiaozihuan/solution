$\Large\text{Solution}$

首先分析什么是最劣的，那就是每次新选一个打都打到了血量最高的那个。考虑他的策略，每次选定一个血量为 $x$ 的怪物，从血量高的到血量低的，依次打 $x$ 次，直到打死，然后再选一个血量更小或相等的，继续如法炮制。

为什么不会出现前面打过的怪血量更低更好清的情况？那不如先选这个血量高的怪，所以在 DP 时会考虑。

状态 $f_{i,j}$ 表示第 $i$ 次选择怪物，打的是血量第 $j$ 大的那只。显然有转移：

$$
f_{i,j}=\min_{k<j}\{f_{i-1,k}+(j-k)a_j\}
$$

可惜是 $O(mn^2)$ 的，所以斜率优化掉最里层的 $n$ 即可。

$\Large\text{Code}$

```cpp line-numbers
//By _pig_&_buta_
//#pragma GCC optimize O(2)
#include <bits/stdc++.h>
// #define int long long
#define x first
#define y second
#define Testify 2221
using namespace std;
typedef long long ll;
typedef unsigned long long ull;
typedef pair <int, int> pii;
typedef pair <int, pii> piii;
typedef array <int, 2> arr2;
typedef array <int, 3> arr3;
const double PI = acos (-1);
const double eps = 1e-10;
const int N = 2e3 + 10, M = 2e5 + 10;
//const int mod = 1e9 + 7;
//const int mod = 998244353;
ll a[N];
ll f[N][N];
ll y(int i, int k) {return f[i - 1][k];}
int x(int k) {return k;}
int q[N], hh, tt = -1;
signed main()
{
    cin.tie (0), cout.tie (0);
    ios :: sync_with_stdio (false);
    int n, m; cin >> n >> m;
    for (int i = 1; i <= n; i++) cin >> a[i];
    sort (a + 1, a + n + 1, greater <int> ());
    for (int i = 1; i <= n; i++)
        f[1][i] = i * a[i];
    for (int i = 2; i <= m; i++)
    {
        hh = 0, tt = -1;
        for (int j = i; j <= n; j++)
        {
            while (hh < tt && (y (i, j - 1) - y (i, q[tt])) * (x (q[tt]) - x (q[tt - 1])) <= (y (i, q[tt]) - y (i, q[tt - 1])) * (x (j - 1) - x (q[tt]))) tt--;
            q[++tt] = j - 1;
            while (hh < tt && (y (i, q[tt]) - y (i, q[tt - 1])) > a[j] * (x (q[tt]) - x (q[tt - 1]))) tt--;
            f[i][j] = f[i - 1][q[tt]] + (j - q[tt]) * a[j];
        }
    }
    ll ans = 1e18;
    for (int i = m; i <= n; i++)
        ans = min (ans, f[m][i]);
    cout << ans << "\n";
    return 0;
}
```
