纯人类智慧啊。但是强行二合一，差评。

第一个部分分纯送，先问 $[0,\,10^{18}]$ 然后根据最小最大值的开区间递归即可。

首先 $3n$ 这个限制太死了，我们不可能哪个地方带个 $\log V$ 或者 $\log n$ 这种东西。而且我们除了 $a_i$ 是非负整数且长度为 $n$ 之外一点信息都没有。

第一步你也只能问 $[0,\,10^{18}]$，不然可能第一步之后你啥信息都不知道，那就倒闭了。

于是只有了 $2n - 1$ 次询问，那基本啥也干不了啊。

发现知道了最小值和最大值，我们就有了一步鸽巢原理（注意到这个真需要不少观察力吧）。令最大值为 $mx$，最小值为 $mi$。

则我们有答案 $\ge \lceil \frac{mx - mi}{n - 1} \rceil$，这个是鸽巢原理。

我们令 $l \leftarrow \lceil \frac{mx - mi}{n - 1} \rceil$，考虑在值域上询问 $n - 1$ 个长度为 $l$ 的区间。第一个区间左端点是最小值，之后每个区间的左端点都是前一个区间的右端点 $+1$。

首先小于等于答案下界的显然不用考虑。

如果要大于这个答案的下界，那么两个相邻的数必定跨了至少一个区间端点。

然后画个图。

对于跨过一个区间端点的答案，显然就是这个端点右边区间的最小值减去左边区间的最大值。

当然有可能区间内没有点，那么就去掉它，把它旁边有点的区间看作相邻的。

这样就做完了。

操作代价：一个区间包含 $k$ 个点那么代价就是 $k + 1$，假设每个区间都恰好包含一个点，然后还有一个区间包含两个点。$n + 1 + 2(n - 1) + 1 = 3n$。

```cpp
#include <bits/stdc++.h>
#define X first
#define Y second
#define rep(i, a, b) for (int i = a; i <= b; i++)
#define per(i, a, b) for (int i = a; i >= b; i--)
#define pb push_back
#define mp make_pair
using namespace std;
typedef long long int ll;
using ull = unsigned long long int;
using pii = pair<int, int>;
using pli = pair<ll, int>;
using pq = priority_queue<int>;
using ld = double;
constexpr int maxn = 5e5 + 10, bs = 19260817, mod = 22309287, v = 501;
constexpr ll inf = 1e18;
extern "C" void MinMax(long long, long long, long long*, long long*);
extern "C" ll findGap(int, int);
/*
int n; ll a[maxn];
void MinMax(ll l, ll r, ll* x, ll* y) {
    *x = -1, * y = -1;
    rep(i, 1, n) if (l <= a[i] && a[i] <= r) {
        if (*x == -1 || *x > a[i]) *x = a[i];
        if (*y == -1 || *y < a[i]) *y = a[i];
    }
}
*/
ll a[maxn];
ll findGap(int C, int n) {
	ll ans = -1;
	if (C == 1) {
		a[0] = -1, a[n + 1] = inf + 10;
		rep(i, 1, (n + 1) / 2) MinMax(a[i - 1] + 1, a[n - i + 2] - 1, &a[i], &a[n - i + 1]);
		rep(i, 2, n) ans = max(ans, a[i] - a[i - 1]);
		return ans;
	}
    ll mi, mx; MinMax(0, inf, &mi, &mx);
    ll w = (mx - mi + n - 2) / (n - 1), pre = mi;
    for (ll l = mi + 1, r; l < mx; l += w) {
        r = min(l + w - 1, mx - 1); ll x, y; MinMax(l, r, &x, &y);
        if (pre != -1) ans = max(ans, x - pre);
        if (y != -1) pre = y;
    }
    ans = max(ans, mx - pre);
    return ans;
}
/*
int main() {
    scanf("%d", &n);
    rep(i, 1, n) scanf("%lld", &a[i]);
    //cout << findGap(1, n) << "\n";
    return 0;
}
*/
```
