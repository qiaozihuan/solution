和平面最近点对几乎一模一样，考虑分治。

首先考虑把平面切成一半，两边分别计算答案。但是这样还有一种会漏掉，就是答案三角形恰好被切开的方案。

设 $d$ 为两边答案的较小值，我们只需要枚举距离分割线 $d$ 以内的点就行了，由于会超时，所以提前按照 $y$ 坐标排序，如果当前点和上一个点 $y$ 坐标已经超过 $d$ 了则直接不枚举了。

可以证明这是对的。

:::success[代码]
```cpp line-numbers
#include<bits/stdc++.h>
using namespace std;
typedef long long ll;
const int N = 1e6 + 1;
int T, n, len, cnt[N];
struct point
{
    double x, y;
}a[N];
bool cmp1(point x, point y)
{
    if(x.x == y.x) return x.y < y.y;
    return x.x < y.x;
}
bool cmp2(int x, int y)
{
    return a[x].y < a[y].y;
}
double dis(point x, point y)
{
    return sqrt((x.x - y.x) * (x.x - y.x) + (x.y - y.y) * (x.y - y.y));
}
double solve(int l, int r)
{
    if(l >= r) return 0x3f3f3f3f3f3f;
    int mid = l + r >> 1;
    double minx = min(solve(l, mid), solve(mid + 1, r));
    len = 0;
    for(int i = l; i <= r; i++)
    {
        if(fabs(a[i].x - a[mid].x) <= minx) cnt[++len] = i;
    }
    sort(cnt + 1, cnt + len + 1, cmp2);
    for(int i = 1; i <= len; i++)
    {
        for(int j = i + 1; j <= len && a[cnt[j]].y - a[cnt[i]].y <= minx; j++)
        {
            for(int k = i + 1; k < j; k++)
            {
                minx = min(minx, dis(a[cnt[i]], a[cnt[j]]) + dis(a[cnt[i]], a[cnt[k]]) + dis(a[cnt[j]], a[cnt[k]]));
            }
        }
    }
    return minx;
}
int main()
{
	ios::sync_with_stdio(0);
	cin.tie(0);cout.tie(0);
//	freopen(".in", "r", stdin);
//	freopen(".out", "w", stdout);
    cin >> T;
    for(int id = 1; id <= T; id++)
    {
    	cin >> n;
        for(int i = 1; i <= n; i++) cin >> a[i].x >> a[i].y;
        sort(a + 1, a + n + 1, cmp1);
        cout << "Case #" << id << ": " << fixed << setprecision(6) << solve(1, n) << "\n";
    }
    return 0;
}
```
:::
