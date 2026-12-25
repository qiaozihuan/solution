### 思路：

先考虑 $l = 1, r = n$ 的情况，我们先建出这个序列的 01trie 树，然后考虑动态规划。

定义 $dp_u$ 表示 $u$ 子树内能得到的最大答案（$w_u$ 表示 $u$ 点对应的二进制位数），考虑决策出每一位的值：

- 若 $u$ 仅有一个儿子 $son$，显然 $x$ 可以取与其相反的位，故必然有一个 $2^{w_u}$ 的贡献，故：

- $$dp_u = 2^{w_u} + dp_{son}$$

- 否则 $u$ 有两个儿子，不管 $x$ 这一位取什么，必然有一个子树这个位为 $0$，故有：

- $$dp_u = \max(dp_{lson}, dp_{rson})$$

- 否则 $u$ 是一个叶子，直接令 $dp_u = 0$。

直接做可以做到 $O(qnm)$。

有一个显然一点的想法，考虑莫队，显然单点修的话，修改的 $dp$ 值只有到根路径上的点，时间复杂度为 $O(nm \sqrt{q})$。

可以荣获 38pts 的高分：[link](https://www.luogu.com.cn/record/218707922)。

考虑优化，可以看作是一棵二叉树，某些点有权值，问到根节点的路径权值之和的最大值。

考虑什么时候会对 $a_i$ 的第 $j$ 位造成影响，可以找到 $pre_{i, j}$ 与 $nxt_{i, j}$ 分别表示 $i$ 左边与右边第一个第 $j$ 位与 $a_i$ 不同且前面 $j - 1$ 位相同的位置，即左边第一个兄弟和右边第一个兄弟（可以正反建一遍 Trie 求出）。

那么当满足 $i \in [l, r] \in (pre_{i, j}, nxt_{i, j})$ 的查询 $[l, r]$ 时，$a_i$ 的第 $j$ 位的点没有兄弟可能才是会有权值的。

所以对于一个位置 $i$，左右各有 $m$ 个断点，总共有 $m^2$ 个区间对应着这个点的不同权值，于是问题就转化为了 $nm^2$ 个区间的二维数点问题：

- 即对于所有 $nm^2$ 个区间，可以转化为点 $(x, y, w)$，然后对于询问 $(a, b)$，相当于找 $x \le a, y \ge b$ 中的 $w$ 的最大值，倒着扫描线 $b$ 轴，使用 BIT 维护前缀 $\max$。

由于修改操作过多，可以使用分块平衡，时间复杂度为 $O(nm^2 \log m + q \sqrt{n})$。

注意本题卡空间，这 $nm^2$ 存不下来；可以扫描线的时候扫到右端点后去找所有的左端点。

### 完整代码：

```cpp
#include<bits/stdc++.h>
#define lowbit(x) x & (-x)
#define ls(k) k << 1
#define rs(k) k << 1 | 1
#define fi first
#define se second
#define ctz(x) __builtin_ctz(x)
#define popcnt(x) __builtin_popcount(x)
#define open(s1, s2) freopen(s1, "r", stdin), freopen(s2, "w", stdout);
using namespace std;
typedef __int128 __;
typedef long double lb;
typedef double db;
typedef unsigned long long ull;
typedef long long ll;
bool Begin;
const int N = 1e5 + 10, M = 50, QN = 5e5 + 10; 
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
int n, q, m, l, r, cnt = 1;
ll a[N], ans[QN];
int h[M], pre[N][M], nxt[N][M], id[N][M];
int ch[N * M][2];
vector<int> V[N * M];
vector<int> T[N];
vector<pair<int, int>> Q[N];
inline void ins(ll x, int id, bool flag = 0){
	int p = 1;
	for(int i = m - 1; i >= 0; --i){
		int t = (x >> i) & 1;
		if(!ch[p][t])
		  ch[p][t] = ++cnt;
		for(auto v : V[ch[p][t ^ 1]])
		  flag ? nxt[v][i] = id : pre[v][i] = id;
		V[ch[p][t ^ 1]].clear();
		V[ch[p][t]].push_back(id);
		p = ch[p][t];
	}
} 
namespace Block{
	int n, t, k;
	int id[N], L[N], R[N];
	ll a[N], mx[N];
	inline void init(int _n){
		n = _n;
		t = sqrt(n), k = (n + t - 1) / t;
		for(int i = 1; i <= n; ++i)
		  id[i] = (i - 1) / t + 1;
		for(int i = 1; i <= k; ++i){
			L[i] = R[i - 1] + 1;
			R[i] = i * t;
		}
		R[k] = n;
	}
	inline void add(int i, ll v){
		a[i] = max(a[i], v);
		mx[id[i]] = max(mx[id[i]], v);
	}
	inline ll ask(int r){
		ll ans = 0;
		int now = 1;
		for(int i = 1; i <= k; ++i){
			if(R[i] <= r){
				ans = max(ans, mx[i]);
				now = R[i] + 1;
				continue;
			}
			break;
		}
		for(int i = now; i <= r; ++i)
		  ans = max(ans, a[i]);
		return ans;
	}
}
bool End;
int main(){
	freopen("xor.in", "r", stdin);
	freopen("xor.out", "w", stdout);
	n = read(), q = read(), m = read();
	for(int i = 1; i <= n; ++i)
	  a[i] = read();
	cnt = 1;
	for(int i = 1; i <= n; ++i)
	  ins(a[i], i, 1);
	for(int i = 1; i <= cnt; ++i){
		ch[i][0] = ch[i][1] = 0;
		V[i].clear();
	}
	cnt = 1;
	for(int i = n; i >= 1; --i)
	  ins(a[i], i, 0);
	for(int i = 1; i <= n; ++i){
//		cerr << i << '\n';
		for(int j = 0; j < m; ++j){
			id[i][j] = j;
			if(!nxt[i][j])
			  nxt[i][j] = n + 1;
			++pre[i][j];
			--nxt[i][j];
			T[nxt[i][j]].push_back(i);
			h[j] = pre[i][j];
//			cerr << "  " << j << ' ' << '[' << pre[i][j] << ',' << nxt[i][j] << ']' << '\n'; 
		}
//		cerr << '\n';
		sort(id[i], id[i] + m, [](int x, int y) {
			return h[x] < h[y];
		});
	}
	for(int i = 1; i <= q; ++i){
		l = read(), r = read();
		Q[r].push_back({l, i});
	}
	Block::init(n);
	for(int i = n; i >= 1; --i){
		for(auto t : T[i]){
			ll now = 0;
			for(int j = 0; j < m; ++j){
				int x = id[t][j];
				if(nxt[t][x] >= i)
				  now |= (1ll << x);
//				cerr << pre[t][x] << ' ' << i << ' ' << now << '\n';
				Block::add(pre[t][x], now);
			}
		}
		for(auto t : Q[i])
		  ans[t.se] = Block::ask(t.fi);
	}
	for(int i = 1; i <= q; ++i){
		write(ans[i]);
		putchar('\n');
	}
//	cerr << '\n' << abs(&Begin - &End) / 1048576 << "MB";
	return 0;
}
```
