[再见，头奖！](https://www.bilibili.com/video/BV1754y1y7JY)

建议把 NOIP 2026 T4 拉黑了，然后在 T3 前面插入这道！[火大]

首先有一个好笑的事是，$\sum k\le22$，所以最多只有 $22$ 种字符不是棍木，只存 $k_i>0$ 的就够了。

然后就是经典的赠券收集问题（重返现世），只不过这里 $k_i$ 可能 $>1$。

应该还是能大力 min-max 容斥做掉，这里介绍一个更加暴力美学的方法——泊松化。

作弊，把时间变成连续流动的，然后本来是每秒固定按一次回车，现在闭上眼睛乱按，但保证平均每秒按一次。

由泊松分裂，这时每个字符变成独立的了。

根据泊松过程的基础公式，在时刻 $t$，字符 $i$ 达标的概率为：
$$
P(\text{done}(i))=1-\text{e}^{-p_it}\sum_{j=0}^{k_i-1}\dfrac{(p_it)^j}{j!}
$$
时刻 $t$ 未中奖的概率为：
$$
\begin{aligned}
P(\neg\text{jackpot}(t))&=1-\prod_{i=1}^nP(\text{done}(i))\\
&=1-\prod_{i=1}^n\left(1-\text{e}^{-p_it}\sum_{j=0}^{k_i-1}\dfrac{(p_it)^j}{j!}\right)
\end{aligned}
$$
有 $\mathbb E[T]=\displaystyle\int_0^{+\infty}P(\neg\text{jackpot}(t))\text{d}t$。

将乘积展开后，每项都是 $kt^C\text{e}^{-Pt}$ 的形式。

由 Gamma 函数积分公式：$\displaystyle\int_0^{+\infty}t^C\text{e}^{Pt}\text{d}t=\dfrac{C!}{P^{C+1}}$，DFS 出乘积的每项后直接累加答案即可。

使用线性求逆元，时间复杂度 $\mathcal O(2^K)$，为了避免空间存不下，攒了一定量之后就统一跑一次线性求逆元。

```cpp
#include <bits/stdc++.h>
using namespace std;
#define il inline
typedef long long ll;
const int P = 1e9 + 7;
il int qpow(int a, int b) {
	int c = 1;
	for (; b; a = (ll)a * a % P, b >>= 1)
		if (b & 1) c = (ll)c * a % P;
	return c;
}
il int inv(int a) { return qpow(a, P - 2); }
int n, id[22], k[22], a[22], b[22], p[22];
int fc[23], ifc[23], w[22][22];
const int S = 1 << 15;
int ct, bw[S], bp[S], pbp[S], ans;
il void Flush() {
	if (!ct) return;
	pbp[0] = bp[0];
	for (int i = 1; i < ct; i++)
		pbp[i] = (ll)pbp[i - 1] * bp[i] % P;
	int iv = inv(pbp[ct - 1]);
	for (int i = ct - 1; i; i--) {
		ans = (ans + (ll)bw[i] * iv % P * pbp[i - 1]) % P;
		iv = (ll)iv * bp[i] % P;
	}
	ans = (ans + (ll)bw[0] * iv) % P;
	ct = 0;
}
void dfs(int u, int sz, int sp, int sj, int pr) {
	if (u == n) {
		if (!sz) return;
		int wt = (ll)pr * fc[sj] % P;
		if (wt && !(sz & 1)) wt = P - wt;
		bw[ct] = wt, bp[ct++] = qpow(sp, sj + 1);
		if (ct == S) Flush();
		return;
	}
	dfs(u + 1, sz, sp, sj, pr);
	int nsp = sp + p[u]; nsp >= P && (nsp -= P);
	for (int j = 0; j < k[u]; j++)
		dfs(u + 1, sz + 1, nsp, sj + j, (ll)pr * w[u][j] % P);
}
int main() {
	ios::sync_with_stdio(0), cin.tie(0);
	int N; cin >> N;
	for (int i = 1; i <= N; i++) {
		int K; cin >> K;
		if (K > 0) id[n] = i, k[n++] = K;
	}
	for (int i = 1, j = 0; i <= N; i++) {
		int A; cin >> A;
		if (j < n && id[j] == i) a[j++] = A;
	}
	for (int i = 1, j = 0; i <= N; i++) {
		int B; cin >> B;
		if (j < n && id[j] == i) b[j++] = B;
	}
	for (int i = 0; i < n; i++) {
		if (!a[i]) return cout << "nikada", 0;
		p[i] = (ll)a[i] * inv(b[i]) % P;
	}
	fc[0] = ifc[0] = 1;
	for (int i = 1; i <= 22; i++) {
		fc[i] = (ll)fc[i - 1] * i % P;
		ifc[i] = inv(fc[i]);
	}
	for (int i = 0; i < n; i++) {
		int pw = 1;
		for (int j = 0; j < k[i]; j++) {
			w[i][j] = (ll)pw * ifc[j] % P;
			pw = (ll)pw * p[i] % P;
		}
	}
	dfs(0, 0, 0, 0, 1);
	Flush(), cout << ans;
}
```
