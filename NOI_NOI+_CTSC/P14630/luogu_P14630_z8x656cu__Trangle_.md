这种让你算矩形的显然考虑维护最小值。设 $lenl_i$ 表示当 $H_i$ 为最小值最多能往左取多少，$lenr_i$ 表示能往右取多少。

然后注意到 $R-L$ 较小，考虑知道 $A_L$ 之后怎么做。我们再记一个 $nl_i$ 表示 $H_i$ 为最小值当前考虑的区间长度长度为多少，用优先队列维护 $a_i\times nl_i$，取出队顶计算一下 $H_i$ 长度为 $nl_i$ 的数量再输出。如果 $nl_i+1$ 仍然合法就将其放回队列。

$A_L$ 是好求的，直接二分。对于每个 $H_i$ 算出其为最小值时矩形大小不超过 $mid$ 的区间数，根据总数是否大于等于 $L$ 判断值域。

再说一下根据区间长度计数的方法，就考虑没有任何限制斥掉左边越界或右边越界的区间数，再加回重复减去的两边都越界的方案数。

```cpp
#include <bits/stdc++.h>
#define range(i, b, e) for (auto i(b); i != (e); i++)
#define rep(i, b, e) for (auto i(b); i <= (e); i++)
#define req(i, b, e) for (auto i(b); i >= (e); i--)
using namespace std;
typedef long long LL;
typedef long double LD;
typedef pair<int, int> Pii;

const int N = 3e5;
int n;
int a[N+5];
int lenl[N+5], lenr[N+5];
LL l, r;

LL Sum(LL x) {
	return x < 0 ? 0 : (x+1) * (x+2) >> 1;
} //x 个位置随便放在左右的方案数

LL Gintv(LL ll, LL lr, LL k) {
	k--;
	if (ll + lr <= k) return (ll+1) * (lr+1);
	return Sum(k) - Sum(k-1-ll) - Sum(k-1-lr) + Sum(k-ll-lr-2);
} //左边最多取 ll 个，右边最多取 lr 个，区间长度不超过 k 的方案数

LL Glen(LL ll, LL lr, LL k) {
	return k - max(k-ll-1, 0ll) - max(k-lr-1, 0ll) + max(k-ll-lr-2, 0ll);
} //左边最多取 ll 个，右边最多取 lr 个，区间长度为 k 的方案数

pair<LL, LL> getL() {
	LL lf = 0, rt = 3e14, rv = -1, c = -1;
	while (lf <= rt) {
		LL mid = (lf+rt) >> 1, cnt = 0;
		rep(i, 1, n) cnt += Gintv(lenl[i], lenr[i], mid / a[i]);
		if (cnt >= l) rt = mid-1, rv = mid, c = cnt;
		else lf = mid+1;
	}
	return make_pair(rv, c);
} //找到 A[L]，以及最后一个小于等于 A[L] 的位置。

void Getlr() {
	int top = 0, stk[N+5];
	stk[0] = 0;
	rep(i, 1, n) {
		while (top && a[i] < a[stk[top]]) top--;
		lenl[i] = i - stk[top] - 1;
		stk[++top] = i;
	} //对 H[i] == H[j] 特殊处理，钦定排在前面的更小
	top = 0;
	stk[0] = n+1;
	req(i, n, 1) {
		while (top && a[i] <= a[stk[top]]) top--;
		lenr[i] = stk[top] - i - 1;
		stk[++top] = i;
	}
}

struct Rect {int pos; LL nl;};
priority_queue<Rect> pq;

bool operator < (const Rect &x, const Rect &y) {
	return x.nl * a[x.pos] > y.nl * a[y.pos];
}

int main() {
	ios::sync_with_stdio(false);
	cin.tie(nullptr); cout.tie(nullptr);
	cin >> n;
	rep(i, 1, n) cin >> a[i];
	cin >> l >> r;
	Getlr();
	auto al = getL();
	rep(_, l, min(r, al.second)) cout << al.first << ' ';
	r -= al.second;
	if (r <= 0) return 0; //特判 A[L] = A[R]
	rep(i, 1, n) {
		LL len = al.first / a[i] + 1; //之后要取的数大于 A[L]
		if (len <= lenl[i] + lenr[i] + 1) pq.push({i, len});
	}
	while (r) {
		auto tp = pq.top();
		pq.pop();
		if (tp.nl < lenl[tp.pos] + lenr[tp.pos] + 1) pq.push({tp.pos, tp.nl+1}); //区间长度合法就加进去
		LL c = Glen(lenl[tp.pos], lenr[tp.pos], tp.nl);
		rep(i, 1, min(c, r)) cout << tp.nl * a[tp.pos] << ' ';
		r -= min(r, c);
	}
	return 0;
}
```
