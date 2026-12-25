平面最小，容易联系到 KDT，只需要借鉴 KDT 的平面分治思想就可以了。

平面分治类似于序列分治。假设当前处理的点集为 $S$，通过一条直线将点集分为 $T$ 和 $S - T$ 两部分，处理跨越这两部分的答案，再递归处理两部分内部的答案。

分治的重点和瓶颈都在于处理跨越两部分的答案。本题中，这种答案就是类似这样的三角形。（绿线是分割线，一般为了方便会把点按 $x$ 坐标排序然后直接取中点的 $x$ 坐标为分割线）

![](https://cdn.luogu.com.cn/upload/image_hosting/pber6ydz.png)

因为三角形两边之和大于（本题中也可以等于）第三边，所以如果希望找到周长不劣于 $2d$ 的三角形，那么该三角形的顶点一定在分割线两侧各延伸 $d$ 的范围内。只需取出这些点并按 $y$ 坐标排序，暴力处理即可。而 $2d$ 的上界可以在递归处理两部分的时候求出。

如果一直 WA on #10 可以试试改一下 `dis` 函数的实现。

```cpp
#include <iostream>
#include <algorithm>
#include <math.h>
#include <vector>
#include <iomanip>

using namespace std;

int n;
struct node {
	int x, y;
	inline bool operator<(const node &nd) const { return x < nd.x; }
} a[200005];

static inline double pow2(double x) { return x * x; }
static inline double dis(int x, int y) { return sqrt(pow2(a[x].x - a[y].x) + pow2(a[x].y - a[y].y)); }
static inline double C(int i, int j, int k) { return dis(i, j) + dis(j, k) + dis(i, k); }

double ans = 1e9;

static inline void solve(int l, int r) {
	if (r - l < 2) return;
	if (r - l == 2) {
		ans = min(ans, C(l, l + 1, l + 2));
		return;
	}
	int mid = (l + r) >> 1;
	solve(l, mid);
	solve(mid + 1, r);
	double lim = ans / 2.;
	vector<int> vec;
	for (int i = l; i <= r; ++i) if (abs(a[i].x - a[mid].x) <= lim) vec.push_back(i);
	sort(vec.begin(), vec.end(), [](const int &x, const int &y) { return a[x].y < a[y].y; });
	int siz = vec.size();
	for (int i = 0; i < siz; ++i) {
		for (int j = i + 1; j < siz && abs(a[vec[i]].y - a[vec[j]].y) <= lim; ++j) {
			for (int k = i + 1; k < j; ++k) {
				ans = min(ans, C(vec[i], vec[j], vec[k]));
			}
		}
	}
}

signed main() {
	ios::sync_with_stdio(false);
	cin.tie(0);
	cout.tie(0);
	cin >> n;
	for (int i = 1; i <= n; ++i) cin >> a[i].x >> a[i].y;
	sort(a + 1, a + n + 1);
	solve(1, n);
	cout << fixed << setprecision(6) << round(ans * 1e6) / 1e6 << endl;
	return 0;
}
```
