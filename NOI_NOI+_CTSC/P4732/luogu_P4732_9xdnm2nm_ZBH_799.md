## 题目分析

根据题目描述，我们发现 $k$ 级撤销操作撤销的操作是最近的处于激活状态的 $k$ 级以下的操作，这很像单调栈的经典模型，于是我们考虑维护这样的一个按操作等级升序的单调栈，则当前撤销操作撤销的就是栈顶。这时我们考虑单调栈会变成什么样子。因为撤销操作链式撤销的特性，那些被操作 $j$ 改变状态的操作又会回到 $j - 1$ 时刻的状态，文本编辑器也会回到 $j - 1$ 时刻的状态，同时我们的单调栈也会在 $j - 1$ 时刻的基础之上进行扩展，这就要求我们使用可持久化数据结构，使用主席树维护即可。

## AC代码

```cpp
#include<bits/stdc++.h>
using namespace std;
#define all(a) a.begin(), a.end()
#define fr first
#define sc second
#define mkp make_pair
#define my_assert(cond, msg) do { \
	if((!cond)) { \
		cerr << "Assertion failed in" << __FILE__ << " line " << __LINE__ << ": " << msg; \
		abort(); \
	} \
} while(0)
using ll = long long;
using ull = unsigned long long;
using int128 = __int128;
using uint128 = unsigned __int128;
using db = double;
using ldb = long double;
using pii = pair<int, int>;

const int N = 3e5 + 10;
int n, a[N];

namespace SGT {
	#define ls(u) bt[u].lc
	#define rs(u) bt[u].rc
	int rt[N], tot;
	struct node {
		int lc, rc, mi;
		node() : lc(0), rc(0), mi(1e9) {}
	} bt[N * 20];

	void pushup(int u) {bt[u].mi = min(bt[ls(u)].mi, bt[rs(u)].mi);}

	void modify(int p, int val, int &u, int l, int r) {
		bt[++tot] = bt[u], u = tot;
		if(l == r) {
			bt[u].mi = val;
			return;
		}
		int mid = l + r >> 1;
		if(p <= mid) modify(p, val, ls(u), l, mid);
		else modify(p, val, rs(u), mid + 1, r);
		pushup(u);
	}

	int query(int val, int u, int l, int r) {
		if(l == r) return l;
		int mid = l + r >> 1;
		if(bt[rs(u)].mi < val) return query(val, rs(u), mid + 1, r);
		return query(val, ls(u), l, mid);
	}
}

void solve() {
	cin >> n;
	for(int i = 1; i <= n; i++) {
		int x;
		cin >> x;
		if(x > 0) {
			SGT::rt[i] = SGT::rt[i - 1];
			SGT::modify(i, 0, SGT::rt[i], 1, n);
			a[i] = x;
		} else {
			int p = SGT::query(-x, SGT::rt[i - 1], 1, n);
			SGT::rt[i] = SGT::rt[p - 1];
			SGT::modify(i, -x, SGT::rt[i], 1, n);
			a[i] = a[p - 1];
		}
		cout << a[i] << '\n';
	}
}

int main() {
	ios::sync_with_stdio(false);
	cin.tie(0), cout.tie(0);
	int T = 1;
	// cin >> T;
	while(T--) solve();
	return 0;
}
```
