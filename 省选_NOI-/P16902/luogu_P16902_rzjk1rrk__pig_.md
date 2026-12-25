$\Large\text{Solution}$

神秘的类笛卡尔树状物。

先看排列的情况，考虑先找一整段 $\left[L,R\right]$ 里面的最小值，然后切成两半分下去。那么显然可以找到一个点 $p$，满足 $b_p=(p-L+1)(R-p+1)$，那么从这个点往下分，每层给最小值赋一个值，依次递增即可。

再看非排列情况，我们不能直接找到一段区间中所有的最小值，不然时间复杂度炸了，但是可以找一个。运用类似启发式合并的方法，我们同时用两个指针从两边往中间走，找到一个位置就停，那么搜索次数是下一层的两个子区间的长度取 $\min$。

那么只挑出一个最小值怎么往下面走呢，注意到如果下一层 $\left[l,r\right]$ 的某个位置 $x$ 出现了 $b_x>(x-l+1)(r-x+1)$，说明这一层哪怕他是最小值也不够，所以他只能是上一层的最小值。那么给他赋上一层最小值赋的值，从他继续往下分。如果等于了，那就是这一层的最小值，也往下分就行。因为保证有解，所以这是对的。

$\Large\text{Code}$

```cpp line-numbers
#include <bits/stdc++.h>
#define int long long
#define x first
#define y second
using namespace std;
typedef long long ll;
typedef unsigned long long ull;
typedef pair <int, int> pii;
typedef pair <int, pii> piii;
const double PI = acos (-1);
const double eps = 1e-10;
const int N = 5e6 + 10, M = 2e5 + 10;
//const int mod = 1e9 + 7;
//const int mod = 998244353;
ll a[N], b[N], minn = 2e9;
void solve(int L, int R, int num)
{
    if (L > R) return;
    for (int l = L, r = R; l <= r; l++, r--)
    {
        ll vl = (l - L + 1) * (R - l + 1);
        ll vr = (r - L + 1) * (R - r + 1);
        if (vl < b[l])
        {
            a[l] = num - 1;
            solve (L, l - 1, num);
            solve (l + 1, R, num);
            break;
        }
        if (vl == b[l])
        {
            a[l] = num;
            solve (L, l - 1, num + 1);
            solve (l + 1, R, num + 1);
            break;
        }
        if (vr < b[r])
        {
            a[r] = num - 1;
            solve (L, r - 1, num);
            solve (r + 1, R, num);
            break;
        }
        if (vr == b[r])
        {
            a[r] = num;
            solve (L, r - 1, num + 1);
            solve (r + 1, R, num + 1);
            break;
        }
    }
}
signed main()
{
    cin.tie (0), cout.tie (0);
    ios :: sync_with_stdio (false);
    int n; cin >> n;
    for (int i = 1; i <= n; i++) cin >> b[i];
    solve (1, n, 1);
    // for (int i = 1; i <= n; i++) minn = min (minn, a[i]);
    // if (minn == 0) for (int i = 1; i <= n; i++) a[i]++;
    for (int i = 1; i <= n; i++) cout << a[i] << " ";
    cout << "\n";
    return 0;
}
```
