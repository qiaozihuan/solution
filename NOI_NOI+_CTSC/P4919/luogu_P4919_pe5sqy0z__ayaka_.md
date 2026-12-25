### 思路

此题类似于 [P1972 [SDOI2009] HH的项链](/problem/P1972)。

首先有显然的离线莫队做法。只要提前统计每个颜色的总数，然后统计区间内和区间外的差值 $\le k$ 的有几个即可。莫队很容易实现。但是 $O(n\sqrt n)$ 只能拿 $50$ 分。

考虑树状数组，将区间按右端点排序后离线处理。先假设这个序列只有一种颜色。枚举右端点，设右端点及其以前有 $x$ 个蘑菇，右端点后有 $y$ 个。我们找左端点为多少时，这个颜色可以产生贡献。设左端点为 $a$。可得需满足以下两个不等式：

-  $y-x+2a\le k$
-  $x-y-2a\le k$

移项后得：

$\frac{x-y-k}{2}\le a \le \frac{x-y+k}{2}$

然后在树状数组上把最后一个满足此式的位置的，即上界赋为 $1$，左侧最后一个不满足此式的，即下界的前一个赋为 $-1$，查询即可。上界超出 $a$ 则上界改为  $a$，下界超出边界则无视。原理可以自行查阅 P1972 中的原理。多种颜色时，将赋值的端点 $a$ 改为此颜色的蘑菇第 $a$ 次出现的位置即可。时间复杂度 $O(n\log n)$。

注意实际左端点是从 $1$ 开始因此要把求出的 $a$ 的上界下界 $+1$。

### 代码


```cpp
#include<bits/stdc++.h>
using namespace std;
#define int long long
int n, m, k, col[1000005], now[1000005], p[1000005], t[1000005], ans[1000005], tot;
//col：此颜色出现的次数。now：右端点枚举到此刻时此颜色出现的次数。
//p：原序列。t：树状数组。ans：答案。 
vector<int> e[1000005];
//e：此颜色从小打到大每一次出现的位置。 
pair<int, int> lst[1000005];
//lst：此颜色上一次的操作。（用于清空上一次赋值） 
int lowbit(int x) {
	return x & (-x);
}
void add(int x, int d) {
	for (int i = x; i <= n; i += lowbit(i))
		t[i] += d;
}
int sum(int x) {
	int ans = 0;
	for (int i = x; i > 0; i -= lowbit(i))
		ans += t[i];
	return ans;
}
struct node {
	int l, r, id;
} a[5000005];
bool cmp(node x, node y) {
	return x.r < y.r;
}
signed main() {
	for (int i = 1; i <= 1e6 + 2; i++) {
		lst[i] = {0, 0};
		col[i] = now[i] = 0;
	}
	cin >> n >> m >> k;
	for (int i = 1; i <= n; i++) {
		cin >> p[i];
		col[p[i]]++;
	}
	for (int i = 1; i <= m; i++) {
		cin >> a[i].l >> a[i].r;
		a[i].id = i;
	}
	sort(a + 1, a + m + 1, cmp);
	for (int i = 1, l = 0, r = 0; i <= n; i++) {
		auto [ll, rr] = lst[p[i]];
		if (ll > 0) add(ll, 1);
		if (rr > 0) add(rr, -1);
		//将上一次的操作去除。 
		now[p[i]]++;
		e[p[i]].push_back(i);
		l = floor((now[p[i]] - (col[p[i]] - now[p[i]]) - k + 1) * 1.0 / 2);
		r = floor((now[p[i]] - (col[p[i]] - now[p[i]]) + k + 2) * 1.0 / 2);
		//此处比列出的式子大 1。参考最后一句话。 
		//注意使用 floor 是因为 C++ 默认向 0 取整。笔者因此被卡了 20 mins。 
		if (l > now[p[i]]) l = e[p[i]][now[p[i]] - 1];
		else if (l <= 0) l = 0;
		else l = e[p[i]][l - 1];
		if (r > now[p[i]]) r = e[p[i]][now[p[i]] - 1];
		else if (r <= 0) r = 0;
		else r = e[p[i]][r - 1];
		lst[p[i]] = {l, r};
		if (l > 0) add(l, -1);
		if (r > 0) add(r, 1);
		while (a[tot].r <= i && tot <= m) {
			if (a[tot].r == i) {
				ans[a[tot].id] = sum(i) - sum(a[tot].l - 1);
			}
			tot++;
		}
	}
	for (int i = 1; i <= m; i++) cout << ans[i] << "\n";
	return 0;
}
```
