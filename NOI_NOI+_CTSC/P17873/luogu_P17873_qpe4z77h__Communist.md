1log 报到。

首先容易分治之后维护凸壳，由于没有单调性需要在凸壳上二分所以是 $O(n\log^2 n)$ 的。

考虑如何 1log 做**没有区间长度限制**的情况。以左半边 $[l,mid]$ 贡献到右半边 $(mid,r]$ 为例，原本的算法流程是建出左半边 $(i,s_i)$ 的下凸壳，其中 $s_i$ 是前缀和。对于右半边一个 $j$，通过二分找到 $(j,s_j)$ 与凸壳的切点，然后把所有 $[j,r]$ 的切线斜率最大值贡献到 $j$ 的答案上。

需要二分的原因是每个 $j$ 的切点 $i$ 是不单调的，不能双指针。但是我们求的是前缀最大值，也就是**我们想要的切线斜率是单调不降的**！而切线斜率一定在切点相邻的两条凸壳边的斜率之间，所以**能使得答案变大的切点也是单调的**！于是可以双指针做到线性，算上分治复杂度是 $O(n\log n)$ 的。

接下来考虑有区间长度限制怎么做。当分治区间长度 $\le k$ 时我们直接使用没有区间长度限制的算法；否则用原做法直接二分凸壳。在分治树上区间长度 $>k$ 的分治节点会贡献 $O(k\log n)$ 的复杂度，而这样的节点一共有 $O(n/k)$ 个，因此总时间复杂度是 $O(n\log n)$。

另一个本质相同的视角是按 $k$ 定长分块，块内使用没有区间长度限制的算法。剩下的区间一定跨越相邻块，直接用原做法总复杂度是 $O(n\log n)$。

一个能减少代码长度的方法是套用 [[Ynoi2009] pmrllcsrms](https://www.luogu.com.cn/problem/P6780) 的做法省去二分凸壳。具体地，当我们限制左半边的 $l$ 与右半边的 $r$ 满足 $r-l\le k$ 时，将左半边往右平移 $k$ 个位置使得 $l'=l+k$，转化为 $r\le l'$ ，进而套用没有区间长度限制的做法。（不过我没有写不知道对不对）

挂一个没有卡常的代码，按我的常数 1log 跑出来是 2log 的 60% 左右。

:::info[Code]
```cpp
#include<bits/stdc++.h>
using namespace std;
#define IOS ios::sync_with_stdio(false), cin.tie(nullptr), cout.tie(nullptr)
using ll = long long;
constexpr int MAXN = 2e5 + 5, INF = 2e9;
template<typename T> inline void chmax(T &x, const T &y) { x = x < y ? y : x; }
int n, k, a[MAXN];
ll s[MAXN];
struct frac {
	ll x;
	int y;
	bool operator < (const frac &o) const { return (__int128)x * o.y < (__int128)y * o.x; }
} ans[MAXN];
frac slope(int l, int r) { return {s[r] - s[l], r - l}; }
void divide(int l, int r) {
	if (l == r) return;
	int mid = (l + r) >> 1;
	divide(l, mid), divide(mid + 1, r);
	static int stk[MAXN], top;
	top = 0;
	frac mx = {-INF, 0};
	int ptr = mid;
	for (int i = min(r, mid + k); i > mid; --i) {
		while (ptr >= l && i - ptr <= k) {
			while (top > 1 && slope(stk[top], stk[top - 1]) < slope(ptr, stk[top])) --top;
			stk[++top] = ptr--;
		}
		int L = 2, R = top, mid, pos = 1;
		while (L <= R) {
			mid = (L + R) >> 1;
			if (slope(stk[mid], i) < slope(stk[mid], stk[mid - 1])) pos = mid, L = mid + 1;
			else R = mid - 1;
		}
		chmax(mx, slope(stk[pos], i)), chmax(ans[i], mx);
	}
	top = 0;
	mx = {-INF, 0};
	ptr = mid + 1;
	for (int i = max(l, mid - k + 1); i <= mid; ++i) {
		while (ptr <= r && ptr - i <= k) {
			while (top > 1 && slope(stk[top - 1], stk[top]) < slope(stk[top], ptr)) --top;
			stk[++top] = ptr++;
		}
		int L = 2, R = top, mid, pos = 1;
		while (L <= R) {
			mid = (L + R) >> 1;
			if (slope(i, stk[mid]) < slope(stk[mid - 1], stk[mid])) pos = mid, L = mid + 1;
			else R = mid - 1;
		}
		chmax(mx, slope(i, stk[pos])), chmax(ans[i + 1], mx);
	}
}
int main() {
	IOS;
    cin >> n >> k;
	for (int i = 1; i <= n; ++i) cin >> a[i], s[i] = s[i - 1] + a[i], ans[i] = {-INF, 1};
	divide(0, n);
	for (int i = 1; i <= n; ++i) {
		int g = __gcd<ll>(ans[i].x, ans[i].y);
		ans[i].x /= g, ans[i].y /= g;
		if (ans[i].y < 0) ans[i].x = -ans[i].x, ans[i].y = -ans[i].y;
		cout << ans[i].x << '/' << ans[i].y << '\n';
	}
	return 0;
}
```
:::
