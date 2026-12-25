## 题意简述

有一个凸多边形，顶点按逆时针顺序给出。多边形外部有若干可以安装照明灯的位置。每个照明灯能照亮多边形外部边界的一部分。

求最少需要选几个照明灯才能把多边形的所有外部边界都照亮？如果做不到，输出 $-1$；否则输出最少数量以及任意一种选取方案。

## 思路

定理：一个照明灯能照到的外部边界的边是一个区间。

证：挺显然的，反证法即可。

至于如何求这个区间，就相当于求这个点与凸多边形的切线。对于每个照明灯，暴力查找即可。

问题变为需要几条线段可以覆盖整个环。

有一个经典套路：断环成链，枚举起点。

有一个显然的贪心：从一固定位置开始往后走，每一次要尽量走得远。可以用决策包容性来证明。走得越远，就能越快把环走完。

最坏情况下，时间复杂度 $O(Tn^2 + Tnm)$。

::::success[AC code]{close}
```cpp
#include <bits/stdc++.h>
using namespace std;
constexpr int N = 1e3 + 5;
int T, n, m, L[N], R[N], add[N], idx[N];
vector<int> ans;
class Point {
public:
	long long x, y;
	inline friend Point operator - (Point p1, Point p2) { return { p1.x - p2.x, p1.y - p2.y }; } // 构建向量
	inline friend long long mul(Point p1, Point p2) { return 1ll * p1.x * p2.y - 1ll * p1.y * p2.x; } // 向量叉积
} p[N], q[N];
int main() {
	ios::sync_with_stdio(false);
	cin.tie(nullptr);
	cout.tie(nullptr);
	cin >> T;
	while (T--) {
		cin >> n >> m;
		// 本题使用 0-index 方便一些
		for (int i = 0; i <= n - 1; ++i) cin >> p[i].x >> p[i].y;
		for (int i = 0; i <= m - 1; ++i) cin >> q[i].x >> q[i].y;
		// 清空
		for (int i = 0; i <= n - 1; ++i) add[i] = idx[i] = 0;
		for (int i = 0; i <= m - 1; ++i) {
			L[i] = 0, R[i] = 0;
			for (int j = 0; j <= n - 1; ++j) {
				if (mul(p[L[i]] - q[i], p[j] - q[i]) > 0) L[i] = j; // 扩展区间
				if (mul(p[R[i]] - q[i], p[j] - q[i]) < 0) R[i] = j; // 扩展区间
			}
			for (int j = 0; j <= (R[i] - L[i] + n) % n - 1; ++j) {
				int cur = (L[i] + j) % n;
				if ((R[i] - cur + n) % n > add[cur]) add[cur] = (R[i] - cur + n) % n, idx[cur] = i; // 更新一次最远能走的距离
			}
		}
		ans.clear();
		ans.resize(1e4);
		for (int i = 0; i <= n - 1; ++i) {
			int pos = i, rem = n;
			vector<int> temp;
			while (rem > 0) { // 还没走完一圈
				if (add[pos] == 0) break; // 无法覆盖
				rem -= add[pos];
				temp.push_back(idx[pos]); // 更新编号集合
				pos = (pos + add[pos]) % n; // 走到下一个位置
				if (rem <= 0 && temp.size() < ans.size()) ans = temp; // 更新答案
			}
		}
		if (ans.size() == 1e4) cout << -1 << '\n'; // 无法覆盖
		else {
			cout << ans.size() << '\n';
			for (unsigned int i = 0; i < ans.size(); ++i) cout << ans[i] + 1 << " \n"[i == (int)ans.size() - 1];
		}
	}
	return 0;
}
```
::::
