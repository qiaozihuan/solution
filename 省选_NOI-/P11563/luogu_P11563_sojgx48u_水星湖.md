好题。限制就是排列第 $i$ 个数是 $p_i$ 或者第 $p_i$ 个数是 $i$ 要满足至少一个。建出一个图，将 $i$ 和 $p_i$ 连无向边。我们是 $i$ 和 $p_i$ 连边的，考虑题目的限制，我们可以规定如果定向之后是 $x\to y$，那么 $a_x=y$，因此，忽略掉重边，相当于我们要给这张图的边定向。这样这张图的度数就有了要求，显然每个点应该出度入度都至多为 $1$，否则不满足排列的要求。

出度入度都至多为 $1$ 是个很关键的性质。考虑到这张图最多 $n$ 条边，那么这张图一定是由若干环，链，带着一个自环的孤立点构成。显然你给所有孤立点的自环定向的方案是 $1$，给环定向的方案数是 $2^{\text {环的个数}}$。于是只需要考虑链怎么搞。我们可以先把链按照某种顺序连接然后考虑翻转若干个链。设有 $x$ 个链，不考虑链内部的顺序，将每条链的第一个数连到一条链的最后一个数，形成若干个环，和置换类似的，方案数是 $x!$。考虑到内部定向的方案数，就是 $x! 2^x$。但是发现二元环翻转之后没有变化，所以一种方案应该是有 $2^{x-\text{二元环个数}}$ 种链内部的定向方案。但是不同连的方案二元环个数不同啊？显然不能枚举每个方案，因此你考虑枚举二元环的个数，设有 $y$ 个链长度是 $2$，那么这些链单独拿出来的时候就会变成二元环。但是会算重，考虑容斥，还是枚举二元环个数。方案数是 $\sum_{i=0}^y(-1)^i \binom{y}{i}(x-i)!2^{x-i}$。

最终答案就是把这三部分乘起来。

::::info[code]
```cpp
#include <bits/stdc++.h>
using namespace std;

namespace z {
#define int long long
#define fi first
#define se second
#define pii pair<int, int>
const int N = 1e6 + 5, mod = 998244353;
int a[N], d[N];
vector<int> p[N];
bool vis[N];
int fac[N], inv[N];
int qpow(int a, int b) {
	int res = 1;
	while(b) {
		if(b & 1) res = res * a % mod;
		b >>= 1;
		a = a * a % mod;
	}
	return res;
}
int C(int n, int m) {
	if(n < 0 || m < 0 || n < m) return 0;
	return fac[n] * inv[m] % mod * inv[n - m] % mod;
}
int len;
void dfs(int u) {
	vis[u] = 1; len++;
	for(int v : p[u]) {
		if(vis[v]) continue;
		dfs(v);
	}
}
void main() {
    ios::sync_with_stdio(false);
    cin.tie(nullptr); cout.tie(nullptr);
	int n; cin >> n;
	fac[0] = 1;
	for(int i = 1; i <= n; i++) fac[i] = fac[i - 1] * i % mod;
	for(int i = 0; i <= n; i++) inv[i] = qpow(fac[i], mod - 2);
	for(int i = 1; i <= n; i++) {
		int x; cin >> x; a[i] = x;
		if(a[x] == i && i != x) continue;
		d[x]++, d[i]++;
		p[i].push_back(x);
		p[x].push_back(i);
	}
	if(*max_element(d + 1, d + n + 1) > 2) return cout << 0 << '\n', void();
	int cntcyc = 0, x = 0, y = 0;
	for(int i = 1; i <= n; i++) {
		if(vis[i] || d[i] == 2) continue;
		int len = 2;
		int j = p[i][0];
		vis[i] = vis[j] = 1;	
		if(i == j) continue;
		while(d[j] != 1) {
			len++;
			for(int v : p[j]) if(!vis[v]) j = v;
			vis[j] = 1;
		}
		if(len == 2) y++;
		x++;
	}
	for(int i = 1; i <= n; i++) if(!vis[i]) len = 0, dfs(i), cntcyc += len != 1;
	int ans = qpow(2, cntcyc);
	int tmp = 0;
	for(int i = 0; i <= y; i++) {
		tmp += C(y, i) * fac[x - i] % mod * qpow(2, x - i) % mod * qpow(-1, i) % mod;
		tmp %= mod;
	}
	cout << (ans * tmp % mod + mod) % mod << '\n';
}

#undef int

}

int main() {
    z::main();
    return 0;
}
```

::::
