我好唐。
## 思路
这个操作还是有很多性质的吧。你容易发现对于一个区间来说，它的 $\operatorname {mex}$ 和 $\min$ 中肯定有一个为 $0$ 并且不会同时为 $0$。也就是说，我们每次 $1$ 查询的是一个区间的 $\operatorname {mex}$ 或者 $\min$ 的值。而 $2$ 查询则是能告诉我们一个具体的 $\operatorname {mex}$ 或 $\min$ 值。

下文中的 $\min(l,r),\operatorname {mex}(l,r)$ 都指的是区间 $[l,r]$ 的 $\min,\operatorname{mex}$ 值。

考虑此时如何去做。因为你肯定是前面尽可能的用 1 操作缩小答案区间，后面再考虑用 2 操作去确定答案。考虑这样一件事情，假设我们将当前的序列分成了很多段，那么我们的 $0$ 一定在进行 1 查询后得到的值最小的区间里。考虑这个东西怎么证明，显然，我们包含 $0$ 的区间的值为 $\operatorname{mex}(l,r)$，那么如果 $1\sim x$ 都在这个区间内这个区间的 $\operatorname {mex}$ 就为 $x + 1$，而其他区间内的最小值也为 $x + 1$。此时可以得到，包含 $0$ 的区间查询出来的值最小并且同时一定会存在两个值最小的区间。考虑直接维护出这两个区间，每次将他们同时从中间劈开成 $4$ 个区间并取其中值较小的两个，直到只剩两个位置就用 2 操作 check。此时就可以做到 $4\log n$ 次操作 1。

考虑优化，注意到要求的是 $2\log n$，你显然可以猜到是对于每次劈开的产生两个区间只进行一次 $1$ 操作。这个是可以的，你继续找性质，假设原本的两个区间的值为 $w$。那么如果我新劈开一个区间中产生了 $w_l<w$，你会发现这一定是包含 $0$ 的区间并且两个区间的值相等并最小。为什么，你考虑对于 $[l,r]\in [L,R]$，那么 $\min(l,r)>\min(L,R)$，因此，如果劈开后值变小了就一定是包含 $0$ 的取 $\operatorname {mex}$ 作为值的区间。考虑 $w_l=w$，注意到另一半的值此时一定大与 $w$，也是因为上面所说的 $\min$ 的性质，因此可以直接将另一半丢掉。如果 $w_l>w$，此时另一半一定还是 $w$，因为所有大与 $w$ 的值是没有贡献的。此时你就将操作次数优化到了 $2\log n + 1$。可以通过。
## 代码
```cpp
#include<bits/stdc++.h>
using namespace std;
int mn;
struct Node {
	int l, r, w;
};
vector <Node> q, q1, ans;
int main() {
	int n;
	cin >> n;
	if(n == 1) {
		cout << "! 1";
		return 0;
	}
	int mid = (1 + n) / 2;
	q.push_back({1, (mid + 1) / 2, 1000000000});
	q.push_back({(mid + 1) / 2 + 1, mid, 1000000000});
	q.push_back({mid + 1, (mid + n + 1) / 2, 1000000000});
	q.push_back({(mid + n + 1) / 2 + 1, n, 1000000000});
	mn = 1e9;
	cout << "? 1 " << 1 << ' ' << mid << '\n';
	int x;
	cin >> x;
	mn = min(mn, x);
	while(q.size()) {
		q1.clear();
		for(int i = 0; i < q.size(); i += 2) {
			Node &u = q[i], &v = q[i + 1];
			cout << "? 1 " << u.l << ' ' << u.r << '\n';
			cin >> u.w;
			// cout << mn << '\n';
			if(u.w < mn) {
				mn = u.w;
				v.w = mn;
				break; 
			}
			else if(u.w == mn) {
				continue;
			}
			else {
				v.w = mn;
				continue;
			}
			mn = min(mn, u.w);
		}
		// return 0;
		for(auto it : q) {
			if(it.w == mn) {
				if(it.r == it.l) {
					ans.push_back(it);
				}
				else if(it.l < it.r){
					int mid = (it.l + it.r) / 2;
					q1.push_back({it.l, mid, 1000000000});
					q1.push_back({mid + 1, it.r, 1000000000});
				}
			}
		}
		q = q1;
	}
	cout << "? 2 " << ans[0].l << ' ' << ans[0].r << '\n';
	int res;
	cin >> res;
	if(res == -1) {
		cout << "! " << ans[0].l;
	}
	else {
		cout << "! " << ans[1].l;
	}
	return 0;
}
```
