这题要有些注意力。

观察到其实灵能总和是不会变的，对于第 $i$ 个位置传输，对 $i+1$ 之后的没有影响，而对 $i-2$ 之前的也没有影响，只是第 $i$ 位和第 $i-1$ 位的前缀和互换。

所以就变成了一道前缀和交换的题目，要使得相邻项之差最小。

因为原题求$ a_i$ 的绝对值的最大值，所以$ a_1$ 和 $a_0$ 的差应是 $|a_1|$ ，又因为可操作位置再 $ (1,n)$ 之间，我们转化后是和前一个位置交换，所以 $ a_0$，和 $a_n $ 无法被交换。

接下来我们就开始贪贪贪。

### First Greed

因为我们可以任意交换 $1∼n-1$ 的数，所以在 $1∼n-1$ 中，直接排序可以是差值最小。

### Second Greed

还是因为我们可以任意交换 $1∼n-1$ 的数，所以 $a_0$ 和 $a_n$ 也可以交换，只是要不要把中间倒置的问题。

所以我们可以设 $L=\min(a_0,a_n)$，放在第 0 位上，$R=\max(a_0,a_n)$， 放在第 $n$ 位上。

### Third Greed

但是这样放完之后还有一个问题，就是可能 $a_1$，$a_n$ 极小，这样还是不太优，所以我们可以找到第一个比 $L$ 大的位置 $x$，将由 $a_x$ 到 $a_1$ 中间比 $a_1$ 大的一部分转到 $a_1$ 左侧，变成新 $a_1$，使得 $L$ 与 $a_1$ 的差值变小。另一侧，找到最大值 $a_n-1$ 把 $a_x+1$ 到 $a_n-1$ 中的一部分数放到 $a_n-1$ 右侧。

有人会说，那最小的不就没了吗？但是，我们的答案取决于最大值，使最小值变大但是最大值变小在贪心的角度想就是正确的。

### Last Greed

但是，中间的数到底要放在靠近 $L$ 侧还是 $a_x$ 侧呢？

我们发现，其实与我们要放的数无关，只与上一个放到  $a_x$ 侧的数，和上一个放到 $L$ 侧数的大小关系有关，我们肯定要放到较大的一边。如果放到较小的一边，下次要放到较大的一边答案会更大，更不优。

![](https://cdn.luogu.com.cn/upload/image_hosting/wat62o88.png)

如图，对于 $p$ 和 $ q$ ，将 $p$ 放在 $a_x$ 侧显然更优，因为如果 $ p$ 放到 $ L$  侧对于 $ q $ 来说 $a_x-q>L-q$ 更加不优，所以不能太贪心追求当前最小，全局最小才是最小。

另一侧还是同理，只不过计算答案和大小关系反过来，原因一样。

然后就是这样，完结了。

### Code:

```cpp
#include <bits/stdc++.h>
#define int long long
using namespace std;
void solve() {
	int n;
	cin >> n;
	vector< int > a(n + 1), s(n + 1);
	for (int i = 1; i <= n; i++) cin >> a[i], s[i] = s[i - 1] + a[i];
	sort(s.begin() + 1, s.begin()+n);//排序
	int l = 0, r = s[n];
	if (l > r) swap(l, r);
	int m = lower_bound(s.begin() + 1, s.begin()+n, l) - s.begin();//找最大值
	int ll = l, rr = s[m];
	int ans = 0;
	for (int i = m; i >= 1; i--) {
		if (ll < rr) swap(ll, rr); //用交换代替放到某侧，你想写if也行，就差一行
		ans = max(ans, ll - s[i]);
		ll = s[i];
	}
	ans = max(ans, abs(rr - ll));
    ll = s[m],rr = r;
	for (int i = m + 1; i < n; i++) {
		if (ll > rr) swap(ll, rr);  // here!!!
		ans = max(ans, s[i] - ll);  // here!!!
		ll = s[i];
	}
	ans = max(ans, abs(rr - ll));
	cout << ans << "\n";
}
signed main() {
	int t;
	cin >> t;
	while (t--) solve();
}
```
