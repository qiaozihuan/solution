阅读这篇题解前，请先阅读我的[银组第一题题解](https://www.luogu.com.cn/article/aqni5eqc)并深刻理解分界线和“转”理论。这里应该会讲一个比较形象的理论。

查询包括时间、人、目标。到底用银组第一题第一问的“转人”还是第二问的“倒着转目标”？

思考发现，连续的人经过转，如果达到最左侧，会在回到最右侧的过程中被插入新的人，无法维护。但是“倒着转目标”发现不会发生这种情况。

怎么形容我的想法呢？

把一个胡萝卜放在一个由大量刀片组成的板上刮，会刮出胡萝卜丝，这是很重要的结论，之后胡萝卜会缩小，你会获得连续的一段胡萝卜丝。

观察这个 $2x-t\in[-1,1]$ 组成的线。这里拿出我在银组第一题题解中放的图。

```text
t = 0 | 0.
t = 1 | 0.1.
t = 2 | 1 0.2
t = 3 | 0 1.2.3
t = 4 | 1 2 0.3 4
t = 5 | 2 0 1.3.4 5
t = 6 | 0 1 3 2.4 5 6
t = 7 | 1 3 2 0.4.5 6 7
t = 8 | 3 2 0 4 1.5 6 7 8
t = 9 | 2 0 4 1 3.5.6 7 8 9
```

如果一个目标被向右上不断转到恰好 $2x-t=1$，那么它就会退出左下方的“转”区。$x$ 就是答案。这就是我们的银组第一问。现在问题变成了一段目标转转转。

我们用同样的方法，先把 $r_2>\lfloor\frac t2\rfloor$ 的部分直接确定，把整个线段向右上方挪。这个线段经过 $2x-t\in[-1,1]$ 组成的线后，恰好踩到 $2x-t=1$ 的目标会被直接确定，因此每次刮会产生长度约等于当前长度 $\frac13$ 的确定目标，它们还是连续的，和 $[l_1,r_1]$ 求交后更新答案。模拟刮的过程求出最后的 $[l_2,r_2]$ 挪到的位置（这时刮完一次了显然新的 $l_2=0$），进行下一轮的移动和“刮”。

不断“刮”后产生 $\log_{\frac32}n$ 个连续段，模拟这个过程即可，时间复杂度 $O(T\times\log_{\frac32}n)$。

```cpp
#include <bits/stdc++.h>
#define all(x) (x).begin(), (x).end()
using namespace std;
#define int long long
using ll = long long;
using ull = unsigned long long;
using pii = pair<int, int>;
using vi = vector<int>;
using vvi = vector<vi>;
using vpii = vector<pii>;
int T, l1, r1, l2, r2, t, ans;
void check(int l, int r) {
	// cout << "check " << l << ' ' << r << endl;
	if (l < l1) {
		l = l1;
	}
	if (r > r1) {
		r = r1;
	}
	if (l <= r) {
		ans += r - l + 1;
	}
}
signed main() {
	cin >> T;
	while (T--) {
		cin >> l1 >> r1 >> l2 >> r2 >> t;
		ans = 0;
		if (l2 > t / 2) {
			check(l2, r2);
		} else {
			if (r2 > t / 2) {
				check(t / 2 + 1, r2);
				r2 = t / 2;
			}
			while (t > 0) {
				int d = 1 - r2 * 2 + t;
				d /= 3;
				l2 += d;
				r2 += d;
				t -= d;
				// cout << "move " << d << endl;
				// cout << '[' << l2 << ',' << r2 << "] " << t << endl;
				int f = 1 - r2 * 2 + t;
				// assert(f >= 0 && f <= 2);
				int c = r2 - l2 + 1;
				int g = (c + 2 - f) / 3;
				// cout << "got " << g << endl;
				check(r2 - g + 1, r2);
				if (t == 0) {
					break;
				}
				d = 1 - l2 * 2 + t;
				d /= 3;
				l2 += d;
				r2 += d;
				t -= d;
				// cout << "move " << d << endl;
				// cout << '[' << l2 << ',' << r2 << "] " << t << endl;
				if (t == 0) {
					break;
				}
				if (l2 * 2 - t == 1) {
					d--;
					l2--;
					r2--;
					t++;
				}
				r2 -= l2 + g;
				l2 = 0;
				t--;
				if (l2 < 0) {
					break;
				}
				// cout << '[' << l2 << ',' << r2 << "] " << t << endl;
			}
			if (l2 <= r2) {
				check(l2, r2);
			}
		}
		cout << ans << endl;
	}
	return 0;
}
```
