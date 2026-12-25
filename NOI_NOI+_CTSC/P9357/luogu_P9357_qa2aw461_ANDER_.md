::::info[闲话]
认为正赛绝对不会考这种【滚筒洗衣机】。

题解区看不懂，这里讲下自己的做法。
::::

先转期望，把贡献拆到有序点对上，再枚举操作数，因为点对取值为 $1$，期望就是概率之和，有：
$$
\mathbb{E}(ans) = \sum_{(u,v)}\sum_{i = 0}^{m - 1}P(X)
$$
$X$ 表示 $u,v$ 两点在 $i$ 次操作后在同一点权联通块里，且 $i + 1$ 次选了 $u$。注意到 $u,v$ 两点联通的概率，只与 $dis(u,v)$ 有关。所以记 $c_d$ 表示 $dis =  d$ 的有序点对数量。可以定义 $P_s(L)$ 表示选出某 $L$ 个点（构成路径），在 $s$ 次操作后 $w$ 一样的概率。且最后一次选点概率为 $\frac{1}{n}$。得到：
$$
ans = n^{m - 1}\sum_{L = 1}^nc_L\sum_{s = 0}^{m - 1} P_s(L)
$$
$c_L$ 随便算。我们再定义：
$$
S(L) = \sum_{s = 0}^{m - 1}P_s(L)
$$
问题转为求 $S(L)$。考虑固定 $L$ 个点，每次操作，选择之一的概率为 $\frac{1}{n}$。其余点共有 $\frac{n - L}{n}$ 的概率。枚举一下最后的 $w$ 是多少，有：
$$
\begin{aligned}
P_s(L) &= \frac{1}{n^s}\sum_{w = 0}^{\lfloor\frac{s}{L}\rfloor}\binom{s}{Lw}\binom{Lw}{w_1,w_2,\cdots,w_L}(n - L)^{s - Lw}\\
&= \sum_{w = 0}^{\lfloor\frac{s}{L}\rfloor}\frac{s!}{(s - Lw)!(w!)^Ln^s}\left(\frac{n - L}{n}\right)^{s - Lw}
\end{aligned}
$$
解释一下，考虑合法的操作序列，除以 $n^s$ 得到概率。首先，你要选出 $Lw$ 个操作增加那 $L$ 个点，并具体地分配给这些点。然后剩下的操作随便选。化简之后就有上式了。

求 $S(L)$，定义 $t = \frac{n - L}{n}$，得到：
$$
S(L) = \sum_{w = 0}^{\lfloor\frac{m - 1}{L}\rfloor}\frac{1}{n^{Lw}(w!)^L}\sum_{d = 0}^{m - Lw - 1}\frac{(Lw + d)!t^d}{d!}
$$
把后边那个和式定义为 $F(Lw)$，现在转化为算 $F$。

[zrl](https://www.luogu.com.cn/user/1115784) 说过，这种题要么容斥要么递推，考虑递推求 $F$。
$$
F(x) = \sum_{i = 0}^{m - x - 1}\frac{(x + i)!t^i}{i!} \to (1 - t)F(x + 1) = (x + 1)F(x) - \frac{m!t^{m - x -1}}{(m - x - 1)!}
$$
容易验证它是对的。令 $M = m - x - 1$，得到递推式：
$$
F(x + 1) = \frac{x + 1}{1 - t}F(x) - \frac{m!t^M}{M!(1 - t)}
$$
然后我们可以递推求出所有的 $F$，然后在 $x | L$ 时累加贡献。

精细实现的时间复杂度是 $\Theta(n^2 + nm)$。

::::success[代码]
```cpp line-numbers
#include <bits/stdc++.h>

// #define MSOD
using namespace std;
using ll = long long;

const int N = 1e3 + 5, N1 = 1e5 + 5;
const ll M = 1e9 + 7;

bool ok[N];
int n, m;
int c[N];
ll fc[N1], iv[N1], iv1[N1];
vector<int> g[N];
ll qp(ll a, ll b) {
	ll res = 1;
	while(b) {
		if(b & 1) res *= a, res %= M;
		a *= a, a %= M, b >>= 1;
	}
	return res;
}
void TEST() {
	cin>>n>>m;
	for(int i = 1 ; i < n ; i ++) {
		int u, v;
		cin>>u>>v;
		g[u].push_back(v), g[v].push_back(u);
	}
	for(int i = 1 ; i <= n ; i ++) {
		fill(ok + 1, ok + n + 1, false);
		queue<pair<int, int>> q;
		q.push({0, i}), ok[i] = true;
		while(!q.empty()) {
			int u = q.front().second, d = q.front().first;
			q.pop();
			c[d + 1] ++;
			for(auto v : g[u]) {
				if(!ok[v]) ok[v] = true, q.push({d + 1, v});
			}
		}
	}
	ll ans = 0;
	for(int L = 1 ; L <= n ; L ++) {
		ll t = (ll)(n - L) * iv[n] % M;
		ll pw = qp(t, m - 1), A = (1 - qp(t, m) + M) % M * n % M * iv[L] % M;
		ll B = A;
		ll tt = qp(t, M - 2);
		for(int x = 0 ; x < m - 1 ; x ++){
			ll tmp = fc[m] * iv1[m - x - 1] % M * pw % M;
			ll tmp1 = (x + 1) * n % M * iv[L] % M;
			A = (tmp1 * A % M - n * iv[L] % M * tmp % M + M) % M;
			// cout<<L<<" "<<x<<" "<<A<<endl;
			pw *= tt, pw %= M;
			if((x + 1) % L == 0) {
				ll k = (x + 1) / L;
				B += A * qp(iv1[k], L) % M * qp(iv[n], x + 1) % M;
				B %= M;
			}
		}
		ans += B * c[L] % M, ans %= M;
		// cout<<B<<endl;
	}
	cout<<ans * qp(n, m - 1) % M;
	return;
}
/*
F(x + 1) = F(x)(x + 1)/(1 - t) - m!t^M/M!(1 - t)

*/

signed main() {
	ios::sync_with_stdio(false), cout.tie(0), cin.tie(0);
	int TC = 1;
#ifdef MSOD
	cin>>TC;
#endif
	fc[0] = fc[1] = iv[0] = iv[1] = iv1[0] = 1;
	for(int i = 2 ; i < N1 ; i ++) fc[i] = fc[i - 1] * i % M, iv[i] = (M - M / i) * iv[M % i] % M;
	for(int i = 1 ; i < N1 ; i ++) iv1[i] = iv1[i - 1] * iv[i] % M;
	while(TC --) TEST();
	return 0;
}
```
::::
