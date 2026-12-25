## 思路
区间静态查询，考虑莫队。  
我们考虑当区间 $[l,r]$ 向左或向右扩展时加入数的贡献。我们设这个数为 $a$，区间内数的大小大于 $a$ 的数的和为  $rgw$，区间内比 $a$ 小的数的个数为 $xlw$，则 $a$ 产生的贡献为 $rgw+(xlw+1) \times a$。$xlw$ 和 $rgw$ 显然可以树状数组预处理加莫队二次离线来计算。不会莫队二次离线的可以去做一下[这道模板题](https://www.luogu.com.cn/problem/P4887)。  
同时本题中的莫队需要一个能够 $O(\sqrt{n})$ 修改，$O(1)$ 查询的数据结构来维护，可以考虑经典的值域分块。
## 代码
这里给出一个码风良好的代码。  
```cpp
#include <iostream>
#include <algorithm>
#include <cmath>
#include <cstring>
#include <vector>
#define ll long long 
#define pb push_back
#define len2 325
using namespace std;
ll n, m, len;

struct node { ll l, r, id, ans; };
struct node2 { ll l, r, id, op; };
bool operator <(node a, node b) {
	if (a.l / len != b.l / len)return a.l < b.l;
	if ((a.l / len) & 1)return a.r < b.r;
	return a.r > b.r;
}
node g[1000025];
vector<node2> ql[1000025];
vector<node2> qr[1000025];

ll ca[1000025];
ll cb[1000025];
ll ins1(ll x, ll y) {
	while (x >= 1) { ca[x] += y; x -= x & -x; }
	return 0;
}
ll gs1(ll x) {
	ll s = 0, i = x;
	while (i <= 1000025) { s += ca[i]; i += i & -i; }
	return s;
}
ll ins2(ll x, ll y) {
	ll i = x;
	while (i <= 1000025) { cb[i] += y; i += i & -i; }
	return 0;
}
ll gs2(ll x) {
	ll s = 0;
	while (x >= 1) { s += cb[x]; x -= x & -x; }
	return s;
}

ll a[500025], ans[500025];
ll sma[500025], smb[500025], smc[500025], smd[500025];
ll L[500025], R[500025], B[500025];
ll s1[500025], s2[500025], bs1[500025], bs2[500025];

int f1(ll i) {
	sma[i] = gs1(a[i] + 1);
	smb[i] = gs2(a[i] - 1);
	ins1(a[i], a[i]);
	ins2(a[i], 1);
	return 0;

}
int f2(ll i) {
	for (ll j = B[a[i]] + 1; j <= len2; j++)s1[j]++;
	for (ll j = 1; j <= B[a[i]] - 1; j++)s2[j] += a[i];
	for (ll j = a[i]; j <= R[B[a[i]]]; j++) bs1[j]++;
	for (ll j = L[B[a[i]]]; j <= a[i]; j++)bs2[j] += a[i];
	return 0;
}

int main() {
	cin >> n >> m;
	len = n / sqrt(m);
	if (!len)len++;
	for (ll i = 1; i <= n; i++)cin >> a[i];
	for (ll i = 1; i <= m; i++) {
		cin >> g[i].l >> g[i].r;
		g[i].id = i;
	}
	sort(g + 1, g + 1 + m);
	for (ll i = 1; i <= n; i++) {
		f1(i);
		smc[i] = smc[i - 1] + sma[i] + a[i] * (smb[i] + 1);
	}
	memset(ca, 0, sizeof(ca));
	memset(cb, 0, sizeof(cb));
	for (ll i = n; i >= 1; i--) {
		f1(i);
		smd[i] = smd[i + 1] + sma[i] + a[i] * (smb[i] + 1);
	} 
	ll nl = 1, nr = 0;
	for (ll i = 1; i <= m; i++) {
		ll l = g[i].l, r = g[i].r;
		if (nr < r) qr[nl - 1].pb({ nr + 1, r, i, -1 });
		if (nl > l) ql[r + 1].pb({ l, nl - 1, i, -1 });
		if (nr > r) qr[nl - 1].pb({ r + 1, nr, i, 1 });
		if (nl < l) ql[r + 1].pb({ nl, l - 1, i, 1 });
		g[i].ans = smc[r] - smc[nr] + smd[l] - smd[nl];
		nl = l; nr = r;
	}
	for (int i = 1; i <= len2; i++) {
		L[i] = R[i - 1] + 1;
		R[i] = L[i] + len2 - 1;
		for (ll j = L[i]; j <= R[i]; j++) B[j] = i;
	}
	for (ll i = 1; i <= n; i++) {
		f2(i);
		for (auto v : qr[i]) {
			ll l = v.l, r = v.r, id = v.id, op = v.op, sum = 0;
			for (int j = l; j <= r; j++) {
				ll t = a[j];
				sum += t * (s1[B[t - 1]] + bs1[t - 1]) + (s2[B[t + 1]] + bs2[t + 1]);
			}
			g[id].ans += op * sum;
			//cout << id << " " << op * sum << endl;
		}
	}
	memset(s1, 0, sizeof(s1));
	memset(s2, 0, sizeof(s2));
	memset(bs1, 0, sizeof(bs1));
	memset(bs2, 0, sizeof(bs2));
	for (ll i = n; i >= 1; i--) {
		f2(i);
		for (auto v : ql[i]) {
			ll l = v.l, r = v.r, id = v.id, op = v.op, sum = 0;
			for (ll j = l; j <= r; j++) {
				ll t = a[j];
				sum += t * (s1[B[t - 1]] + bs1[t - 1]) + (s2[B[t + 1]] + bs2[t + 1]);
			}
			g[id].ans += op * sum;
		}
	}
	for (ll i = 1; i <= m; i++) {
		g[i].ans += g[i - 1].ans;
		ans[g[i].id] = g[i].ans;
	}
	for (ll i = 1; i <= m; i++) {
		cout << ans[i] << '\n';
	}
	return 0;
}
```
