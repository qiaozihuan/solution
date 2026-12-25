肯定要放到图上考虑。对于每个 $1 \le i \le n$，连边 $i \rightarrow p_i$，得到图 $P$，连边 $i \rightarrow a_i$，得到图 $A$。题意转化为，对于图 $P$ 上的每条边 $i \rightarrow p_i$，图 $A$ 中要么包含 $i \rightarrow p_i$，要么包含 $p_i \rightarrow i$。

将图 $P$ 视作无向图，则可以理解为，图 $A$ 需要完全覆盖图 $P$。由于 $a$ 是排列，图 $A$ 中所有节点的出入度 $= 1$。据此可以判断，图 $P$ 中所有节点的度数 $\le 2$。不满足此条件，则答案为 $0$。

我们发现，这是一个很严格的限制。这意味着，图 $P$ 中只有三种形态的连通块：

- 长度 $\le 2$ 的环，以下简称「短环」。
- 长度 $\ge 3$ 的环，以下简称「长环」。
- 链。

对着这个形态计数，考虑怎么确定图 $A$。首先，图 $P$ 是无向图，而图 $A$ 是有向图，因此需要定向；其次，$a$ 是排列，图 $A$ 一定由若干个环组成，因此需要将图 $P$ 中的连通块拼成若干个环。

- 对于短环，只有 $1$ 种定向，拼接时无需考虑。方案数为 $1$。
- 对于长环，有 $2$ 种定向，拼接时无需考虑。记共有 $c_1$ 个长环，方案数为 $2^{c_1}$。
- 对于链，有 $2$ 种定向，拼接时，需将链拼成环。记共有 $c_2$ 条链，方案数为 $2^{c_2} \cdot c_2!$。

然而这样做会算重。问题在于二元环。对于长度为 $1$ 的链（以下简称「短链」），无论如何定向，只要拼接时将短链首尾连接，得到的二元环就是本质相同的。记共有 $c_3$ 条短链，钦定其中 $i$ 条首尾连接形成二元环，方案数为 $\binom{c_3}{i} \cdot 2^{c_2-i} \cdot (c_2-i)!$。容斥一下，即可做到不重不漏。

答案为

$$2^{c_1} \cdot \sum\limits_{i=0}^{c_3}\left((-1)^i \cdot \binom{c_3}{i} \cdot 2^{c_2-i} \cdot (c_2-i)!\right)$$

复杂度 $O(n)$。

:::success[Code (688 ms / 85.61 MB)]{open}

```cpp
#include <bits/stdc++.h>
using namespace std;
typedef long long ll;
const int MAXN = 1e6 + 10;
const int MOD = 998244353;
vector <int> adj[MAXN];
bool vis[MAXN];
int p[MAXN], deg[MAXN], n;
ll p2[MAXN], fac[MAXN], inv[MAXN];
ll qpow(ll x, ll y){
	ll res = 1;
	while (y){
		if (y & 1){
			res = res * x % MOD;
		}
		x = x * x % MOD;
		y >>= 1;
	}
	return res;
}
void init(){
	p2[0] = fac[0] = inv[0] = 1;
	for (int i = 1; i <= n; i++){
		p2[i] = p2[i - 1] * 2 % MOD;
		fac[i] = fac[i - 1] * i % MOD;
	}
	inv[n] = qpow(fac[n], MOD - 2);
	for (int i = n - 1; i >= 1; i--){
		inv[i] = inv[i + 1] * (i + 1) % MOD;
	}
	return;
}
ll C(int x, int y){
	if (y > x || y < 0){
		return 0;
	}
	return fac[x] * inv[y] % MOD * inv[x - y] % MOD;
}
signed main(){
	ios::sync_with_stdio(false);
	cin.tie(0);
	cout.tie(0);
	cin >> n;
	for (int i = 1; i <= n; i++){
		cin >> p[i];
		if (p[i] == i){
			continue;
		}
		if (p[p[i]] == i && i > p[i]){
			continue;
		}
		deg[i]++;
		deg[p[i]]++;
		adj[i].push_back(p[i]);
		adj[p[i]].push_back(i);
	}
	for (int i = 1; i <= n; i++){
		if (deg[i] >= 3 || (p[i] == i && deg[i] >= 1)){
			cout << 0 << "\n";
			return 0;
		}
	}
	int cnt1 = 0, cnt2 = 0, cnt3 = 0;
	for (int i = 1; i <= n; i++){
		if (vis[i] || !deg[i]){
			continue;
		}
		int len = 0, tot = 0;
		queue <int> q;
		q.push(i);
		vis[i] = true;
		while (!q.empty()){
			int u = q.front();
			q.pop();
			len++;
			tot += deg[u];
			for (int v : adj[u]){
				if (!vis[v]){
					q.push(v);
					vis[v] = true;
				}
			}
		}
		if (len == tot / 2){
			cnt1++;
		}
		else if (len == tot / 2 + 1){
			cnt2++;
			if (tot / 2 == 1){
				cnt3++;
			}
		}
	}
	init();
	ll ans = 0;
	for (int j = 0; j <= cnt3; j++){
		ll t = C(cnt3, j) * fac[cnt2 - j] % MOD * p2[cnt2 - j] % MOD;
		if (j & 1){
			ans = (ans - t + MOD) % MOD;
		}
		else{
			ans = (ans + t) % MOD;
		}
	}
	ans = ans * p2[cnt1] % MOD;
	cout << ans << "\n";
	return 0;
}
```

:::
