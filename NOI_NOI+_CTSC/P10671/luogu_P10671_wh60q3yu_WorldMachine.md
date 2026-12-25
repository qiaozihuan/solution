为了使答案最大，肯定只会选择在答案向量上投影为正的向量，也即选取的所有向量在同一半平面内。

于是考虑枚举半平面，这可以通过双指针实现。由于不一定要选出半平面中所有的点，因此要在移动右端点的过程中统计答案。
```cpp
#include <bits/stdc++.h>
using namespace std;
typedef long long ll;
const int N = 200005;
const double pi = acos(-1);
int n;
ll Sx, Sy, sx, sy, ans;
struct point { int x, y; } a[N];
double angle(point a) { return atan2(a.y, a.x); }
bool cmp(point a, point b) { return angle(a) < angle(b); }
int main() {
	ios::sync_with_stdio(0);
	cin.tie(0), cout.tie(0);
	cin >> n;
	for (int i = 1; i <= n; i++) cin >> a[i].x >> a[i].y, Sx += a[i].x, Sy += a[i].y;
	sort(a + 1, a + 1 + n, cmp);
	for (int l = 1, r = 1; l <= n; l++) {
		while (r <= n && angle(a[r]) - angle(a[l]) < pi + 1e-8) sx += a[r].x, sy += a[r].y, ans = max({ans, sx * sx + sy * sy, (Sx - sx) * (Sx - sx) + (Sy - sy) * (Sy - sy)}), r++;
		sx -= a[l].x, sy -= a[l].y;
		ans = max({ans, sx * sx + sy * sy, (Sx - sx) * (Sx - sx) + (Sy - sy) * (Sy - sy)});
	}
	cout << ans;
}
```
