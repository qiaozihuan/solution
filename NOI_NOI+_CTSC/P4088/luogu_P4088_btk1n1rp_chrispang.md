我们充分发扬人类智慧。

首先将题目给定的弹弓复制一份，分别叫 $g,p$。之后 $g$ 按 $x$ 排序，$p$ 按 $y$ 排序。

接着对于题目给定的运输操作 $a,b$，使用二分找到 $g$ 中第一个元素 $i$ 使得 $x_{g_i}\ge a$，另一个则是找到 $g$ 中第一个元素 $j$ 使得 $y_{p_j}\ge b$。

之后分别在 $g,p$ 的 $[i-1000,i+1000]$ 与 $[j-1000,j+1000]$ 寻找答案就行了。

> Q：为什么这样做可以过？
> 
> A：因为两个数组分别使 $|x-a|$ 与 $|y-b|$ 的值较小，在随机数据下还是比较强的。

> Q：怎么卡掉这种算法？
> 
> A：把 $n,m$ 开到 $10^5$，其中 $\frac{n}{2}$ 的弹弓放 $[x=1,y=10^9,t=10^9]$ 这种数据，后面的弹弓随机。之后再查询一个 $[a=1,b=10^9]$ 就可以卡掉了。因为一定存在随机弹弓优于构造弹弓，而这种算法会大量查询构造弹弓，无法找到最优弹弓。

:::success[Code]

```cpp line-numbers
#include <bits/stdc++.h>
using namespace std;

const int N = 1e5 + 10;

struct Gong {
	int x, y, t;
} g[N], p[N];

int n, m;

bool cmp1(Gong a, Gong b) { return a.x < b.x; }
bool cmp2(Gong a, Gong b) { return a.y < b.y; }

int lower(int id, bool flag) {
	int l = 1, r = n, ans = n + 1;
	
	while (l <= r) {
		int mid = (l + r) >> 1;
		
		if (!flag) {
			if (g[mid].x >= id) ans = mid, r = mid - 1;
			else l = mid + 1;
		} else {
			if (p[mid].y >= id) ans = mid, r = mid - 1;
			else l = mid + 1;
		}
	}
	
	return ans;
}

int main() {
	ios::sync_with_stdio(0);
	cin.tie(0), cout.tie(0);
	
	cin >> n >> m;
	
	for (int i = 1; i <= n; i++) {
		cin >> g[i].x, p[i].x = g[i].x;
		cin >> g[i].y, p[i].y = g[i].y;
		cin >> g[i].t, p[i].t = g[i].t;
	}
	
	sort(g + 1, g + n + 1, cmp1);
	sort(p + 1, p + n + 1, cmp2);
	
	for (int i = 1, st, ed; i <= m; i++) {
		cin >> st >> ed;
		
		int ans = abs(st - ed);
		int gid = lower(st, 0);
		int pid = lower(ed, 1);
		
		for (int starting = max(1, gid - 1000), ending = min(n, gid + 1000); starting <= ending; starting++)
			ans = min(ans, g[starting].t + abs(g[starting].x - st) + abs(g[starting].y - ed));
		
		for (int starting = max(1, pid - 1000), ending = min(n, pid + 1000); starting <= ending; starting++)
			ans = min(ans, p[starting].t + abs(p[starting].x - st) + abs(p[starting].y - ed));
		
		cout << ans << "\n";
	}
	
	return 0;
}
```
:::
