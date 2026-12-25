## 前言

建议评紫，离线做的时候乱用 vector RE 了，实则与 P3515 是一个性质的题目。

## Solution

考虑一类选区间问题，类比奶牛题 P2900，将区间按左端点排序后，去除掉一个区间被另一个区间完全包含的小区间，这样看似没什么用实则确实影响不大，但排序还是要的。

然后考虑怎么给一个班的学生分组，结论是**从小到大两两配对**。考虑证明，由于我们已经给区间排序了，如果一个入不选身高和自己接近的，那么如果越往后选，则前面一定有身高更矮的入的没有被选中，此时区间左端点在递增，答案一定不优。

当然对于这 $m$ 个班，当然是每个班最矮的和次矮的坐同一张桌子，其余类推，所以可以考虑将所有班坐同一张桌子的人塞在一起便于计算，所以一张桌子上会有 $2\times m$ 个入坐过。

考虑怎么选桌子，朴素做法肯定是枚举 $k$ 种桌子取最小值，这样就是 $O(NMK)$ 的，考虑优化。发现最初的排序还没用到，考虑类似 P3515 的做法，利用决策单调性求出最优的桌子，由于桌子与桌子之间互相独立，所以这一部分可以用分治简单解决，算贡献也没必要枚举 $2\times m$ 个入，直接二分加上前缀和即可在 $O(\log N)$ 时间内算出一张桌子对答案的贡献。

时间复杂度是 $O(N\log^2 N)$，没必要像另一篇题解一样双指针。

```cpp
#include <bits/stdc++.h>
#define FASTIO ios::sync_with_stdio(0), cin.tie(nullptr), cout.tie(nullptr);
#define rep(i, j, k) for(int i = j; i <= k; ++i)
#define pre(i, j, k) for(int i = j; i >= k; --i)
#define int long long
#define pi acos(-1)
#define pb push_back

using namespace std;

const int N = 4e5 + 5, bit = 100;
const int mod = 1e9 + 7;

#define cmax(a, b) (a = a > b ? a : b)
#define cmin(a, b) (a = a < b ? a : b)
#define cadd(a, b) (a = ((a + b) % mod + mod) % mod)
#define cdel(a, b) (a = ((a - b) % mod + mod) % mod)

struct node {
	int l, r;
	bool operator < (const node &a) const {return l == a.l ? r > a.r : l < a.l;}
} a[N];

int n, m, k, x, f[N], sum[N];
vector<int> h[N], p[N]; 


int w(int i, int k) {
	int u = lower_bound(h[k].begin(), h[k].end(), a[i].l) - h[k].begin() - 1;
    int v = upper_bound(h[k].begin(), h[k].end(), a[i].r) - h[k].begin();
    int ret = a[i].l * u - sum[u] + (sum[2 * m] - sum[v - 1]) - (2 * m - v + 1) * a[i].r;
    return ret;
}

void solve(int l, int r, int L, int R) {
    if (l > r || L > R) return;
    int mid = l + r >> 1, pp;
    rep(i, 1, 2 * m) sum[i] = sum[i - 1] + h[mid][i];
    rep(i, L, R) {
        int W = w(i, mid);
        if (f[mid] > W) f[mid] = W, pp = i;
    }
    solve(l, mid - 1, L, pp), solve(mid + 1, r, pp, R);
}

signed main() {
	FASTIO;
	
	cin >> m >> n >> k;
	rep(i, 1, k) cin >> a[i].l >> a[i].r;
	sort(a + 1, a + 1 + k);
	int kk = k; k = 0;
	rep(i, 1, kk) if(a[i].r > a[k].r) a[++k] = a[i];
	
	rep(i, 1, n) h[i].pb(0);

	rep(i, 1, m) {
		rep(j, 1, 2 * n) cin >> x, p[i].pb(x);
		sort(p[i].begin(), p[i].end());
		rep(j, 0, 2 * n - 1) h[(j >> 1) + 1].pb(p[i][j]);
	}
	
	memset(f, 0x3f, sizeof f);
	rep(i, 1, n) sort(h[i].begin(), h[i].end());
	solve(1, n, 1, k);
	
	int ret = 0;
	rep(i, 1, n) ret += f[i];
	cout << ret;
	
	return 0;
}
```
