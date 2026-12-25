# Solution
~~为什么我推的式子和你们不一样。~~

仔细思考题目所给的限制一、二。

**Key Observation**：对于一个分割方案 $b=(b_1,b_2,\dots,b_k)$，**一定有**  $d_{b_1}=d_{b_2}=\dots=d_{b_k}$。可以结合限制一、二推理得出。

由此我们可以从上往下一层层统计方案。记第 $i$ 层（根节点为第一层）有 $c_i$ 个点，这一层的节点 $u$ 向子树走，能走到最深的节点的深度记为 $mxd_u$，并将这一层 $mxd$ 的最小值记为 $mn_i$。

显然，$c_i < k + 1$ 时这一层的贡献为 $0$（因为此时不可能满足限制二）。对于 $c_i \ge k + 1$，记第 $i$ 层的点集为 $V$，将点集 $V$ 分为两个部分 $P, Q$，其中 $P = \{u \mid u \in V \land mxd_u > mn_i\}, Q = \complement_V P$。再记集合 $A$ 大小为 $\lvert A \rvert$。

然后，枚举 $j \in [2, \min(\lvert Q \rvert, k)]$。枚举的 $j$ 可以表示一种合法方案，即：在 $Q$ 中选择 $j$ 个点，一个作为 $b_1$，剩下 $j - 1$ 个成为 $b_2 \sim b_{k}$ 其中 $j - 1$ 个点，以此来保证限制二，再在 $P$ 中选出剩下的 $k - j$ 个点作为 $b$。这种合法方案对答案的贡献为：

$$\binom{\lvert Q \rvert}{j} \times j  \times \binom{\lvert P \rvert}{k - j} \times (k-1)!$$

上述式子的含义是：在 $Q$ 中选 $j$ 个点，而在 $Q$ 中选择的 $j$ 个点中可以任选一个作为 $b_1$，再在 $P$ 中选 $k - j$ 个点，而 $b_2 \sim b_k$ 可以以任意顺序排列。综上，总贡献就为上述式子在 $j \in [2, \min(\lvert Q \rvert, k)]$ 范围内求和。

当然，此时还有一个边界情况没有统计到：当 $\lvert P \rvert = k - 1$ 时，即 $b_2 \sim b_k$ 刚好和 $mxd > mn_i$ 的点数相等，此时可以将 $P$ 中的 $k - 1$ 个点全部设为 $b_2 \sim b_k$。此时分剩下的第 $k + 1$ 棵树就只能够选择 $Q$ 中的点往下走，这样就保证了限制二的等式成立。此时，对答案的贡献为：$\lvert Q \rvert \times (k-1)!$。

实际上，合法情况不仅包括 $mxd_{b_1}$ 为最小值的情况，还包括 $mxd_{b_1}$ 为次小值，剩下的 $k$ 棵树有至多 $k - 1$ 棵大于次小值，其它都等于次小值情况，等等。为了统计出所有的答案，我们可以在处理完 $Q$ 之后把 $Q$ 这些 $mxd$ 为最小值的点扔掉，然后将之前的次小值当成现在的最小值来处理，即可。

# Code
```cpp
#define int long long
#define se second
#define PB push_back
#define repl(i,j,k,l) for(int i=(j);(k);i=(l))
const int N = 1e6 + 10;
const int mod = 998244353;
struct E{
	int to, nxt;
}e[N << 1];
int head[N << 1], tot, n, k, dep[N], mxd[N], fac[N], inv[N];
vector<int> ve[N];
int ksm(int a, int b){
	int ret = 1;
	while(b){
		if(b & 1) ret = (ret * a) % mod;
		a = (a * a) % mod;
		b >>= 1;
	} 
	return ret;
}
inline void add(int x, int y){
	e[++tot].to = y;
	e[tot].nxt = head[x];
	head[x] = tot;
}
void dfs(int x, int fa){
	mxd[x] = dep[x] = dep[fa] + 1;
	repl(i, head[x], i, e[i].nxt){
		int v = e[i].to;
		if(v == fa) continue;
		dfs(v, x);
		mxd[x] = max(mxd[x], mxd[v]); 
	}
	ve[dep[x]].PB(x); 
}
inline int C(int a, int b){
	if(a < b || a < 0 || b < 0) return 0;
	return fac[a] * inv[b] % mod * inv[a - b] % mod;
}
inline void solve(){
	n = R(), k = R(); fac[0] = 1;
	rep(i, 1, n) fac[i] = fac[i - 1] * i % mod;
	inv[n] = ksm(fac[n], mod - 2);
	per(i, n - 1, 0) inv[i] = inv[i + 1] * (i + 1) % mod;
	rep(i, 2, n){
		int x = R();
		add(x, i); add(i, x);
	}
	dep[1] = 1; int mx = 0;
	repl(i, head[1], i, e[i].nxt){
		int v = e[i].to;
		dfs(v, 1);
		mx = max(mx, mxd[v]);
	}
	
	int ans = 0;
	rep(i, 2, mx){
		map<int, int> ma;
		int cnt = ve[i].size();
		for(int x : ve[i]) ma[mxd[x]]++;
		for(auto x : ma){ // 这样遍历 map，key 值是递增的
			int now = x.se; // Q 的大小
			if(cnt < k + 1) break;
			cnt -= now; // P 的大小
			rep(i, 2, min(now, k)) ans = (ans + C(now, i) * i % mod * C(cnt, k - i) % mod * fac[k - 1]) % mod;
			if(cnt == k - 1) ans = (ans + now * fac[k - 1] % mod) % mod;
		}
		
	}
	out(ans, 2);
}

```
