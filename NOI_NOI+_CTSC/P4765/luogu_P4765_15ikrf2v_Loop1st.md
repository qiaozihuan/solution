提供一个爆标做法，可以过 $\mathcal{O}(n \log n \log V)$, 思路源自 @A_zjzj.

首先同样的，要按 $v_i$ 升序排序，然后考虑二分答案，这里不同的是，要记的是当前选择的物品最多能抵挡多少次魔法使得答案仍然满足二分的大小，那么反悔贪心，遇到不能的，可以把前面的一个换掉，显然不劣。

有一些细节，比如 int128.

~~~cpp
#include <bits/stdc++.h>
using namespace std;
typedef long long ll;
typedef pair<ll, ll> pll;
const int N = 2e5 + 10, mod = 998244353;
template<typename T>
void dbg(const T &t) { cerr << t << endl; }
template<typename Type, typename... Types>
void dbg(const Type& arg, const Types&... args) {
    #ifdef ONLINE_JUDGE
        return ;
    #endif
    cerr << arg << ' ';
    dbg(args...);
}
#define fi first
#define se second
int T, n, m;
pll a[N];
bool cmp(const pll &A , const pll &B) {
	return A.se < B.se;
}
bool check(ll x) {
	int cnt = 0;
	__int128 sum = 0;
	priority_queue<ll>q;
	for (int i = 1; i <= n; i++) {
		if (a[i].se - a[i].fi - sum >= x) {
			cnt++;
			sum += a[i].fi;
			q.push(a[i].fi);
		} else {
			if (!q.empty() && q.top() > a[i].fi) {
				sum -= q.top() - a[i].fi;
				q.pop();
				q.push(a[i].fi);
			}
		}
	}
	return cnt > m;
}
int main() {
    ios::sync_with_stdio(false); cin.tie(0); cout.tie(0);
	cin >> T;
	while (T--) {
		cin >> n >> m;
		for (int i = 1; i <= n; i++) cin >> a[i].se >> a[i].fi; // 顺序与一般不同
		sort(a + 1, a + n + 1, cmp);
		ll L = 0, R = 1e18 + 1e10; // 这里如果写 1e18 + 1 要改成 (ll)1e18 + 1 否则精度问题会识别成 1e18
		while (L + 1 < R) {
			ll mid = (L + R) >> 1;
			if (check(mid)) L = mid;
			else R = mid;
		}
		cout << L << '\n';
	}
    return 0;
}
~~~
