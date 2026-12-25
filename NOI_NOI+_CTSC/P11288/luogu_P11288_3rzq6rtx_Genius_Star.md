[双倍经验。](https://www.luogu.com.cn/problem/AT_abc262_h)

好题，场上切了。

### 思路：

考虑对于一个位置 $i$，其的最大可能值 $lim_i$，显然如果有限制的话，那么就是所有限制区间包含 $i$ 的 $v$ 的最小值；如果没有限制，那么可以任意取，不造成任何影响，最后答案乘上 $h^{sum}$ 即可。

使用扫描线与堆可以快速求出 $lim_i$，然后考虑对于限制 $(l, r, v)$，如果区间 $[l, r]$ 的 $lim$ 都小于 $v$ 的话，则无法达到要求，无解输出 $0$；维护 $lim$ 的区间最大值，使用 ST 表即可。

然后考虑 $(l, r, v)$ 这个限制，需要满足 $[l, r]$ 内至少有一个 $v$，容易发现，只有 $lim_i = v$ 的 $i$ 可能达到这个要求，因为区间内不存在 $>v$ 的，且 $<v$ 的无法取 $v$。

这启发我们把所有 $lim_i = v$ 的 $i$ 与询问 $(l, r, v)$ 拿出来一起做；此时将上面的 $i, l, r$ 进行离散化后，问题转化为：

- 对于一个长度为 $m$ 的序列 $1 \le a'_i \le v$。

- 要满足限制 $j$ 的 $\max\limits_{i = l'_j}^{r'_j} a_i = v$。

此时由于限制都相同，比较好做；考虑动态规划，定义 $dp_i$ 表示 $1 \sim i$ 满足限制的方案数；发现还是无法快速转移，于是定义辅助状态 $f_{i, j}$ 表示使得 $1 \sim i$ 满足限制且上一个填 $v$ 的位置在 $j$ 的方案数。

于是当 $i$ 处没有新的限制时，可以得到转移：

$$f_{i, j} = (v - 1)f_{i - 1, j}, j < i$$

$$f_{i, i} = dp_{i - 1}$$

$$dp_i = v dp_{i - 1}$$

当 $i$ 处有限制时，我们设 $mx_i$ 表示所有以 $i$ 为右端点的限制的左端点的最大值，那么为了满足这些限制，在区间 $[mx_i, i]$ 中至少应该有一个 $v$；于是可以在上面的基础上直接清空 $(f_{i, 1} \sim f_{i, mx_i - 1}) \gets 0$，然后得到转移：

$$dp_i = dp_{i - 1} + \sum_{j = mx_i}^{i - 1} f_{i, j}$$

直接做是平方的，但是你可以发现我们可以动态维护整个 $f_i$，只需要支持区间乘，区间赋值，查询区间和即可，使用线段树维护。

时间复杂度为 $O(N \log N)$。

### 完整代码：

```cpp
#include<bits/stdc++.h>
#define ls(k) k << 1
#define rs(k) k << 1 | 1
#define lowbit(x) x & (-x)
#define fi first
#define se second
#define popcnt(x) __builtin_popcount(x)
#define open(s1, s2) freopen(s1, "r", stdin), freopen(s2, "w", stdout);
using namespace std;
typedef __int128 __;
typedef long double lb;
typedef double db;
typedef unsigned long long ull;
typedef long long ll;
bool Begin;
const int N = 1e6 + 10, M = 20, mod = 1e9 + 7;
inline ll read(){
	ll x = 0, f = 1;
	char c = getchar();
	while(c < '0' || c > '9'){
		if(c == '-')
			f = -1;
		c = getchar();
	}
	while(c >= '0' && c <= '9'){
		x = (x << 1) + (x << 3) + (c ^ 48);
		c = getchar();
	}
	return x * f;
}
inline void write(ll x){
	if(x < 0){
		putchar('-');
		x = -x;
	}
	if(x > 9)
		write(x / 10);
	putchar(x % 10 + '0');
}
int n, m, v, l, r, x, sum, idx, ans;
int L[N], R[N], V[N], lg[N], lim[N], cnt[N], len[N], pre[N], h[N], Max[N], dp[N];
int mx[M][N];
map<int, vector<int>> T, S;
vector<pair<int, bool>> E[N];
priority_queue<int, vector<int>, greater<int>> Q;
inline int qpow(int a, int b){
	int ans = 1;
	while(b){
		if(b & 1)
			ans = 1ll * ans * a % mod;
		a = 1ll * a * a % mod;
		b >>= 1;
	}
	return ans;
}
inline int getmax(int l, int r){
	int k = lg[r - l + 1];
	return max(mx[k][l], mx[k][r - (1 << k) + 1]);
}
namespace Seg{
	struct Node{
		int l, r;
		int sum, mul, tag;
	}X[N << 2];
	inline void pushup(int k){
		X[k].sum = (X[k << 1].sum + X[k << 1 | 1].sum) % mod;
	}
	inline void mul(int k, int v){
		X[k].sum = 1ll * X[k].sum * v % mod;
		if(X[k].tag != -1)
			X[k].tag = 1ll * X[k].tag * v % mod;
		else
			X[k].mul = 1ll * X[k].mul * v % mod;
	}
	inline void assign(int k, int v){
		X[k].sum = 1ll * (X[k].r - X[k].l + 1) * v % mod;
		X[k].mul = 1;
		X[k].tag = v;
	}
	inline void push_down(int k){
		if(X[k].mul != 1){
			mul(k << 1, X[k].mul);
			mul(k << 1 | 1, X[k].mul);
			X[k].mul = 1;
		}
		if(X[k].tag != -1){
			assign(k << 1, X[k].tag);
			assign(k << 1 | 1, X[k].tag);
			X[k].tag = -1;
		}
	}
	inline void build(int k, int l, int r){
		X[k].l = l, X[k].r = r;
		X[k].sum = 0, X[k].mul = 1, X[k].tag = -1;
		if(l == r)
			return ;
		int mid = (l + r) >> 1;
		build(k << 1, l, mid);
		build(k << 1 | 1, mid + 1, r);
	}
	inline void mul(int k, int l, int r, int v){
		if(l > r)
			return ;
		if(X[k].l == l && r == X[k].r){
			mul(k, v);
			return ;
		}
		push_down(k);
		int mid = (X[k].l + X[k].r) >> 1;
		if(r <= mid)
			mul(k << 1, l, r, v);
		else if(l > mid)
			mul(k << 1 | 1, l, r, v);
		else{
			mul(k << 1, l, mid, v);
			mul(k << 1 | 1, mid + 1, r, v);
		}
		pushup(k);
	}
	inline void update(int k, int l, int r, int v){
		if(l > r)
			return ;
		if(X[k].l == l && r == X[k].r){
			assign(k, v);
			return ;
		}
		push_down(k);
		int mid = (X[k].l + X[k].r) >> 1;
		if(r <= mid)
			update(k << 1, l, r, v);
		else if(l > mid)
			update(k << 1 | 1, l, r, v);
		else{
			update(k << 1, l, mid, v);
			update(k << 1 | 1, mid + 1, r, v);
		}
		pushup(k);		
	}
	inline int ask(int k, int l, int r){
		if(l > r)
			return 0;
		if(X[k].l == l && r == X[k].r)
			return X[k].sum;
		push_down(k);
		int mid = (X[k].l + X[k].r) >> 1;
		if(r <= mid)
			return ask(k << 1, l, r);
		else if(l > mid)
			return ask(k << 1 | 1, l, r);
		else
			return (ask(k << 1, l, mid) + ask(k << 1 | 1, mid + 1, r)) % mod;
	}
}
bool End;
int main(){
	//open("count.in", "count.out");
	n = read(), m = read(), v = read();
	for(int i = 1; i <= m; ++i){
		L[i] = l = read(), R[i] = r = read(), V[i] = x = read() + 1;
		S[x].push_back(i);
		E[l].push_back({x, 1});
		E[r + 1].push_back({x, 0});
	}
	lg[0] = -1;
	for(int i = 1; i <= n; ++i){
		lg[i] = lg[i >> 1] + 1;
		for(auto t : E[i]){
			if(t.se)
				Q.push(t.fi);
			else
				++cnt[t.fi];
		}
		while(!Q.empty() && cnt[Q.top()]){
			--cnt[Q.top()];
			Q.pop();
		}
		if(Q.empty()){
			lim[i] = v + 1;
			++sum;
		}
		else{
			lim[i] = Q.top();
			T[lim[i]].push_back(i);
		}
		mx[0][i] = lim[i];
	}
	ans = qpow(v, sum);
	for(int j = 1; j < M; ++j)
		for(int i = 1; i + (1 << j) - 1 <= n; ++i)
			mx[j][i] = max(mx[j - 1][i], mx[j - 1][i + (1 << (j - 1))]);
	for(int i = 1; i <= m; ++i){
		if(getmax(L[i], R[i]) < V[i]){
			puts("0");
			return 0;
		}
	}
	for(auto t : S){
		idx = 0;
		int x = t.fi;
//		cerr << x << '\n';
		auto now = t.se;
		for(auto v : T[x])
			h[++idx] = v;
		for(int i = 1; i <= idx; ++i)
			Max[i] = 0;
		for(auto v : now){
//			cerr << v << ' ' << L[v] << ' ' << R[v] << '\n';
			l = lower_bound(h + 1, h + idx + 1, L[v]) - h;
			r = upper_bound(h + 1, h + idx + 1, R[v]) - (h + 1);
			if(l > r || l > idx)
				continue;
			Max[r] = max(Max[r], l);
		}
//		cerr << idx << '\n';
		Seg::build(1, 1, idx);
		dp[0] = 1;
//		cerr << "Yes\n";
		for(int i = 1; i <= idx; ++i){
			if(!Max[i]){
				dp[i] = 1ll * dp[i - 1] * x % mod;
				Seg::mul(1, 1, i - 1, x - 1);
				Seg::update(1, i, i, dp[i - 1]);
				continue;
			}
			Seg::mul(1, 1, i - 1, x - 1);
//			cerr << "Yes\n";
			Seg::update(1, i, i, dp[i - 1]);
//			cerr << "Yes\n";
			Seg::update(1, 1, Max[i] - 1, 0);
//			cerr << "Yes\n";
			dp[i] = (dp[i - 1] + Seg::ask(1, Max[i], i - 1)) % mod;
		}
//		cerr << "Yes\n";
		ans = 1ll * ans * dp[idx] % mod;
	}
	write(ans);
	//cerr << '\n' << abs(&Begin - &End) / 1048576 << "MB";
	return 0;
}
```
