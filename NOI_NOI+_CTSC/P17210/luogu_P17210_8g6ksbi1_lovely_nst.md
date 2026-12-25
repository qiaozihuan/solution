先看[削弱版](https://www.luogu.com.cn/problem/CF868F)的做法，对于每一层都跑一次决策单调性分治，由于层级间没有后效性，因此可以直接计算。但是本题没了 $k$ 个区间的限制，直接转移无法使用分治计算。

于是考虑 cdq 分治，在分治区间 $\left[l,r\right]$ 的时候，先向下分治区间 $\left[l,mid\right]$，然后计算区间 $\left(mid,r\right]$ 的转移点在区间 $\left[l,mid\right]$ 时的答案。由于满足决策单调性，可以使用分治计算，即每次 cdq 分治都跑一次决策单调性分治，之后再分治区间 $\left(mid,r\right]$。时间复杂度 $O(n\log^2 n)$，常数小可以通过。具体实现见代码。

:::success[AC Code]
```cpp
#include <bits/stdc++.h>
#define int long long
using namespace std;
const int N = 5e5 + 5 , inf = 1e18 + 7;
int n;
int f[N];
int cnt[N] , a[N] , b[N] , L = 1 , R = 0;
int ans = 0;
int calc (int l , int r)
{
	while (L > l) cnt[a[-- L]] ++ , ans += cnt[a[L]] - 1;
	while (L < l) ans -= cnt[a[L]] - 1 , cnt[a[L ++]] --;
	while (R < r) cnt[a[++ R]] ++ , ans += cnt[a[R]] - 1;
	while (R > r) ans -= cnt[a[R]] - 1 , cnt[a[R --]] --;
	return ans + b[r];
}
int p;
void solve (int pl , int pr , int l , int r)
{
	if (pl > pr || l > r) return ;
	int mid = l + r >> 1;
	int pos = 0 , mn = inf;
	for (int i = pl;i <= pr && i < mid;i ++)
	{
		int w = f[i] + calc (i + 1 , mid);
		if (mn > w) mn = w , pos = i;
	}
	f[mid] = min (mn , f[mid]);
	solve (pl , pos , l , mid - 1);
	solve (pos , pr , mid + 1 , r);
}
void cdq (int l , int r)
{
	if (l >= r) return ;
	int mid = l + r >> 1;
	cdq (l , mid);
	solve (l , mid , mid + 1 , r);
	cdq (mid + 1 , r);
}
signed main ()
{
	ios::sync_with_stdio (0);
	cin.tie (0) , cout.tie (0);
	cin >> n;
	for (int i = 1;i <= n;i ++) cin >> a[i];
	for (int i = 1;i <= n;i ++) cin >> b[i];
	f[0] = 0;
	for (int i = 1;i <= n;i ++) f[i] = inf;
	cdq (0 , n);
	for (int i = 1;i <= n;i ++) cout << f[i] << ' ';
	return 0;
}
```
:::
