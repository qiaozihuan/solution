## 思路
如同其他题解所讲，可以将 $[l,r]$ 操作变成将 $[l,r]$ 修改为共差为 $+1$ 的等差数列。

那么如何求次数，对于一个等差数列，我们发现如果第一个需要维修，那么后面的全都要维修，所以我们在 ODT 中需要维护上一次维修时间，然后由于有多种询问，我们考虑离线下来，排序，这样子我们发现一定是一个前缀需要修改，假设我当前的时间为 $w$ 而上一次修改为 $lst$ 那么小于等于 $w - lst - 1$ 的就是需要修改的，这个我们可以二分得到，然后用差分前缀和维护即可。

```cpp
#include <iostream>
#include <algorithm>
#include <map>
#define int long long

using namespace std;

const int MaxN = 2e5 + 10; 

struct S {
	int x, id;
	
	bool operator<(const S &j) const {
		return x < j.x;
	}
} q[MaxN];

int l[MaxN], r[MaxN], d[MaxN], ans[MaxN], n, m, Q;
map<int, int> st;

void split(int p) {
	auto it = prev(st.upper_bound(p));
	st.insert(it, {p, it->second + (p - it->first)});
}

int length(auto it) {
	return (next(it) == st.end() ? n + 1 : next(it)->first) - it->first;
}

void assign(int l, int r, int w, int sum = 0) {
	split(r + 1), split(l), sum = w;
	for (auto it = st.find(l); it->first != r + 1; it = st.erase(it)) {
		int i = upper_bound(q + 1, q + Q + 1, (S){sum - it->second - 1, 0}) - q - 1;
		if (i >= 0) d[i] += length(it);
		sum += length(it);
	}
	st[l] = w;
}

signed main() {
	cin >> n >> m >> Q;
	for (int i = 1; i <= m; i++) {
		cin >> l[i] >> r[i];
	}
	for (int i = 1; i <= Q; i++) {
		cin >> q[i].x, q[i].id = i;
	}
	st[1] = 1e14, q[0].x = -1;
	sort(q + 1, q + Q + 1);
	for (int i = 1, sum = 1; i <= m; i++) {
		assign(l[i], r[i], sum), sum += r[i] - l[i] + 1;
	}
	for (int i = Q; i >= 1; i--) {
		d[i] += d[i + 1], ans[q[i].id] = d[i];
	}
	for (int i = 1; i <= Q; i++) {
		cout << ans[i] << " ";
	}
	return 0;
} 
```
