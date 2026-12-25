贪心（模费）分析对我来说还是太玄学了，这里给出一个比较机械，而且通用性比较强的方法。

```
能不动脑子做题就不要动脑子——信息学真谛。
```

说句闲话：这题是 [P4331 [BalticOI 2004] Sequence 数字序列](https://www.luogu.com.cn/problem/P4331) 的严格加强版，但是这题是蓝题，那题是紫题…

## Part 1

先令 $a_i=a_i-i \times k$ ，问题转换成 $\{b\}$ 不降。

仿照 P4331，令 $dp_{i,j}$ 表示填到第 $i$ 个 $b$ ，且 $b_i$ 等于 $j$ 的最小代价。

容易发现 $dp_i$ 的图像是一个左右对称、单谷的折线，考虑用堆维护这个折线左半部分。

具体来讲，堆中的元素为拐点的下标，表示从这里开始折线的斜率比前面一段大一，并且最后一个拐点之后斜率为 $0$ （由于我们维护的是谷的一半）。

每次 $i$ 增加时， $a_i$ 位置会增加两点斜率，并且会使最右边一段斜率为 $0$ 的线变为 $1$ 。

于是我们每次插入两次 $a_i$ ，弹出最大的值，并令 $b_i$ 为栈顶即当前位置为止最优的策略。

## Part 2

于是我们将所求转换成了 $\sum_{i=1}^m\lvert \min_{j=i}^mb_j - a_i\rvert\ \forall m\in[1,n]$ 。

发现 $\min_{j=i}^mb_j$ 的取值一定是一段段值，并且段之间的值单增，经思考可知这个值即为 $\{b\}$ 所产生的单调递增栈。

考虑维护这个栈，并在弹栈入栈时动态维护答案的值，如下：

```cpp
rep(i, 1, n) {
    while (tp && b[stc[tp]] > b[i]) {
        rep(j, stc[tp - 1] + 1, stc[tp]) 
            ans -= abs(b[stc[tp]] - a[j]);
        -- tp;
    } stc[++ tp] = i; 
    rep(j, stc[tp - 1] + 1, i) ans += abs(b[i] - a[j]);
    if ((i ^ n) && tpy) continue; 
    printf ("%lld\n", ans);
}
```

但是只要生成一个第一个值极小、后面的值单减的 $\{a\}$ 即可卡成 $O(n^2)$ 。

瓶颈在于维护一个值 $x$ 在区间内的答案贡献，用数据结构维护，转换成值域内的和和值域内的数字数。

这是一个二维的问题，可以用树套数或主席树维护，但是发现空间开不下（也许可以卡过，但是我习惯 `#define int long long` ）。

怎么办？树套树降空间的通用套路：二次离线 + cdq。

本人对二次离线 + cdq 不是很熟练，由于这只是个二维问题，于是选择了二次离线 + 树状数组。

```cpp
#include<cstdio>
#include<queue>
#include<vector>
#include<algorithm>
#define int long long
#define rep(i, l, r) for(int i(l); i <= (r); ++ i) 
#define per(i, r, l) for(int i(r); i >= (l); -- i) 
using namespace std;

const int N = 1000005;

int n, K, tpy;
int a[N], b[N];

int m, d[N]; // a
vector<int>num;
void Dscrt() {
	rep(i, 1, n) 
		num.emplace_back(a[i]);
	sort(num.begin(), num.end());
	num.erase(unique(num.begin(), num.end()), num.end()); 
	m = num.size(); rep(i, 1, n) 
		d[i] = lower_bound(num.begin(), num.end(), a[i]) - num.begin() + 1; 
}
int ans[N];
struct Opt{
	int p, x, fg; // 1~r 答案加入p 正负性为fg 
	inline Opt(const int &_p, const int &_x, const int &_fg) : p(_p), x(_x), fg(_fg) {} 
}; vector<Opt>vec[N]; // 插入 vec[r] 中 
struct BIT {
	private : 
	int tr[N];
	inline int lowbit(int x) {
		return (x & (-x));
	}
	int query(int p) {
		int res = 0;
		for (; p; p -= lowbit(p)) 
			res += tr[p];
		return res;
	}
	public : 
	void add(int p, int x) {
		for (; p <= m; p += lowbit(p)) 
			tr[p] += x;
	}
	int query(int bg, int nd) {
		return query(nd) - query(bg - 1);
	}
}ct, sum;
void Solve() {
	Dscrt(); 
	rep(i, 1, n) {
		ct.add(d[i], 1);
		sum.add(d[i], a[i]);
		for (Opt& u : vec[i]) {
			int tl = lower_bound(num.begin(), num.end(), u.x) - num.begin();
			int tr = upper_bound(num.begin(), num.end(), u.x) - num.begin() + 1;
			ans[u.p] += u.fg * (ct.query(1, tl) * u.x - sum.query(1, tl));
			ans[u.p] += u.fg * (sum.query(tr, m) - ct.query(tr, m) * u.x);
		}
	} rep(i, 1, n) {
		ans[i] += ans[i - 1];
		if ((i ^ n) && tpy) continue;
		printf ("%lld\n", ans[i]);
	}
}

int tp, stc[N];
void Prew() {
	priority_queue<int>hp;
	rep(i, 1, n) {
		hp.push(a[i]); hp.push(a[i]);
		hp.pop(); b[i] = hp.top(); 
	} rep(i, 1, n) {
		while (tp && b[stc[tp]] > b[i]) {
			vec[stc[tp]].emplace_back(i, b[stc[tp]], -1);
			vec[stc[tp - 1]].emplace_back(i, b[stc[tp]], 1);
			-- tp;
		} stc[++ tp] = i; 
		vec[i].emplace_back(i, b[i], 1); 
		vec[stc[tp - 1]].emplace_back(i, b[i], -1);
	} 
}

signed main()
{
	scanf ("%lld%lld", &n, &K);
	rep(i, 1, n) scanf ("%lld", a + i), a[i] -= i * K;
	scanf ("%lld", &tpy); Prew(); Solve();
	return 0;
}
```
