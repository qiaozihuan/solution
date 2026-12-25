# [0] 约定
> 费用流中建边的 $(flow,cost)$ 分别代表流量和费用。

# [1] 正文
## [1.1] 分析
若奶牛的数量增加，最小花费必然增加，想到对所有数量求最小花费。

## [1.2] 建模
反悔贪心属于模拟费用流的一种，主要可用来处理增广路种类较少的情况。

考虑本题的费用流模型。

具体的，从 $S$ 向 $S_1, S_2$  分别建边 $(K,0),(+\infty,0)$，代表优惠券的限制。

将每头奶牛拆为两个点 $X_i,Y_i$，建边 $X_i\to Y_i,(1,0)$ 代表每头奶牛至多选一次。

从 $S_1$，即有优惠的点向 $X_i$ 连 $(1,C_i)$。

从 $S_2$ 向 $X_i$ 连 $(1,P_i)$。

选这两条边代表买这头奶牛。

从 $Y_i$ 向 $T$ 连 $(1,0)$。

## [1.3] 增广路分析
增广路只有三种。

1. 显然前 $K$ 条必为 $C$ 前 $K$ 小的。
2. $S\to S_2\to X_i\to Y_i\to T$ 表示选一头新的，不用券。
3. $S\to S_2\to X_j\to S_1\to X_i\to Y_i\to T$ 表示一头已买奶牛的券给另一个未买的奶牛使用。

## [1.4] 实现
[反悔贪心直接套。](https://www.luogu.com.cn/blog/Burningstars/fan-hui-tan-xin-xiao-jie)

令 $0$ 为未买，$1$ 为直接买，$2$ 为用券。

1. $0\to 1$
2. $0\to 2, 2\to 1$

# [2] 代码
```cpp
#define fi first
#define se second
#define mp make_pair
typedef pair<ll, int> pli;

priority_queue< pli, vector<pli>, greater<pli> > q01, q02, q21;

const ll INF = 1e18;
ci N = 1e5 + 9;

int n, k, cnt;
int inq[N], p[N], c[N], o[N];
ll m, now;
ll ans[N];

void In(int i) {
	if(inq[i] == 0) q01.push(mp(p[i], i)), q02.push(mp(c[i], i));
	if(inq[i] == 2) q21.push(mp(p[i] - c[i], i));
}

void init() {
	int mx = N - 1;
	inq[mx - 0] = 0;
	inq[mx - 1] = 1;
	inq[mx - 2] = 2;
	q01.push(mp(INF, mx - 0));
	q02.push(mp(INF, mx - 0));
	q21.push(mp(INF, mx - 2));
}

int main() {
	// freopen("a.in", "r", stdin);
	init();
	rd(n); rd(k); rd(m);
	rep(i, 1, n) {
		rd(p[i]);
		rd(c[i]);
		o[i] = i;
	}
	sort(o + 1, o + n + 1, [](int t1, int t2) {return c[t1] < c[t2];});
	rep(i, 1, k) {
		now += c[o[i]];
		inq[o[i]] = 2;
		ans[i] = now;
	}
	rep(i, 1, n) In(i);
	rep(i, k + 1, n) {
		while(inq[q01.top().se] != 0) q01.pop();
		while(inq[q02.top().se] != 0) q02.pop();
		while(inq[q21.top().se] != 2) q21.pop();
		ll val1 = q01.top().fi;
		ll val2 = q02.top().fi + q21.top().fi;
		ll minn = min(val1, val2);
		now += minn;
		ans[i] = now;
		if(val1 == minn) {
			inq[q01.top().se] = 1; In(q01.top().se);
			continue;
		}
		if(val2 == minn) {
			inq[q02.top().se] = 2; In(q02.top().se);
			inq[q21.top().se] = 1; In(q21.top().se);
			continue;
		}
	}
	int mx = 0;
	rep(i, 1, n) {
		if(ans[i] <= m) {
			mx = i;
		}
	}
	pt("%d\n", mx);
	return 0;
}
```
