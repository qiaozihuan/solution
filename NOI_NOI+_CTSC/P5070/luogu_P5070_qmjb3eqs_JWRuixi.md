### 题意

给定长度为 $n$ 的序列 $a$，$m$ 次询问 `l r`：区间 $a_{l \sim r}$ 形成的长度为 $i = 1 \sim 10$ 的极长值域连续段的数量 $\bmod$ $10$。

$n, m \le 10^6$，提交地址：<https://www.luogu.com.cn/problem/P5070>。

### 分析

我们尝试考虑每一个位置对答案的贡献，对于每个区间我们只保留其中每个值第一次出现的位置，这样的话 $i$ 只在左端点在 $(pos_{a_i}, i]$ 中有用，考虑扫描线。

设 $x = a_i$，我们只用考虑包含 $x$ 的值域段，即只考虑 $[x - 10, x + 10]$。将它们的 $pos$ 拉出来从大到小排序（注意只考虑 $pos$ 大于 $pos_x$ 的部分），设为 $\{b_k\}$。

从大到小考虑。我们不妨认为当前值域段的作用区间是 $(pos_{b_{j - 1}}, pos_{b_j}]$，可以用树状数组维护（每种长度开一个），左右的扩展可以直接暴力进行。

注意一个细节，就是后面加入一个值可能导致前面的值域段合并。发现只可能是由 $[x - 10, x + 10]$ 组成的部分被影响到，所以也在枚举的过程中撤销掉就可以了。

具体的，假设当前考虑到 $b_j$，对应的值域区间为 $[L, R]$，考虑修改：

1. 若 $R - L < 10$，在长度为 $R - L + 1$ 的树状数组中给区间 $(pos_{b_{j - 1}}, pos_{b_j}]$ 加 $1$；
2. 若 $0 < R - x \le 10$，在 $R - x$ 的树状数组中给区间减；
3. $0 < x - L \le 10$ 同理。

### Code

```cpp
#include <bits/stdc++.h>
#pragma GCC target("sse,sse2,sse3,sse3,sse4,popcnt,abm,mmx,avx,avx2")
// #define ATC
#define LL long long
#define eb emplace_back
#define writesp(x) write(x), putchar(' ')
#define writeln(x) write(x), putchar('\n')
#define FIO(FILENAME) freopen(FILENAME".in", "r", stdin), freopen(FILENAME".out", "w", stdout)
using namespace std;

#ifdef ATC
#include <atcoder/all>
using namespace atcoder;
#endif

namespace IO {
	char ibuf[(1 << 20) + 1], *iS, *iT;
#if ONLINE_JUDGE
#define gh() (iS == iT ? iT = (iS = ibuf) + fread(ibuf, 1, (1 << 20) + 1, stdin), (iS == iT ? EOF : *iS++) : *iS++)
#else
#define gh() getchar()
#endif
	inline long long read() {
		char ch = gh();
		long long x = 0;
		bool t = 0;
		while (ch < '0' || ch > '9') t |= ch == '-', ch = gh();
		while (ch >= '0' && ch <= '9') x = (x << 1) + (x << 3) + (ch ^ 48), ch = gh();
		return t ? ~(x - 1) : x;
	}
	template<typename _Tp>
	inline void write(_Tp x) {
		static char stk[64], *top = stk;
		if (x < 0) {
			x = ~(x - 1);
			putchar('-');
		}
		do *top++ = x % 10, x /= 10;
		while (x);
		while (top != stk) putchar((*--top) | 48);
	}
}

using IO::read;
using IO::write;

using pii = pair<int, int>;
#define fi first
#define se second
#define MP make_pair

constexpr int N = 1e6 + 9, M = 12;
int n, m, V, a[N], pos[N], as[N][M];
bool vis[N];
vector<pii> q[N];

#define lowbit(x) (x & ~(x - 1))

struct BIT {
	int tr[N];
	void mdy (int x, int v) {
		for (; x; x -= lowbit(x)) tr[x] += v;
	}
	int qry (int x) {
		int r = 0;
		for (; x <= n; x += lowbit(x)) r += tr[x];
		return r;
	}
} t[M];

int main() {
	cout.tie(0) -> sync_with_stdio(0);
	n = read(), m = read();
	for (int i = 1; i <= n; i++) {
		a[i] = read();
		V = max(V, a[i]);
	}
	for (int i = 1, l, r; i <= m; i++) {
		l = read(), r = read();
		q[r].eb(l, i);
	}
	for (int i = 1; i <= n; i++) {
		int x = a[i];
		int l = max(1, x - 11), r = min(x + 11, V);
		vector<int> vc;
		for (int j = l; j <= r; j++) {
			vis[j] = 0;
			if (pos[j] > pos[x]) {
				vc.eb(j);
			}
		}
		sort(vc.begin(), vc.end(), [](int i, int j) {
			return pos[i] > pos[j];
		});
		int L = x, R = x;
		t[1].mdy(i, 1);
		for (int j : vc) {
			vis[j] = 1;
			int p = pos[j];
			if (R - L < 10) t[R - L + 1].mdy(p, -1);
			if (R - x > 0 && R - x <= 10) t[R - x].mdy(p, 1);
			if (x - L > 0 && x - L <= 10) t[x - L].mdy(p, 1);
			while (vis[L - 1]) --L;
			while (vis[R + 1]) ++R;
			if (R - L < 10) t[R - L + 1].mdy(pos[j], 1);
			if (R - x > 0 && R - x <= 10) t[R - x].mdy(p, -1);
			if (x - L > 0 && x - L <= 10) t[x - L].mdy(p, -1);
		}
		if (R - L < 10) t[R - L + 1].mdy(pos[x], -1);
		if (R - x > 0 && R - x <= 10) t[R - x].mdy(pos[x], 1);
		if (x - L > 0 && x - L <= 10) t[x - L].mdy(pos[x], 1);
		pos[x] = i;
		for (auto [l, id] : q[i]) {
			for (int j = 1; j <= 10; j++) {
				as[id][j] = t[j].qry(l);
			}
		}
	}
	#if LOCAL
	for (int i = 1; i <= m; i++) {
		for (int j = 1; j <= 10; j++) {
			cout << as[i][j] << ' ';
		}
		cout << '\n';
	}
	#else 
	for (int i = 1; i <= m; i++) {
		for (int j = 1; j <= 10; j++) {
			cout << as[i][j] % 10;
		}
		cout << '\n';
	}
	#endif
}
// I love WHQ!
```
