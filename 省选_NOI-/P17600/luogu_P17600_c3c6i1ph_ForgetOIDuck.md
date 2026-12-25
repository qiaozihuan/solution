出题人题解，不对我是不是出题人来着。

idea 来源：我在上厕所。但是我旁边的位置不知道为什么一直有人。

### 题意

有 $n$ 个人要上厕所。第 $i$ 个人在 $l_i$ 时刻进入，在 $r_i$ 时刻退出。厕所总共有 $n$ 个位置按照 $1\sim n$ 排成一排，每一个人可以选择一个位置。同一时刻两个人不能在同一个位置。若他进入时相邻位置上有 $x$ 个人则这个人会感受到 $x$ 的不舒适度。请构造一组给每个人安排位置的方案，使总的不舒适度最小。

### 思路

首先有一个显然的观察：设同一时刻厕所内的最大人数为 $k$。若 $k\le\lceil\dfrac{n}{2}\rceil$ 则答案是 $0$。因为我们可以将所有人分成 $k$ 组使得每组内没有时间区间重复的人，给每一组的所有人分配同一个奇数位置（如 $1,3,5,7\cdots$）即可保证任意两组之间的人不会相邻。

第二个观察：若 $k=n$ 则必然有一时刻所有人都在厕所内。此时必然只能铺满所有位置，答案为 $n-1$。

于是对于 $\lceil\dfrac{n}{2}\rceil<k\le n$，我们考虑一个**答案下界**：存在某一个时刻厕所内有 $k$ 个人。这些人最优的放置方式应该是：左半部分隔一个放一个，即放在奇数位置；右半边只能铺满。

经过计算左半边不连续的共 $n-k$ 个位置，右边铺满的共 $2\cdot k-n$ 个位置，该答案下界为 $2\cdot k-n-1$。

该下界能否取到？答案是**可以**！由于 $k>\lceil\dfrac{n}{2}\rceil$，将这 $n$ 个人分到 $k$ 组里，则**至多**有 $n-k$ 组包含 $\ge 2$ 个人！这 $\le n-k$ 组刚好能够被分到左边不连续的位置，则会造成贡献的右边每个位置都只会至多被分配一个人。所以答案就是 $2\cdot k - n - 1$！

代码实现也比较容易。时间复杂度 $O(n\log n)$。

### 代码

```cpp
#include <bits/stdc++.h>
using namespace std;
typedef long long ll;
ll T, n, k, cnt[200002], col[200002], stk[200002], len, p[200002], rk[200002];
pair<ll, ll> a[400002];
bool cmp(ll x, ll y) {
	return cnt[x] > cnt[y];
}
int main() {
	cin >> T;
	while (T -- ) {
		cin >> n; k = 0; len = 0;
		for (ll l, r, i = 1; i <= n; i ++ ) cin >> l >> r, a[2 * i - 1] = {l, -i}, a[2 * i] = {r, i};
		sort(a + 1, a + 2 * n + 1);
		for (ll i = 1; i <= 2 * n; i ++ ) {
			ll id = a[i].second;
			if (id < 0) {
				if (len) cnt[col[-id] = stk[len --]] ++;
				else cnt[col[-id] = ++ k] = 1;
			}
			else stk[++ len] = col[id];
		}
		for (ll i = 1; i <= k; i ++ ) p[i] = i;
		sort(p + 1, p + k + 1, cmp);
		for (ll i = 1; i <= k; i ++ ) rk[p[i]] = i;
		cout << max(0ll, 2 * k - n - 1) << "\n";
		for (ll i = 1; i <= n; i ++ ) cout << min(rk[col[i]] * 2 - 1, n - (n & 1) - (rk[col[i]] - (n + 1) / 2) * 2 + 2) << " \n"[i == n];
	}
}
```
