模拟赛遗憾错失场蓝 /ll

这个限制直接做太难搞了。于是我们钦定一种宝石不能选，那么就变成了找到最大的矩形。

考虑扫描线。扫描线扫到高度 $h$ 时，就考虑 $y_i=h$ 这个点 $i$。容易发现这个矩形一定由三个点或是边界围成，那么我们考虑计算以 $i$ 为上边界的答案，而左边界和右边界可以开 $k$ 个 set 然后二分求出。

配合树状数组维护区间和即可。时间复杂度 $O(n\log n)$。

:::success[AC code]
```cpp
#include <bits/stdc++.h>
#define ll long long
#define ull unsigned long long
#define rep(i, l, r) for(int i = l; i <= r; i++)
#define req(i, r, l) for(int i = r; i >= l; i--)
#define pb push_back
using namespace std;
inline int rd() {
	int res = 0, f = 1; char ch;
	while(ch < '0' || ch > '9') {if(ch == '-') f = -1; ch = getchar();}
	while('0' <= ch && ch <= '9') res = (res << 3) + (res << 1) + (ch ^ 48), ch = getchar();
	return res * f;
}
const int N = 2e5 + 8;
int n, k;
int x[N], y[N], c[N];
int a[N], b[N];
struct BIT {
	#define lowbit(x) x & -x;
	int c[N], len;
	void init(int l) {
		len = l;
		rep(i,1,len) c[i] = 0;
	}
	void upd(int pos, int v) {
		while(pos <= len) {
			c[pos] += v;
			pos += lowbit(pos);
		} 
	}
	int qry(int pos) { 
		int res = 0;
		while(pos) {
			res += c[pos];
			pos -= lowbit(pos);
		}
		return res;
	}
	int get(int l, int r) {
		return qry(r) - qry(l - 1);
	}
}fenwick;
set<int> S[N];
vector<int> vec[N];
void solve() {
	n = rd(), k = rd();
	rep(i, 1, n) {
		a[i] = x[i] = rd(), 
		b[i] = y[i] = rd();
		c[i] = rd(); 
	}
	sort(a + 1, a + n + 1);
	int len = unique(a + 1, a + n + 1) - a - 1;
	rep(i, 1, n) x[i] = lower_bound(a + 1, a + len + 1, x[i]) - a;
	sort(b + 1, b + n + 1);
	fenwick.init(len);
	rep(i, 1, k) S[i].clear(), S[i].insert(0), S[i].insert(len + 1);
	int high = unique(b + 1, b + n + 1) - b - 1;
	rep(i, 1, high) vec[i].clear();
	rep(i, 1, n) y[i] = lower_bound(b + 1, b + high + 1, y[i]) - b, vec[y[i]].pb(i);
	int ans = 0; 
	rep(h, 1, high) {
		for(auto i: vec[h]) {
			auto nxt = S[c[i]].lower_bound(x[i]);
			int r = *nxt; int l = *(--nxt);
			if(r == x[i]) continue;
			ans = max(ans, fenwick.get(l + 1, r - 1));  
		}
		for(auto i: vec[h]) {
			fenwick.upd(x[i], 1);
			S[c[i]].insert(x[i]);
		}
	}
  	rep(i, 1, k) {
  		for(auto it = S[i].begin(); it != S[i].end(); ) {
  			auto tmp = it; it++;
  			if(it == S[i].end()) break;
  			ans = max(ans, fenwick.get((*tmp) + 1, (*it) - 1));
  		}
  	}
	cout << ans << "\n";
}
int main() {
   // freopen("jewels.in", "r", stdin);
 //   freopen("jewels.out", "w", stdout);
	int T = rd();
	while(T--) solve();
	return 0;
}
```
:::
