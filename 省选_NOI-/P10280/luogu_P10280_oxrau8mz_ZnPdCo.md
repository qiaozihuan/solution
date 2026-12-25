提供一种 $O(n)$ 做法。

我们设 $d_i$ 的绝对值表示**最远**能够到达 $i$ 且**未被匹配**的元素个数。若 $d_i>0$，则这些元素都是 $S_x=1,T_x=0$ 的（称为 $1$ 元素）；若 $d_i<0$，则这些元素都是 $S_x=0,T_x=1$ 的（称为 $-1$ 元素）。发现不存在即既有 $1$ 元素又有 $-1$ 的 $i$，因为这样的话 $1$ 元素和 $-1$ 元素可以相互交换以抵消。

考虑将 $i$ 从小到大扫，假设当前考虑到第 $i$ 个元素的匹配问题。

首先对于 $j<i$ 的位置，我们需要花费 $|d_j|$ 的代价，将他们都向右移动 $k$ 位作为新的最远能够到达的位置，因为它们无法与第 $i$ 位及之后的位匹配了。

接下来我们判断 $i$ 能否与距离 $i$ 最近的 $d_j$ 匹配（能被匹配当且仅当元素正负性不同，即一个是 $1$ 元素一个是 $-1$ 元素），如果可以，我们将 $d_j$ 与 $d_i$ 匹配，如果不可以，说明两个元素正负性是相同的，那么元素 $j$ 之所以没有匹配，是因为和它匹配的元素也没有匹配上，以此类推，说明后面的都没有匹配上，那么我们就不需要往下面搜索了，作为未被匹配的元素加入 $d_i$，由后面的元素来匹配。

我们使用双端队列来修改可以做到 $O(n)$ 的复杂度。

```cpp
#include <bits/stdc++.h>
using namespace std;
#define ll long long
#define N 2000010
ll n, k, ans;
char s[N], t[N];
deque<pair<ll, ll> > deq;
int main() {
	scanf("%lld %lld %s %s", &n, &k, s + 1, t + 1);
	for(ll i = 1; i <= n; i ++) {
		ll d = s[i] - t[i];
		while(deq.size() && deq.begin()->first < i) {	// 对于最远能够到达距离小于i的元素，我们花费abs的代价将它们向后移动k个单位
			ans += abs(deq.begin()->second);
			deq.push_back(make_pair(deq.begin()->first + k, deq.begin()->second));
			deq.pop_front();
		}
		if(s[i] != t[i]) {
			if(deq.size() && deq.begin()->second * d < 0) {	// 如果能被匹配
				deq.begin()->second += d;
				if(deq.begin()->second == 0) {
					deq.pop_front();
				}
			} else {	// 加入未被匹配队列
				if(deq.size() && deq.begin()->first == i) {
					deq.begin()->second += d;
				} else {
					deq.push_front(make_pair(i, d));
				}
			}
		}
	}
	printf("%lld", ans);
}
```
