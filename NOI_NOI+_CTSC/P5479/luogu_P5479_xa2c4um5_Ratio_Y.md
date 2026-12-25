模拟赛出了 $k\le 30$ 的强化版，记录一下。


---

## 思路

神仙 dp。

设 $f_{i,j}$ 表示最大的 $x$ 使得 $S_{[1,x]}$ 与 $T_{[1,x+j]}$ 的编辑距离不大于 $i$。原因一个是 $k$ 很小，其次是如果 $S_{[1,x]}$ 能在 $i$ 次操作内成为 $T_{[1,x+j]}$，那么 $\forall x_0\in [1,x]$ 都满足。且合法的转移只会用到长度差不大于 $k$ 的串，因此状态数是 $k^2$ 级别的。

考虑如何转移，框架是枚举 $T$ 的后缀。我们所取的串一定是一段操作与不操作交替出现的串，那么转移实质上是去找不操作的一段，即相同的一段，直接二分 + hash 求 LCP 即可。然后枚举三种操作取 max 转移。

统计答案时对于每一个 $j$ 枚举到第一个值不小于 $n$ 的 $i$ 计入答案即可。

复杂度大概是 $\mathcal{O(nk^2\log n)}$ 的。

注意边界问题。

## 实现

```cpp
#include<bits/stdc++.h>
#define fo(x, y, z) for(int (x) = (y); (x) <= (z); (x)++)
#define fu(x, y, z) for(int (x) = (y); (x) >= (z); (x)--)
using namespace std;
typedef long long ll;
typedef unsigned long long ull;
#define lx ll
inline lx qr()
{
    char ch = getchar(); lx x = 0, f = 1;
    for(; ch < '0' || ch > '9'; ch = getchar()) if(ch == '-') f = -1;
    for(; ch >= '0' && ch <= '9'; ch = getchar()) x = (x << 3) + (x << 1) + (ch ^ 48);
    return x * f;
}
#undef lx
#define qr qr()
#define pii pair<int, int>
#define fi first
#define se second
#define M_P(x, y) make_pair(x, y)
#define P_B(x) push_back(x)
const int Ratio = 0;
const int N = 1e5 + 5;
const int mod = 998244353;
const int base = 233;
int k, n, m;
string s, t;
ull has[N], hat[N], bas[N];
int f[10][20], ans[10];
namespace Wisadel
{
    inline ull Wgs(int l, int r){return has[r] - has[l - 1] * bas[r - l + 1];}
    inline ull Wgt(int l, int r){return hat[r] - hat[l - 1] * bas[r - l + 1];}
    inline int Wlcp(int x, int y)
    {
        int l = 0, r = min(n - x + 1, m - y + 1);
        while(l <= r)
        {
            int mid = (l + r) >> 1;
            if(Wgs(x, x + mid - 1) == Wgt(y, y + mid - 1)) l = mid + 1;
            else r = mid - 1;
        }
        return l - 1;
    }
    short main()
    {
        // freopen("edit.in", "r", stdin), freopen("edit.out", "w", stdout);
        k = qr;
        cin >> s >> t;
        n = s.size(), m = t.size();
        s = " " + s;
        t = " " + t;
        bas[0] = 1;
        fo(i, 1, max(n, m)) bas[i] = bas[i - 1] * base;
        fo(i, 1, n) has[i] = has[i - 1] * base + (s[i] - 'a');
        fo(i, 1, m) hat[i] = hat[i - 1] * base + (t[i] - 'a');
        fo(S, 1, m)
        {
            fo(i, 0, k) fo(j, 0, 2 * k) f[i][j] = 0;
            f[0][k] = 0;
            fo(i, 0, k) fo(j, -i, i)
            {
                f[i][j + k] += Wlcp(f[i][j + k] + 1, f[i][j + k] + S + j);
                if(i != k)
                {
                    f[i + 1][j + k - 1] = max(f[i + 1][j + k - 1], min(f[i][j + k] + 1, n));
                    f[i + 1][j + k] = max(f[i + 1][j + k], min(f[i][j + k] + 1, n));
                    f[i + 1][j + k + 1] = max(f[i + 1][j + k + 1], f[i][j + k]);
                }
            }
            fo(j, max(-k, 1 - n), min(k, m - S - n + 1))
            {
                fo(i, 0, k) if(f[i][j + k] >= n){ans[i]++; break;}
            }
        }
        ll res = 0;
        fo(i, 0, k) res += ans[i];
        printf("%lld\n", res);
        return Ratio;
    }
}
signed main(){return Wisadel::main();}
// 佳墙坂诶迦币等渔塞
```



---

完结撒花~

[$Welcome\ to\ my\ blog$](https://www.cnblogs.com/Ratio-Yinyue1007)
