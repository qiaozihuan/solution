$\Large\text{Solution}$

前面和其他题解是一样的。

::::info[hint 1]
注意到只有三种颜色，是不是可以考虑枚举一下最多和最少的颜色是哪种？
::::
::::info[hint 2]
$\ge k$ 可不可以变成 $=k$ 呢？可以的。
::::
::::info[hint 3]
如果假设选择的区间是 $\left[l,r\right]$ 如何表示其中每个颜色的数量和数量关系呢？试试前缀和。
::::

枚举颜色只会带一个 $6$ 倍常数，但是可以把问题简化很多。

首先先判掉全选的情况，那么你选的区间最大值和最小值的差一定是 $k$，不然一定可以继续选。

然后现在假设最多的颜色是第一种，最少的是第三种，令 $s_{i,j}$ 为第 $i$ 种颜色在 $1\sim j$ 中有多少个。根据题意和刚刚的结论，可以列出三个式子：

$$
\begin{cases}
s_{1,r}-s_{1,l-1}\ge s_{2,r}-s_{2,l-1}\\
s_{2,r}-s_{2,l-1}\ge s_{3,r}-s_{3,l-1}\\
s_{1,r}-s_{1,l-1}=s_{3,r}-s_{3,l-1}+k
\end{cases}
$$

考虑把 $l-1,r$ 放到同一侧，然后简单换个元，令 $a_i=s_{1,i}-s_{2,i},b_i=s_{2,i}-s_{3,i},c_i=s_{1,i}-s_{3,i}$，然后可以化成下面这样：

$$
\begin{cases}
a_r\ge a_{l-1}\\
b_r\ge b_{l-1}\\
c_r=c_{l-1}+k
\end{cases}
$$

这东西长得很像三维偏序啊，只是换了其中一个条件。但是还是可以 CDQ 的。然后就做完了。所以就是做 $6$ 次 CDQ，复杂度还是 $O(n\log n)$ 级别的。

$\Large\text{Code}$

```cpp line-numbers
#include <bits/stdc++.h>
//#define int long long
#define x first
#define y second
using namespace std;
typedef long long ll;
typedef unsigned long long ull;
typedef pair <int, int> pii;
typedef pair <int, pii> piii;
const double PI = acos (-1);
const double eps = 1e-10;
const int N = 2e5 + 10, M = 2e5 + 10;
//const int mod = 1e9 + 7;
//const int mod = 998244353;
int col[N], s[4][N];
int n, k, ans, minn[2 * N];
struct node
{
    int a, b, c, id;
} p[N];
bool cmp1(node a, node b)
{
    if (a.a != b.a) return a.a < b.a;
    if (a.b != b.b) return a.b < b.b;
    if (a.c != b.c) return a.c < b.c;
    return a.id < b.id;
}
bool cmp2(node a, node b) {return a.b < b.b;}
void cdq(int l, int r)
{
    if (l == r) return;
    int mid = l + r >> 1;
    cdq (l, mid), cdq (mid + 1, r);
    sort (p + l, p + mid + 1, cmp2);
    sort (p + mid + 1, p + r + 1, cmp2);
    int cur = l, res = 0;
    for (int i = mid + 1; i <= r; i++)
    {
        while (cur <= mid && p[cur].b <= p[i].b)
        {
            if (minn[p[cur].c] == -1) minn[p[cur].c] = p[cur].id;
            else minn[p[cur].c] = min (minn[p[cur].c], p[cur].id);
            cur++;
        }
        if (p[i].c - k >= 0 && minn[p[i].c - k] != -1)
            res = max (res, p[i].id - minn[p[i].c - k]);
    }
    ans = max (res, ans);
    for (cur = cur - 1; cur >= l; cur--) minn[p[cur].c] = -1;
}
void solve(int c1, int c2, int c3)
{
    for (int i = 0; i <= n; i++)
    {
        p[i].a = s[c1][i] - s[c2][i];
        p[i].b = s[c2][i] - s[c3][i];
        p[i].c = s[c1][i] - s[c3][i] + n;
        p[i].id = i;
    }
    sort (p, p + n + 1, cmp1);
    cdq (0, n);
}
signed main()
{
    cin.tie (0), cout.tie (0);
    ios :: sync_with_stdio (false);
    memset (minn, -1, sizeof minn);
    cin >> n >> k;
    for (int i = 1; i <= n; i++)
    {
        cin >> col[i];
        s[1][i] = s[1][i - 1] + (col[i] == 1);
        s[2][i] = s[2][i - 1] + (col[i] == 2);
        s[3][i] = s[3][i - 1] + (col[i] == 3);
    }
    if (max ({s[1][n], s[2][n], s[3][n]}) - min ({s[1][n], s[2][n], s[3][n]}) <= k)
        return cout << n << "\n", 0;
    solve (1, 2, 3), solve (1, 3, 2);
    solve (2, 1, 3), solve (2, 3, 1);
    solve (3, 1, 2), solve (3, 2, 1);
    cout << ans << "\n";
    return 0;
}
```
