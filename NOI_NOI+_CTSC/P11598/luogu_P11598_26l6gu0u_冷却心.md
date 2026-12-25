Slope Trick 板题，不知道之前为什么不会做。

记 $f_i (x)$ 表示第 $i$ 个柱子放 $x$ 个立方体，使得前 $i$ 个柱子满足要求，最小的花费。那么显然有转移： 
$$ f_i (x) \leftarrow |S_i - x| + \min_{x - H \le y \le x + H} f_{i-1}(y). $$ 
注意到 $f_i (x)$ 下凸，证明考虑归纳法，首先 $f_1(x)$ 是一个绝对值，显然下凸，如果已知 $f_i (x)$ 下凸，那么它连续一段取 $\min$ 同样下凸，加上一个绝对值的凸函数仍保持凸性，所以 $f_{i+1}(x)$ 也是下凸的。

所以考虑 slope trick。我们维护斜率为 $0$ 的底部的左右两侧的斜率变化点的集合即可。取 $\min$ 操作相当于左侧集合整体减去 $H$，右侧集合整体加上 $H$，而加上绝对值函数相当于插入两个 $S_i$ 点，这个时候要注意分讨：

- 如果 $S_i$ 落在原来斜率为 $0$ 的部分那么左右各加入一个 $S_i$，此时 $S_i$ 恰好为函数最小值，答案不变。
- 如果 $S_i$ 落在左侧集合内，那么因为它给斜率加了 $2$，所以左侧集合的最右端点变成了上升的部分，要移动到右侧集合，并且造成函数最小值变化，也就是答案的变化。当 $S_i$ 落在右侧集合同理。

支持全局加法，查询集合 $\min/\max$ 的数据结构选择优先队列或者 `multiset` 然后做完了。

```cpp
#include <bits/stdc++.h>
#define LL long long
using namespace std;
const int N = 2e5 + 10;
int n, H, A[N];
multiset<LL> s1, s2; LL tag1, tag2, Ans = 0;
int main() {
	freopen(".in", "r", stdin); freopen(".out", "w", stdout);
	ios :: sync_with_stdio(0); cin.tie(0); cout.tie(0);
	cin >> n >> H;
	for (int i = 1; i <= n; i ++) cin >> A[i];
	s1.insert(A[1]); s2.insert(A[1]);
	for (int i = 2; i <= n; i ++) {
		tag1 -= H, tag2 += H;
		if (*s1.rbegin() + tag1 >= A[i]) {
			s2.insert(*s1.rbegin() + tag1 - tag2); s1.erase(s1.find(*s1.rbegin()));
			s1.insert(A[i] - tag1); s1.insert(A[i] - tag1);
			Ans += *s2.begin() + tag2 - A[i];
		} else if (*s2.begin() + tag2 <= A[i]) {
			s1.insert(*s2.begin() + tag2 - tag1); s2.erase(s2.find(*s2.begin()));
			s2.insert(A[i] - tag2); s2.insert(A[i] - tag2);
			Ans += A[i] - *s1.rbegin() - tag1;
		} else s1.insert(A[i] - tag1), s2.insert(A[i] - tag2);
		while (!s1.empty() && *s1.begin() + tag1 < 0) s1.erase(s1.find(*s1.begin()));
	} cout << Ans << "\n";
	return 0;
}
```
