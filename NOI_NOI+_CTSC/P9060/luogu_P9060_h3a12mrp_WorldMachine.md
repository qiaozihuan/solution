枚举素数算贡献，对于素数 $p$，设其在区间中出现 $\text{cnt}_p$ 次，其贡献即为 $p^{2^{\text{cnt}_p}-1}$。

对于 $p\le\sqrt V$，这类素数只有 $\mathcal O\left(\dfrac{V}{\log V}\right)$ 个，形如 $p^x$ 的数也只有 $\mathcal O(\sqrt V)$ 个，对于每个 $p^x$ 花一个 $\mathcal O(n+m)$ 的时间求解。具体地说，维护一个前缀和数组表示 $p^x$ 的倍数有哪些，这样可以 $\mathcal O(1)$ 获取 $[l,r]$ 内 $p^x$ 的倍数个数。由于求幂只准 $\mathcal O(1)$，需要预处理光速幂。

对于 $p>\sqrt V$，好处在于不用考虑 $p^2,p^3,\dots$ 的贡献，并且这样的数加起来之多也只会出现 $n$ 次，预处理出 $p,p^2,p^4,\dots,p^{2^{\text{cnt}_p}}$，这些加起来也只是 $\mathcal O(n)$ 的。发现如果只维护当前答案 $\text{tmpmul}$，莫队转移的时候难以删除，故再维护一个 $\text{tmpinv}$，删除时更新它即可。

视 $n,m,V$ 同级，故时间复杂度为 $\mathcal O(n\sqrt n)$。

```cpp
#include <bits/stdc++.h>
using namespace std;
typedef long long ll;
const int N = 100005, p = 998244353, V = 1e5, B = 320, B1 = 31600;
int n, m, a[N], ans[N], tot, pri[N], pow2[N], sum[N], Pow1[B1], Pow2[B1], blk[N], cnt[N], vec[N], L[N], len, buc[N], tmpmul = 1, tmpinv = 1;
bool vis[N];
struct node { int id, l, r; } q[N];
int qpow(int a, int b) {
	int c = 1;
	while (b) {
		if (b & 1) c = (ll)c * a % p;
		a = (ll)a * a % p, b >>= 1;
	}
	return c;
}
void sieve(int n) {
	for (int i = 2; i <= n; i++) {
		if (!vis[i]) pri[++tot] = i;
		for (int j = 1; j <= tot && i * pri[j] <= n; j++) {
			vis[i * pri[j]] = 1;
			if (!(i % pri[j])) break;
		}
	}
}
bool cmp(const node &a, const node &b) {
	return blk[a.l] == blk[b.l] ? (a.r == b.r ? 0 : (blk[a.l] & 1) ^ (a.r < b.r)) : a.l < b.l;
}
void add(int x) { if (x > 1) tmpmul = (ll)tmpmul * vec[L[x] + (buc[x]++)] % p; }
void del(int x) { if (x > 1) tmpinv = (ll)tmpinv * vec[L[x] + (--buc[x])] % p; }
int main() {
	ios::sync_with_stdio(0);
	cin.tie(0), cout.tie(0);
	cin >> n >> m;
	for (int i = 1; i <= n; i++) cin >> a[i];
	for (int i = 1; i <= m; i++) cin >> q[i].l >> q[i].r, q[i].id = i, ans[i] = 1;
	sieve(V);
	pow2[0] = 1;
	for (int i = 1; i <= n; i++) pow2[i] = (pow2[i - 1] << 1) % (p - 1);
	for (int i = 1; pri[i] <= B; i++) {
		Pow1[0] = Pow2[0] = 1;
		for (int j = 1; j < B1; j++) Pow1[j] = (ll)Pow1[j - 1] * pri[i] % p;
		Pow2[1] = (ll)Pow1[B1 - 1] * pri[i] % p;
		for (int j = 1; j < B1; j++) Pow2[j] = (ll)Pow2[j - 1] * Pow2[1] % p;
		for (int j = pri[i]; j <= V; j *= pri[i]) {
			for (int k = 1; k <= n; k++) sum[k] = sum[k - 1] + !(a[k] % j);
			for (int k = 1, pwp; k <= m; k++) {
				pwp = pow2[sum[q[k].r] - sum[q[k].l - 1]] - 1;
				ans[k] = (ll)ans[k] * Pow1[pwp % B1] % p * Pow2[pwp / B1] % p;
			}
		}
	}
	for (int i = 1; pri[i] <= B; i++) {
		for (int j = 1; j <= n; j++) while (!(a[j] % pri[i])) a[j] /= pri[i];
	}
	for (int i = 1; i <= n; i++) if (a[i] > 1) cnt[a[i]]++;
	for (int i = 2; i <= V; i++) {
		if (cnt[i]) {
			vec[L[i] = ++len] = i;
			for (int j = 1; j < cnt[i]; j++) len++, vec[len] = (ll)vec[len - 1] * vec[len - 1] % p;
		}
	}
	for (int i = 1; i <= n; i++) blk[i] = (i - 1) / B + 1;
	sort(q + 1, q + 1 + m, cmp);
	for (int i = 1, l = 1, r = 0; i <= m; i++) {
		while (l > q[i].l) add(a[--l]);
		while (r < q[i].r) add(a[++r]);
		while (l < q[i].l) del(a[l++]);
		while (r > q[i].r) del(a[r--]);
		ans[q[i].id] = (ll)ans[q[i].id] * tmpmul % p * qpow(tmpinv, p - 2) % p;
	}
	for (int i = 1; i <= m; i++) cout << ans[i] << '\n';
}
```
