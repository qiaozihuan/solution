**题目大意：** 给定 $n$ 和非负整数可重集 $a$。求 $\sum{\varphi(\sum\limits_{b \subseteq a \wedge \forall b_i,\,b_j,\,b_i \text{and} b_j = 0} b + 1)}$。其中 $\text{and}$ 代表二进制意义下的位与。

------------

合法的子序列中任意两数的 $\text{and}$ 为零，代表每一位上都只有有一个子序列中的数，满足这一位是 $1$。

对合法子序列中的所有数求和，不会产生任何进位，所以子序列和 $\le 2^{18}$。同理，我们可以将求和看作求位或。

我们可以直接暴力枚举所有可能的和。

设 $f_i$ 表示和为 $i$ 时有多少合法子序列。

考虑 $f_i$ 必然是由 $j < i$ 且 $j$ 是 $i$ 的子集的 $f_j$ 转移过来。

设 $a$ 中值为 $i$ 的数有 $c_i$ 个，则 $f_i \leftarrow f_i + f_{i \backslash j} \times c_j$。

零可以任意选择，最终答案要乘上 $2^{c_0}$。

对于时间复杂度，显然对于 $i$，枚举其子集的复杂度是 $2^{\text{popcnt}(i)}$ 级别的，所以当 $n$ 位的二进制位中有 $i$ 个 $1$ 的时候，对时间复杂度的贡献是 $\binom{n}{i} \times 2^i$。$\sum_{i = 0}^{n}\binom{n}{i} \times 2^i = (2 + 1)^n = 3^n$。

时间复杂度 $\Theta(3^{\log_2({\max\{a\}})})$，大概是 $3^{18}$ 级别的，可以稳过。

注意到转移式很像子集卷积的式子，但不会，等学会了再补吧。

```cpp
#include <bits/stdc++.h>
#define re register
using namespace std;
typedef long long int ll;
const int maxn = 1e6 + 10;
const ll mod = 1000000007LL;
const ll inf = 1145141919810LL;
ll f[maxn], a[maxn]; int n;
int vis[maxn], p = 0; ll pri[maxn], phi[maxn];
void init() {
	for (int i = 2; i <= (1 << 18) + 1; i++) {
		if (!vis[i]) pri[++p] = i, phi[i] = i - 1;
		for (int j = 1; i * pri[j] <= (1 << 18) + 1; j++) {
			vis[i * pri[j]] = 1;
			if (i % pri[j] == 0) { phi[i * pri[j]] = phi[i] * pri[j]; break; }
			else phi[i * pri[j]] = phi[i] * (pri[j] - 1);
		}
	}
}
ll cnt[maxn];
int main() {
	scanf("%d", &n); init();
	for (int i = 1; i <= n; i++) scanf("%lld", &a[i]), ++cnt[a[i]]; f[0] = 1;
	for (int i = 1; i < (1 << 18); i++) {
		for (re int j = i; j; j = (j - 1) & i) {
			if (j < (i ^ j)) break;
			f[i] = f[i] + f[i ^ j] * cnt[j];
		}
		f[i] %= mod;
		//if (f[i]) cout << i << " " << f[i] << "\n";
	}
	ll ans = 1;
	for (int i = 1; i < (1 << 18); i++) ans = (ans + f[i] * phi[i + 1] % mod) % mod;
	while (cnt[0]--) ans = (ans << 1) % mod;
	printf("%lld\n", ans);
	return 0;
}
```
