今天老师讲了这题，感觉非常神奇。为什么都用费用流做？明明贪心就可以啊。

首先，把所有点按照 $x$ 坐标第一关键字、$y$ 坐标第二关键字排序。维护两个单调栈，存储点的 $y$ 坐标与其下标（实际上代码中用的是 `vector`，因为不需要真的删除）。

对于每个点，如果能直接给第一个人吃就直接插入第一个单调栈，否则，二分找出第一个大于等于该点 $y$ 坐标的点，考虑将其插入到第二个单调栈中。

同样，如果能直接给第二个人吃就直接插入第二个单调栈，否则，在第二个单调栈中二分，找出第一个大于等于该点 $y$ 坐标的点，直接插入即可。

注意不能先求一个 LIS，再去掉再求一次，因为第一次 LIS 可能会把某些位置的最优选择用掉，导致第二个 LIS 无法增长。

实现有些细节，$y$ 坐标有可能相同，需要用下标（$x$ 坐标）作为第二关键字二分。

```cpp
#include <bits/stdc++.h>
using namespace std;
#define eb emplace_back
#define mp make_pair
typedef pair<int, int> node;
#define x first
#define y second
const int N = 2005;
int n;
node a[N];
vector<node> s[2];
int main() {
	scanf("%d", &n);
	for (int i = 1; i <= n; i++) scanf("%d%d", &a[i].x, &a[i].y);
	sort(a + 1, a + 1 + n);
	for (int i = 1; i <= n; i++) {
		if (s[0].empty() || a[i].y >= s[0].back().x) s[0].eb(mp(a[i].y, i));
		else {
			auto it0 = lower_bound(s[0].begin(), s[0].end(), mp(a[i].y, i));
			if (s[1].empty() || (*it0).x >= s[1].back().x) s[1].eb(*it0);
			else {
				auto it1 = lower_bound(s[1].begin(), s[1].end(), *it0);
				*it1 = *it0;
			}
			*it0 = mp(a[i].y, i);
		}
	}
	printf("%d", s[0].size() + s[1].size());
}
```
