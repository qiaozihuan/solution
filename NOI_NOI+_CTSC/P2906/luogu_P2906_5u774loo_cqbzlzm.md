摘抄自[我的博客](https://www.luogu.com.cn/article/ur9n70t7)

先把曼哈顿距离转换为切比雪夫距离，然后按照 $x$ 坐标排序，用指针维护一个 $x$ 坐标差小于等于 $C$ 的区间，然后用 `set` 来维护 $y$。显然每次我们合并在 $y$ 上的前驱后继即可。

```cpp
#include <bits/stdc++.h>
using namespace std;
#define int long long
const int MAXN = 1e5;
struct node {
    int x, y;
    friend bool operator < (node a, node b) {
        return a.x < b.x || a.x == b.x && a.y < b.y;
    }
}a[MAXN + 5];
int n, C;
int fa[MAXN + 5], cnt[MAXN + 5];
set<node> s;
int find(int x) {
	return fa[x] == x ? x : fa[x] = find(fa[x]);
}
bool merge(int x, int y) {
    int fx = find(x), fy = find(y);
    if (fx == fy) return 0;
    fa[fx] = fy;
    cnt[fy] += cnt[fx];
    return 1;
}
signed main() {
	scanf("%lld%lld",&n, &C);
	for (int i = 1; i <= n; i ++) {
		int x, y;
		scanf("%lld%lld", &x, &y);
		a[i] = {x + y, x - y};
	}
    for (int i = 1; i <= n; i ++) fa[i] = i, cnt[i] = 1;
    sort(a + 1, a + 1 + n);
	s.insert((node){-(1ll<<60), 0}), s.insert((node){(1ll<<60), 114514});
	s.insert((node){a[1].y, 1});
    int L = 1;
	for (int i = 2; i <= n; i ++) {
		while (a[i].x - a[L].x > C) s.erase(s.lower_bound((node){a[L].y, L})), L ++;
		auto it = s.lower_bound((node){a[i].y, 0});
		if (it->x - a[i].y <= C) merge(i, it->y);
		-- it;
		if (a[i].y - it->x <= C) merge(i, it->y);
		s.insert((node){a[i].y, i});
	}
	int ans = 0, mx = 0;
	for (int i = 1; i <= n; i ++)
        if(find(i) == i) {
            ans ++;
            mx = max(mx, cnt[i]);
        }
	printf("%lld %lld",ans, mx);
	return 0;
}
```
