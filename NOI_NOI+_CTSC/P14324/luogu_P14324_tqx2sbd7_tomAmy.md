被搬进模拟赛了，认真研究了一下，发现了一个不太一样的做法。

## Part 1

首先，我们可以观察到一个朴素的分治做法。

我们先找到区间最大值，对于其余的两个区间进行分治。尝试将整个区间上移，直到使得代价最小。容易发现不将区间整体上移是更劣的。

感性地分析一下复杂度应该是 $O(n^2)$ 的，已经可以通过弱化版了。事实上，这个做法在 $n=10^5$ 随机数据下跑得飞快，只花了 150ms。

```cpp
ll f(ll x)
{
	return (x + 1) * (x + 1) - x * x;
}

void solve(int l, int r, ll lm)
{
	if (l > r) return;
	ll mx = 0;
	for (int i = l; i <= r; i++) mx = max(mx, a[i]);
	for (int i = l; i <= r; i++)
		if (a[i] == mx)
		{
			solve(l, i - 1, mx), solve(i + 1, r, mx);
			break;
		}
	while (mx < lm)
	{
		ll cost = 0, d = c;
		for (int i = l; i <= r; i++) cost += f(b[i]);
		if (1 < l && r < n) d *= 2;
		if (cost > d) break;
		for (int i = l; i <= r; i++) a[i]++, b[i]++;
		ans += cost;
		mx++;
	}
}
```

## Part 2

观察到，一个区间可以整体上移当且仅当其中所有值都相等。因为如果其中有一些坑坑洼洼，可以考虑用更小的代价先把它们填平。所以我们上移的操作就不需要那么麻烦了：

容易发现对于一个电线杆已经加高了 $x$，每 $x+k$ 次新的上移都会比第 $k$ 次多花费 $2x$。所以设区间整体上移 $x$，我们只需要先处理出区间上移次数综合记为 $sum$，然后花费就是 $(r - l + 1)x^2 + 2x \times sum$。

其中我们期望花费最小，也就有

$$





\begin{aligned}
  (r - l + 1) x^2 + 2 x \times sum - a \times cx &\le (r - l + 1) (x-1)^2 + 2(x-1) \times sum - a \times c(k-1) \\
            (r-l+1) [x^2-(x-1)^2] + sum \times 2 - a \times c    &\le 0 \\
        (r-l+1) (2x-1)     &\le a \times c - sum \times 2 \\
        x     &\le \frac{1}{2}(\frac{a \times c - sum \times 2}{r-l+1} + 1)\\
\end{aligned}$$

其中 $a$ 表示区间上以后会影响几个差减小。也就是说 $x$ 可以取 $\lfloor\frac{1}{2}(\frac{a \times c - sum \times 2}{r-l+1} + 1)\rfloor$，注意判断一下边界。

也就是我们 $O(1)$ 的完成了上移操作。

## Part 3

接着还剩一个复杂度瓶颈，求区间最大值的位置。

显然不可以使用 ST 表，因为时间和空间都会炸掉。

有点像离线的思想。对于每个 $h_i$，我们使用单调栈求出前面第一个大于等于的、后面第一个大于的位置，分别记为 $l_i, r_i$。容易发现区间 $[l_i + 1, r_i - 1]$ 的最大值是 $h_i$。若 $a_{l_i} \ge a_{r_i}$，则这个区间一定是以 $r_i$ 为分界点切出来的左区间。否则，这个区间一定是以 $l_i$ 为分界点切出来的右区间。开一个数组记一下就可以实现 $O(1)$ 的求出区间最大值的位置了。

## Part 4

$h_i$ 的更新也要进行优化，一个区间进行 $h_i$ 的更新，当且仅当无法填平。这样每个值只会被更新一次，均摊的复杂度是 $O(1)$ 的。

现在我们来分析一下这个做法的复杂度。由于每个区间对应一个最大值，所以递归到的区间个数是 $O(n)$ 的。对于每个区间都可以 $O(1)$ 的操作。修改操作的总复杂度是 $O(n)$ 的。

所以综合来看复杂度应该是 $O(n)$ 的，常数巨大。

## Code

```cpp
#include <iostream>
using namespace std;

inline int read()
{
    char c;
    while ((c = getchar()) < '0');
    int x = c & 15;
    while ((c = getchar()) >= '0') x = x * 10 + (c & 15);
    return x;
}

typedef long long ll;
const int N = 5e6 + 5;
ll n, c;
int a[N], mx[N][2];
int st[N], L[N], R[N];
ll ans;

inline void update(int l, int r, int val)
{
	for (int i = l; i <= r; i++) a[i] = val;
}

inline ll solve(int l, int r, ll lm)
{
    if (l > r) return 0;
    // cout << l << " " << r << endl;
    int mid;
    if (a[l - 1] >= a[r + 1]) mid = mx[r + 1][1];
    else mid = mx[l - 1][0];
    ll lsum = solve(l, mid - 1, a[mid]), rsum = solve(mid + 1, r, a[mid]);
    ll sum = lsum + rsum;
    if (sum < 0) 
	{
		if (lsum >= 0) update(l, mid - 1, a[mid]);
		if (rsum >= 0) update(mid + 1, r, a[mid]);
		return -1e18;
	}
    ll k;
	lm -= a[mid];
    if (l == 1 || r == n) k = ((c - sum * 2) / (r-l+1) + 1) / 2;
    else k = ((2 * c - sum * 2) / (r-l+1) + 1) / 2;
    k = max(0ll, min(lm, k));
    ans += (r - l + 1) * k * k + sum * 2 * k;
    // cout << l << "&" << r << " " << ans << endl;
    if (k < lm) 
    {
    	update(l, r, a[mid] + k);
        // cout << l << " " << r << " " << ans << endl;
        return -1e18;
    }
    sum += (r - l + 1) * k;
    return sum;
}


int main()
{
    cin >> n >> c;
    for (int i = 1; i <= n; i++)
        a[i] = read();
    a[0] = a[n + 1] = 1e9;
    int top = 0;
    for (int i = 1; i <= n; i++)
    {
        while (top > 0 && a[st[top]] < a[i]) top--;
        if (top > 0) L[i] = st[top];
        st[++top] = i;
    }
    top = 0;
    for (int i = n; i >= 1; i--)
    {
        while (top > 0 && a[st[top]] <= a[i]) top--;
        if (top > 0) R[i] = st[top];
        else R[i] = n + 1;
        st[++top] = i;
    }
    for (int i = 1; i <= n; i++)
    {
        if (a[L[i]] >= a[R[i]]) mx[R[i]][1] = i;
        else mx[L[i]][0] = i;
    }
    solve(1, n, a[mx[n + 1][1]]);
    for (int i = 1; i < n; i++) ans += abs(a[i] - a[i + 1]) * c;
    cout << ans << endl;
    return 0;
}
```

本蒟蒻的第一篇紫题题解，轻喷。
