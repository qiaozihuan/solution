直接算中位数貌似不太好做，干脆直接先 $\mathcal O(nm)$ 枚举中位数为第 $x$ 个人选第 $y$ 个位置得到的时间 $\dfrac{a_y}{b_x}$（相等时再按照 $x$ 为第二关键字、$y$ 为第三关键字排序），这样就要求有 $\dfrac{m-1}2$ 个三元组 $\left(\dfrac{a_j}{b_i},i,j\right)$ 在当前我们选定的三元组 $\left(\dfrac{a_y}{b_x},x,y\right)$ 前面，可以背包做：设第 $i$ 个人有 $w_i$ 个三元组在当前三元组前面，答案即为 $[z^{(m-1)/2}]((n-w_x)+w_xz)^{-1}\cdot\displaystyle\prod_{i=1}^m((n-w_i)+w_iz)$，每次重新做，总时间复杂度为 $\mathcal O(n^2m^2)$。

将三元组排序后，每次更新 $w_i$ 时，相当于给答案乘上了 $\dfrac{(n-w_i-1)+(w_i+1)z}{(n-w_i)+w_iz}$，可以直接使用回退背包求解，单次修改 $\mathcal O(m)$，而 $w_i$ 的总的增加次数是 $\mathcal O(nm)$ 的，因此总时间复杂度为 $\mathcal O(nm^2)$。

```cpp
#include <bits/stdc++.h>
using namespace std;
#define il inline
typedef long long ll;
constexpr int N = 505, p = 1e9 + 7;
il void mod(int &x) { x -= x >= p ? p : 0; }
il int qpow(int a, int b) { int c = 1; while (b) { if (b & 1) c = (ll)c * a % p; a = (ll)a * a % p, b >>= 1; } return c; }
int n, m, _m, t, ans, a[N], b[N], w[N], f[N];
struct node { int i, j; } c[N * N];
il bool cmp(node x, node y) { return (ll)a[x.j] * b[y.i] < (ll)a[y.j] * b[x.i]; }
il void ins(int w0, int w1) { for (int i = m; ~i; i--) f[i] = ((ll)w0 * f[i] + (i ? (ll)w1 * f[i - 1] : 0)) % p; }
il void del(int w0, int w1) {
	if (w0) {
		int iv = qpow(w0, p - 2), w = (ll)w1 * iv % p;
		for (int i = 0; i <= m; i++) f[i] = (ll)f[i] * iv % p;
		for (int i = 1; i <= m; i++) mod(f[i] += p - (ll)w * f[i - 1] % p);
	} else {
		int iv = qpow(w1, p - 2);
		for (int i = 0; i < m; i++) f[i] = (ll)f[i + 1] * iv % p; f[m] = 0;
	}
}
int main() {
	// freopen("assgin.in", "r", stdin), freopen("assgin.out", "w", stdout);
	ios::sync_with_stdio(0), cin.tie(0), cout.tie(0);
	cin >> n >> m, _m = m >> 1;
	for (int i = 1; i <= n; i++) cin >> a[i], a[i] = -a[i];
	for (int i = 1; i <= m; i++) cin >> b[i];
	for (int i = 1; i <= m; i++) for (int j = 1; j <= n; j++) c[++t] = {i, j};
	sort(c + 1, c + 1 + t, cmp), f[0] = qpow(n, m);
	for (int _ = 1; _ <= t; _++) {
		int i = c[_].i, j = c[_].j;
		del(n - w[i], w[i]), ans = (ans + (ll)f[_m] * a[j] % p * qpow(b[i], p - 2)) % p;
		w[i]++, ins(n - w[i], w[i]);
	}
	cout << (ll)ans * qpow(n, p - 1 - m) % p;
}
/*
枚举第 i 个人取第 j 个位置是中位数（第 ceil(m / 2) 小）
那么需要恰好有 floor(m / 2) 个 a / b 不大于它
这个可以用背包状物做掉，复杂度是 O(n^4) 的
具体地说，f[s] ←f[s] * count(a[.] / b[k] > a[j] / b[i]) + f[s - 1] * count(a[.] / b[k] <= a[j] / b[i])？
考虑优化？把转移的 OGF 写出来，是 Π((n - w) + wx) 的形式
然后呢 w 会有若干次修改，这个用回退背包可以做到单次 O(n)
但怎么保证 w 的修改次数呢？把 (i, j) 按照 a[j] / b[i] 从小到大排序
这样 w 只会从小变大，这样复杂度就是 O(n^3) 的了 OwO
唉花了一个多小时才过完大样例，没救了 QwQ
*/
```
