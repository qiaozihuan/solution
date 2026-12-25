## 闲话
有意思但不多的一道题，模拟赛被一二道题创飞导致无时间做最简单的这道题QwQ。

## 题意
给一个长度为 $n$ 的序列，你可以选择 $x, y \in [1, n - r + 1], x < y$，覆盖 $[x, x + r - 1]$ 和 $[y, y + r - 1]$ 各一次，如果 $i$ 被覆盖 $0$ 次贡献为 $a_i$，$1$ 次为 $b_i$，$2$ 次为 $c_i$。求所有选择 $(x, y)$ 的方案中第 $k$ 小的方案。

## 思路
由于并不难所以给出一些有启发性的部分分。

:::info[部分分]
$n \le 10^3$。

$r = 1$。

$2r > n$。
:::

下面开始讲正解，可以视作是在点都有 $a_i$ 的贡献下，有的点加上了 $b_i - a_i$，而这些加上了 $b_i - a_i$ 的点又有一些加上了 $c_i - b_i$。所以一个方案可以刻画为下面这个式子：

$$
\begin{cases}
tota + sb_{y+r-1} - sb_{x-1} + sc_{x+r-1} - sc_{y-1}, & y \le x+r-1,\\[6pt]
tota + sb_{y+r-1} - sb_{x-1} + sb_{x+r-1} - sb_{y-1}, & y > x+r-1.
\end{cases}
$$

分别对应了两个区间有交和无交的情况，其中

$$
tota = \sum a_i\\
sb_i = \sum_{j = 1}^i b_j - a_j\\
sc_i = \sum_{j = 1}^i c_j - b_j\\
$$

直接数不好数，可以二分转化为判定性问题，也就是看 $ans \le mid$ 的方案数，$ans$ 是某种方案的答案。为了方便我们直接把常量 $tota$ 踢了不管，最后输出答案的时候再加上就好了。改写一下形式把变量相同的放在一起。

$$
\begin{cases}
sb_{y+r-1} - sc_{y-1} + sc_{x+r-1} - sb_{x-1}, & y \le x+r-1,\\[6pt]
sb_{y+r-1} - sb_{y-1} + sb_{x+r-1} - sb_{x-1}, & y > x+r-1.
\end{cases}
$$

其实这里就很简单了，再设一下

$$
B_i = sb_{i + r - 1} - sb_{i - 1}\\
F_i = sb_{i + r - 1} - sc_{i - 1}\\
G_i = sc_{i + r - 1} - sb_{i - 1}
$$

改写一下形式

$$
\begin{cases}
F_y + G_x, & y \le x+r-1,\\[6pt]
B_y + B_x, & y > x+r-1.
\end{cases}
$$

直接对着这个式子用树状数组统计就做完了。时间复杂度是 $O(n \log n \log V)$ 的。

:::success[Code]
```c++
//# pragma GCC optimize("Ofast")
# include <bits/stdc++.h>
# define int LL
# define fr front
# define il inline
# define fir first
# define sec second
# define vec vector
# define it iterator
# define pb push_back
# define lb lower_bound
# define ub upper_bound
# define all(x) x.begin(), x.end()
# define mem(a, b) memset(a, b, sizeof(a))

# define lc (t[p].l)
# define rc (t[p].r)
# define ls(x) (x << 1)
# define rs(x) (x << 1 | 1)
# define lson ls(p), l, mid
# define rson rs(p), mid + 1, r

# define sqr(x) ((x) * (x))
# define bpc __builtin_popcount
# define lowbit(x) ((x) & (-(x)))
# define geti(x, i) (((x) >> (i)) & 1)
# define set1(x, i) ((x) | (1 << (i)))
# define set0(x, i) ((x) & (~(1 << (i))))

# define debug1(x) cerr << #x << " = " << x << " "
# define debug2(x) cerr << #x << " = " << x << "\n"
# define bug cerr << "--------------------------\n"

# define each1(i, x) for(auto (i) : (x))
# define each2(i, x) for(auto (&i) : (x))
# define rep(i, a, b) for(int i = (a); i <= (b); ++ i)
# define pre(i, a, b) for(int i = (a); i >= (b); -- i)
# define G(i, h, u, ne) for(int i = h[(u)]; i; i = ne[i])
# define reps(i, a, b, c) for(int i = (a); i <= (b); i += (c))
# define pres(i, a, b, c) for(int i = (a); i >= (b); i -= (c))
using namespace std;

using DB = double;
using LL = long long;
using LDB = long double;
using PII = pair<int, int>;
using ULL = unsigned long long;

const int N = 2e5 + 10, V = 1e6 + 10;
const int INF1 = 0x3f3f3f3f, INF2 = INT_MAX;
const LL INF3 = (LL)1e18, INF4 = 0x3f3f3f3f3f3f3f3f, INF5 = LLONG_MAX;

int n, r, k, tota;
int a[N], b[N], c[N], sb[N], sc[N], B[N], F[N], G[N], rb[N], rg[N];

vec<int> arr;

struct BIT{
	int c[V << 2];//总共需要离散化的是F,G,B，开4倍够了 
	
	void update(int p, int x){
		while(p <= arr.size()){
			c[p] += x;
			p += lowbit(p);
		}
	}
	
	int query(int p){
		int res = 0;
		while(p){
			res += c[p];
			p -= lowbit(p);
		}
		
		return res;
	}
}bit;

int id(int x){
	return ub(all(arr), x) - arr.begin() + 1 - 1;//下标从1开始所以+1，找最后一个<=所以-1 
}

bool check(int mid){
	int cnt = 0;
	int x = 1;
	rep(y, 2, n - r + 1){
		bit.update(rg[y - 1], 1);
		while(x < y && y > x + r - 1) bit.update(rg[x ++], -1);
		cnt += bit.query(id(mid - F[y]));
	}
	
	while(x < n - r + 1) bit.update(rg[x ++], -1);
	
	x = 1;
	rep(y, r + 1, n - r + 1){
		while(x < y - r + 1) bit.update(rb[x ++], 1);
		cnt += bit.query(id(mid - B[y]));
	}
	
	while(x > 1) bit.update(rb[-- x], -1);
	
	return cnt < k;
}

signed main(){
	ios::sync_with_stdio(0);
	cin.tie(0), cout.tie(0);
	
	cin >> n >> r >> k;
	rep(i, 1, n) cin >> a[i], tota += a[i];
	rep(i, 1, n) cin >> b[i], sb[i] = sb[i - 1] + b[i] - a[i];
	rep(i, 1, n) cin >> c[i], sc[i] = sc[i - 1] + c[i] - b[i];

	rep(i, 1, n - r + 1){
		B[i] = sb[i - 1 + r] - sb[i - 1];
		F[i] = sb[i - 1 + r] - sc[i - 1];
		G[i] = sc[i - 1 + r] - sb[i - 1];
		arr.pb(B[i]), arr.pb(F[i]), arr.pb(G[i]);
	}
	
	sort(all(arr));
	arr.erase(unique(all(arr)), arr.end());
	
	rep(i, 1, n - r + 1){
		rb[i] = id(B[i]);
		rg[i] = id(G[i]);
	}
	
	int L = 1, R = INF3;
	while(L < R){
		int mid = L + R + 1 >> 1;
		if(check(mid)) L = mid;
		else R = mid - 1;
	}
	
	cout << L + 1 + tota;
	
	return 0;
}
```
:::
