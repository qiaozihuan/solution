来一篇有图的题解。

好，题。要？是、题！

感觉无根非常难做。要不先钦定有根？

那么假设 $1$ 就是根吧，然后剩下的子树中，根是最上面的。

那么显然，就要把两个子树合并。

设 $dp_{u, x}$ 代表将 $u$ 的子树合并成高 $x$ 的树有多少方案数。

首先，可以全断边，所有儿子可以任意合并，所以：
$$dp_{u,0} = \prod_{v \in son_u}\sum_{h=0}^{\infin}dp_{v,h}$$
:::info[示例]
![image.png](https://cdn.luogu.com.cn/upload/image_hosting/qkk4p7s9.webp)

蓝色框中是独立的，随便选，故相乘。
:::

然后，否则，需要两颗高 $x - 1$ 的满二叉树，剩下断，所以：
$$dp_{u,x} = \sum_{\substack{v1, v2\in son_u\\v1 < v2}}dp_{v1, x-1} \cdot dp_{v2, x-1} \cdot \prod_{\substack{v \in son_u\\v \not \in\{v1, v2\}}}\sum_{h=0}^{\infin}dp_{v,h}$$

:::info[示例]
![image.png](https://cdn.luogu.com.cn/upload/image_hosting/66wclydz.webp)
:::

把 $\sum_{h=0}^{\infin}dp_{v,h}$ 设成 $sum_v$，简化成：
$$dp_{u,0} = \prod_{v \in son_u}sum_v$$
$$dp_{u,x} = \sum_{\substack{v1, v2\in son_u\\v1 < v2}}dp_{v1, x-1} \cdot dp_{v2, x-1} \cdot \prod_{\substack{v \in son_u\\v \not \in\{v1, v2\}}}sum_v$$

那么，接下来就只要解决不定根的问题了。

首先把 $sum_x$ 换一个定义：$x$ 子树内断边，剩下全是满二叉树的方案数（注意这里 $x$ 不一定是根）。

考虑换根的思想：把父亲也当成一个儿子。

考虑计算：父亲作为一个高 $h$ 的满二叉树，有多少种方案构成满二叉树。

设其为 $dp'_{x,h}$，代表如果父亲是高 $h$ 的满二叉树，有多少方案划分（注意这里 $x$ 不一定是根）。

首先，这个有直接在子树中，只选一颗子树，那么父亲就也要贡献（其他的断边）。转移：

$$dp'_{u,h} \gets \sum_{v \in son_u}dp_{v, h} \cdot \prod_{\substack{v' \in son_u\\v' \ne v}}sum_{v'}$$
:::info[示例]
![image.png](https://cdn.luogu.com.cn/upload/image_hosting/mec81z2n.webp)
:::

同时，我们可以把这个需求向上传递，这个不好描述，可以看图辅助。转移：
$$dp'_{u,h} \gets \sum_{\substack{v1,v2 \in son_u\\v1 \ne v2}}dp_{v1,h} \cdot dp'_{v2,h+1} \cdot \prod_{\substack{v \in son_u\\v \not \in \{v1,v2\}}}sum_{v}$$
:::info[示例]
![image.png](https://cdn.luogu.com.cn/upload/image_hosting/w0zda4no.webp)

从子节点 4 的需要高三子树传递到了当前点 $6$ 需要高二子树。
:::

接下来看这里 $dp'$ 对 $sum$ 的影响。

可以分类讨论：
1. $x$ 就是根。
   
   在原来已经讨论过了，贡献就是 $\sum_{h=0}^{\infin}dp_{u,h}$。
2. $x$ 是一个叶子。

   要有一个儿子，还需要高一的树。

   贡献是：
   $$\sum_{v\in son_u}dp'_{v,0} \cdot \prod_{\substack{v'\in son_u\\v'\ne v}}sum_{v'}$$
3. $x$ 是一个中间点。

   那么，我们需要用两个子树和 $x$ 拼出一个满树，在和另一个儿子拼出一个满树（没懂可以看图例）。

   贡献是：
   $$\sum_{h=1}^{\infin}\sum_{\{v1,v2\}\subseteq son_u}\sum_{\substack{v3\in son_u\\v3\not \in \{v1, v2\}}}dp_{v1,h-1} \cdot dp_{v2,h - 1} \cdot dp'_{v3,h} \cdot \prod_{\substack{v4\in son_u\\v4 \not \in \{v1, v2, v3\}}}sum_{v4}$$

   :::info[示例]
   ![image.png](https://cdn.luogu.com.cn/upload/image_hosting/83zsc776.webp)
   
   这里两个浅蓝色树为 $v1,v2$，绿色为 $v3$，红色为 $v4$。
   :::

整理一下转移：
:::info[$dp$]
$$dp_{u,0} = \prod_{v \in son_u}sum_v$$
$$dp_{u,x} = \sum_{\substack{v1, v2\in son_u\\v1 < v2}}dp_{v1, x-1} \cdot dp_{v2, x-1} \cdot \prod_{\substack{v \in son_u\\v \not \in\{v1, v2\}}}sum_v$$
:::

:::info[$dp'$]
$$\begin{aligned}
dp'_{u,h} =& \sum_{v \in son_u}dp_{v, h} \cdot \prod_{\substack{v' \in son_u\\v' \ne v}}sum_{v'}\\
&+\sum_{\substack{v1,v2 \in son_u\\v1 \ne v2}}dp_{v1,h} \cdot dp'_{v2,h+1} \cdot \prod_{\substack{v \in son_u\\v \not \in \{v1,v2\}}}sum_{v}
\end{aligned}$$
:::

:::info[$sum$]
$$\begin{aligned}
sum_u =& \sum_{h=0}^{\infin}dp_{u,h}\\
&+\sum_{v\in son_u}dp'_{v,0} \cdot \prod_{\substack{v'\in son_u\\v'\ne v}}sum_{v'}\\
&+\sum_{h=1}^{\infin}\sum_{\{v1,v2\}\subseteq son_u}\sum_{\substack{v3\in son_u\\v3\not \in \{v1, v2\}}}dp_{v1,h-1} \cdot dp_{v2,h - 1} \cdot dp'_{v3,h} \cdot \prod_{\substack{v4\in son_u\\v4 \not \in \{v1, v2, v3\}}}sum_{v4}
\end{aligned}$$
:::

接下来看怎么化掉一坨枚举 $v1,v2,v3,v4$ 的。

因为数量小，容易想到背包 dp，直接设 $S_{i,j}$ 为选了 $i$ 个做 $dp$ 贡献，$j$ 个做 $dp'$ 贡献，剩下的全都是 $sum$ 贡献。

转移是好做的。

然后因为满二叉树的性质，$h$ 的范围是 $1 \sim \log n$ 的。

:::info[code]
```cpp
#include<bits/stdc++.h>

using namespace std;
using ll = long long;

const int MAXN = 1e5 + 15;
const int LOGN = 18;

namespace modint{ // copy from https://www.cnblogs.com/Cattle-Horse/p/16637943.html
	template <typename T>
	concept Can_bit = requires(T x) { x >>= 1; };
	template <int MOD>
	struct modint {
		int val;
		static int norm(const int& x) { return x < 0 ? x + MOD : x; }
		static constexpr int get_mod() { return MOD; }
		modint inv() const {
			assert(val);
			int a = val, b = MOD, u = 1, v = 0, t;
			while (b > 0) t = a / b, swap(a -= t * b, b), swap(u -= t * v, v);
			assert(b == 1);
			return modint(u);
		}
		modint() : val(0) {}
		modint(const int& m) : val(norm(m)) {}
		modint(const long long& m) : val(norm(m % MOD)) {}
		modint operator-() const { return modint(norm(-val)); }
		bool operator==(const modint& o) { return val == o.val; }
		bool operator<(const modint& o) { return val < o.val; }
		modint& operator+=(const modint& o) { return val = (1ll * val + o.val) % MOD, *this; }
		modint& operator-=(const modint& o) { return val = norm(1ll * val - o.val), *this; }
		modint& operator*=(const modint& o) { return val = static_cast<int>(1ll * val * o.val % MOD), *this; }
		modint& operator/=(const modint& o) { return *this *= o.inv(); }
		modint& operator^=(const modint& o) { return val ^= o.val, *this; }
		modint& operator=(const modint& o) { return val = o.val, *this; }
		modint& operator>>=(const modint& o) { return val >>= o.val, *this; }
		modint& operator<<=(const modint& o) { return val <<= o.val, *this; }
		modint operator-(const modint& o) const { return modint(*this) -= o; }
		modint operator+(const modint& o) const { return modint(*this) += o; }
		modint operator*(const modint& o) const { return modint(*this) *= o; }
		modint operator/(const modint& o) const { return modint(*this) /= o; }
		modint operator^(const modint& o) const { return modint(*this) ^= o; }
		modint operator>>(const modint& o) const { return modint(*this) >>= o; }
		modint operator<<(const modint& o) const { return modint(*this) <<= o; }
		friend std::istream& operator>>(std::istream& is, modint& a) {
			long long v;
			return is >> v, a.val = norm(v % MOD), is;
		}
		friend std::ostream& operator<<(std::ostream& os, const modint& a) { return os << a.val; }
		friend std::string tostring(const modint& a) { return std::to_string(a.val); }
		template <Can_bit T>
		friend modint qpow(const modint& a, const T& b) {
			assert(b >= 0);
			modint x = a, res = 1;
			for (T p = b; p; x *= x, p >>= 1)
				if (p & 1) res *= x;
			return res;
		}
	};
	using M107 = modint<1000000007>;
	using M998 = modint<998244353>;

	using Mint = M107;
	// constexpr mod = ...;
	// using Mint = modint<mod>;
}

using namespace modint;

int n;
vector<int>e[MAXN];
Mint dp[MAXN][LOGN];
Mint dp_[MAXN][LOGN];
Mint sum[MAXN];

Mint S[3][2];

void dfs(int u, int fa) {
	sum[u] = 0;
	for(int v : e[u]) {
		if(v == fa)continue;
		dfs(v, u);
	}
	for(int h = 1; h < LOGN; h++) {
		memset(S, 0, sizeof S);
		S[0][0] = 1;
		for(int v : e[u]) {
			if(v == fa)continue;
			Mint tmp[3][2]{};
			for(int i : {0, 1, 2}) {
				for(int j : {0, 1}) {
					tmp[i][j] += S[i][j] * sum[v];
					if(i < 2) {
						tmp[i + 1][j] += S[i][j] * dp[v][h - 1];
					}
					if(j < 1) {
						tmp[i][j + 1] += S[i][j] * dp_[v][h];
					}
				}
			}
			for(int i : {0, 1, 2}) {
				for(int j : {0, 1}) {
					S[i][j] = tmp[i][j];
				}
			}
		}
		dp[u][h] = S[2][0];
		dp_[u][h - 1] = S[1][0] + S[1][1];
		sum[u] += S[2][1] + dp[u][h];
	}
	dp[u][0] = 1;
	Mint tmp[2]{1, 0};
	for(int v : e[u]) {
		if(v == fa)continue;
		dp[u][0] *= sum[v];
		tmp[1] = tmp[1] * sum[v] + tmp[0] * dp_[v][0];
		tmp[0] *= sum[v];
	}
	sum[u] += tmp[1];
	sum[u] += dp[u][0];
}

void solve(){
	cin >> n;
	for(int i = 1; i <= n; i++) {
		e[i].clear();
	}
	for(int i = 1, u, v; i < n; i++) {
		cin >> u >> v;
		e[u].push_back(v);
		e[v].push_back(u);
	}
	dfs(1, 0);
	cout << sum[1] << '\n';
}

int main(){
	ios::sync_with_stdio(0), cin.tie(0), cout.tie(0);
	int T;
	for(cin >> T; T--; solve());
	return 0;
}
```

这里 `modint` 从别人那里拿的。
:::
