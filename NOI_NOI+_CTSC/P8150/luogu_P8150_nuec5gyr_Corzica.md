如果我们获得了整个串的最小值及其位置，我们显然可以通过 $n$ 次询问得到整个串。

我们现在的问题就是要找到这个最小值。

假设我们的最小值在 $[l,r]$ 这个区间内。如果它的大小在 $2$ 及以下，我们可以直接得到。

否则，我们把这个区间分成三段，分别为 $[l,u],[u+1,v],[v+1,r]$。

设这三个区间的区间和分别为 $a,b,c$，最小值分别为 $x,y,z$。

我们询问 $query(l,v)-query(l,u)$ 和 $query(u+1,r)-query(v+1,r)$。

若 $x$ 为最小值，则两数分别为 $b$ 和 $b+z-min(y,z)$。此时前一个数一定不大于后一个数。

若 $y$ 为最小值，则两数分别为 $b-y+x$ 和 $b-y+z$。两数一定不等。

当 $z$ 为最小值的时候情况和 $x$ 最小时类似，后一个数不小于前一个数。

我们发现，每一次操作一定能排除掉一个区间，反复操作即可得到答案。

询问区间可能不连续，但是不会影响到每一个区间的最小值，所以其实无关大雅。

代码：

```cpp
#include <bits/stdc++.h>
#define ull unsigned long long
#define ui unsigned int
using namespace std;
ull query(int l, int r);
ui get(int x);
ui a[1000005];
ull b[1000005];
bool vis[1000006];
inline int solve(int n) {
	int cnt = 0;
	for (int i = 1; i <= n; i++) {
		if (!vis[i]) b[++cnt] = i;
	}
	if (cnt == 1) {
		a[b[1]] = get(b[1]);
		return b[1];
	}
	if (cnt == 2) {

		a[b[1]] = get(b[1]), a[b[2]] = get(b[2]);
		if (a[b[1]] < a[b[2]]) return b[1];
		return b[2];
	}
	ui s = cnt / 3, ss = cnt * 2 / 3 ;
	ull u = query(b[1], b[ss]) - query(b[1], b[s]), v = query(b[s] + 1, b[cnt]) - query(b[ss] + 1, b[cnt]);
	if (u == v) {
		for (int i = s + 1; i <= ss; i++) vis[b[i]] = 1;
	} else if (u < v) {
		for (int i = ss + 1; i <= cnt; i++) vis[b[i]] = 1;
	} else {
		for (int i = 1; i <= s; i++) vis[b[i]] = 1;
	}
	return solve(n);
}
vector<ui> recover(int n) {
	vector<ui> ans(n);
	int x = solve(n);
	for (int i = 1; i <= n; i++) {
		if (i < x) b[i] = query(i, x);
		else if (i >= x) b[i] = query(x, i);
	}
	for (int i = 1; i <= n; i++) {
		if (a[i]) {
			ans[i - 1] = a[i];
			continue;
		}
		if (i < x) ans[i - 1] = b[i] - b[i + 1];
		else ans[i - 1] = b[i] - b[i - 1];
	}
	return ans;
}

```
