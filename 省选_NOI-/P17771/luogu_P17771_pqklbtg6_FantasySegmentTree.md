n 届学长 luanmenglei 出的绝世好题。

考虑转化为差分（异或）。也就是将 $p$ 位置的差分 $+1$，$(p+k) \bmod n$ 位置的差分 $-1$。那么通过 $p \to (p+k) \bmod n$ 的边，我们就可以连出 $\gcd(n, k)$ 个环。一次区间加相当于改变一个环上面相邻的两个数，目标是将每个环上面的数差分全部变成 $0$（否则一定有亮暗两种状态），并保证每个环上的数真实值都是 $0$。

当 $n \leq 2 \times 10^5$ 时，先提出每个环的所有点，然后考虑将环上相邻的差分为 $1$ 的位置进行配对（这样一定最优），发现只有 $2$ 种配对方案。对于两个相邻的 $1$，下标分别为 $(i,j)$。要先第 $i$ 个位置的的 $1$ 一直往后推，推到 $j-1$，再将 $j-1$ 和 $j$ 一起变成 $0$，这样的代价是 $(j-i) \bmod n$。因此一种配对方案的代价为所有对在有向环上距离的总和。

接下来考虑如何处理另一个限制：每个环上的数真实值都是 $0$。我们可以首先选一个点，例如选 $n-1$，不妨设 $a_{n-1}=0$，那么我们可以强制对 $n-1$ 进行操作的次数为偶数，从而让 $n-1$ 这个位置最后仍然是 $0$，那么所有位置就都是 $0$ 了。可以考虑把不断 $+k$ 的过程画在数轴上，从第一个点开始，每一次越过 $tn-1$ 这个点的时候就是 $\lfloor\dfrac{now}{n}\rfloor$ 发生变化的时候。那么在 $x$ 和 $y$ 之间自然就有 $\lfloor \dfrac{y}{n}\rfloor - \lfloor \dfrac{x}{n}\rfloor$ 次变化。于是可以将每个环的最优解操作 $n-1$ 这个位置的次数加起来，如果是奇数，就需要调整，记录一下代价，并进行调整即可。

当 $n$ 变成 $10^9$ 的时候并没有什么区别，只是不能将环上的所有点全部存进去。但是你会发现差分为 $1$ 的点只有区间的开头和末尾至多 $2m$ 个，这是可以维护的。可以通过 Exgcd 求出这些点在环上的位置，然后将这些点取出来进行刚才一样的操作，就解决了这道题。

```cpp
#include <bits/stdc++.h>
#define inf 1000000000000000000
using namespace std;

typedef long long ll;

ll T, n, k, m, g, invk, rr, len, tot;

map <int, int> mp;

struct node {
	ll l, r;
}p[200005];

struct nde {
	ll id, cnt, ans;
	vector <int> vec;
}q[400005];

ll Exgcd(ll a, ll b, ll &x, ll &y) {
	if(b == 0) {
		x = 1, y = 0;
		return a;
	}
	ll rr = Exgcd(b, a % b, x, y);
	ll t = x;
	x = y;
	y = t - (a / b) * y;
	return rr;
}


int main() {
//	system("fc lights.out lights4.ans");
//	freopen("lights5.in", "r", stdin);
//	freopen("lights.out", "w", stdout);
	ios::sync_with_stdio(false);
	cin.tie(0), cout.tie(0);
	cin >> T;
	while(T--) {
		cin >> n >> k >> m;
		g = Exgcd(n, k, rr, invk);
		invk = (invk % n + n) % n;
		len = n / g;
		for(ll i = 1; i <= m; i++) cin >> p[i].l >> p[i].r;
		p[0].r = p[m].r, p[m + 1].l = p[1].l;
		for(ll i = 1; i <= m; i++) {
			ll tl = p[i].l % g, tr = p[i].r % g;
			if(p[i].l != p[i - 1].r) {
				if(!mp.count(tl)) mp[tl] = ++tot, q[tot].id = tl;
				q[mp[tl]].vec.push_back(p[i].l / g * invk % len);
			}
			if(p[i].r != p[i + 1].l) {
				if(!mp.count(tr)) mp[tr] = ++tot, q[tot].id = tr;
				q[mp[tr]].vec.push_back(p[i].r / g * invk % len);
			}
		}
		ll flag = 0, cnt = p[m].r == n, ans = 0, minn = inf;
		for(ll i = 1; i <= tot; i++) {
			ll siz = q[i].vec.size();
			sort(q[i].vec.begin(), q[i].vec.end());
			if(siz & 1) {
				flag = 1;
				break;
			}
			for(ll j = 0; j < siz; j += 2) {
				q[i].cnt += (q[i].id + q[i].vec[j + 1] * k) / n - (q[i].id + q[i].vec[j] * k) / n;
				q[i].ans += q[i].vec[j + 1] - q[i].vec[j];
			}
			if(q[i].ans > len - q[i].ans) q[i].ans = len - q[i].ans, q[i].cnt = (k / g) - q[i].cnt;
			ans += q[i].ans, cnt += q[i].cnt;
			if((k / g) & 1) minn = min(minn, len - 2 * q[i].ans);
		}
		if(flag) { cout << "-1\n"; }
		else if(cnt & 1) {
			if(minn == inf) cout << "-1\n";
			else cout << ans + minn << "\n";
		}
		else cout << ans << "\n";
		for(ll i = 0; i <= m + 1; i++) p[i].l = p[i].r = 0;
		for(ll i = 1; i <= tot; i++) q[i].id = q[i].cnt = q[i].ans = 0, q[i].vec.clear();
		n = k = m = g = invk = rr = len = tot = 0;
		mp.clear();
	}
	return 0;
}
```
