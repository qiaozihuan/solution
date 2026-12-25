笑点解析：考场上没仔细想以为是乱搞并写了剪枝，怕 T 于是：```up = (n <= 20000 ? 25 : 15)```，都设 $25$ 就过了；同时想到了优化成 $\log^2n$ 的结论但以为是假的。

不难发现最终的形式一定形如 $x\ominus(y\ominus ...)$。

尝试化简这个式子，有点困难。由于 $x\ominus y\le x$，因此答案的上界是所有数的 $\max$。

考虑什么时候能取到上界。设 $\max$ 的值为 $mx$，如果存在一个非 $mx$ 的数 $w$ 满足 $w$ 在二进制下被除了 $mx$ 和 $w$ 的其他数的 $\operatorname{or}$ 包含，则可以构造 $x=mx,y=w$ 使得答案为 $mx$。

做法比较经典：如果区间长度 $\ge \log V+2$，那么一定存在满足条件的 $y$ 能取到 $\max$。证明按顺序加入除了 $mx$ 之外的所有数，当前 $\operatorname{or}$ 为 $s$，加入的数为 $t$，若 $t$ 不满足条件则至少使 $s$ 二进制下 $1$ 的个数至少加 $1$，加 $\log V$ 次所有位上都是 $1$ 了，下一个数一定能作为满足条件的 $y$。

于是先求出所有区间的 $\max$ 和（这个用单调栈做是经典的），对于长度小的区间暴力枚举 $x,y$，如果用前后缀和优化除了 $x,y$ 的部分可以做到 $O(n\log^3n)$。加个 $x<ans$ 就不做的剪枝就能过了。

一个比较大胆的猜想是只有 $x$ 取最大值是有用的，但很好被 hack：三个数分别是 $(1100)_2,(1010)_2,(100)_2$。再大胆猜测一下，只有最大值和次大值有用，似乎找不出反例？

仔细思考一下，事实上就是对的。证明：对于长度为 $2$ 的情况显然。否则设最大值为 $fi$，次大值为 $se$。反证：若存在 $w\ne fi,w\ne se$ 作为 $x$ 最优：设 $fi,se$ 在二进制下的最长公共前缀长度为 $l_1$，$fi,w$ 为 $l_2$，显然 $fi,se,w$ 的最高位一定相同，即 $l_1,l_2>0$，否则构造 $x=fi$ 则可保留 $x$ 的最高位。若 $l_2<l_1$，则可以构造 $x=fi,y=w$，此时答案至少保留了 $fi$ 的前 $l_1$ 位，大于 $w$；若 $l_2=l_1$，那么此时构造 $x=fi,y=w$ 则可保留 $x$ 的前 $l_1+1$ 位，也必定比 $w$ 大，矛盾！

因此只用算 $x$ 为最大值和次大值两种情况，复杂度被优化为 $O(n\log^2n)$（事实上如果剪枝再用力一点直接按 $a$ 从到小跑不用发现这个结论也算写出了正解（））。

```cpp
#include <bits/stdc++.h>
#define int long long 
using namespace std;
const int N = 2e5 + 5;
const int P = 998244353;
int a[N], l[N], r[N], sl[N], sr[N], b[N];
stack <int> q;
inline int cal(int l, int r) {
	int res = 0, mx = 0, smx = 0;
    for (int i = l; i <= r; i++) {
        if (!mx || a[i] >= a[mx]) smx = mx, mx = i;
        else if (!smx || a[i] > a[smx]) smx = i;
    }
	for (int i = l; i <= r; i++) {
        if (i != mx && i != smx) continue; 
		sl[l - 1] = sr[r + 1] = 0;
		for (int j = l; j <= r; j++)
			sl[j] = sl[j - 1] | (j == i ? 0 : a[j]);
		for (int j = r; j >= l; j--)
			sr[j] = sr[j + 1] | (j == i ? 0 : a[j]);
		for (int j = l; j <= r; j++)
			if (i ^ j) res = max(res, (sl[j - 1] | sr[j + 1] | ~a[j]) & a[i]); 
	} return res; 
}
signed main() {
	ios::sync_with_stdio(false);
	cin.tie(0), cout.tie(0);
	int n; cin >> n;
	for (int i = 1; i <= n; i++) cin >> a[i];
	for (int i = 1; i <= n; i++) {
		while (q.size() && a[q.top()] <= a[i]) q.pop();
		if (q.size()) l[i] = q.top(); q.push(i);
	}
	while (!q.empty()) q.pop();
	for (int i = n; i >= 1; i--) {
		while (q.size() && a[q.top()] < a[i]) q.pop();
		r[i] = q.size() ? q.top() : n + 1; q.push(i);
	}
	int ans = 0;
	for (int i = 1; i <= n; i++)
		ans = (ans + (i - l[i]) * (r[i] - i) % P * a[i]) % P;
	for (int i = 1; i < n; i++) 
		for (int j = i + 1, mx = a[i]; j <= i + 25; j++) {
			mx = max(mx, a[j]); int res = cal(i, j);
			ans = (ans - mx + res + P) % P;
		}
	cout << ans << '\n';
	return 0; 
}
```
