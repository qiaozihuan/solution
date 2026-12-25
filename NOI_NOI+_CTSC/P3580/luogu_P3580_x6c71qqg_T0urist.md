这个题做起来好舒服呀，思路很顺。

## 题意
题意其实有问题，火车从 $A$ 到 $B$ 发车需要间隔 $1$ 的时间，$B$ 到 $A$ 返程也需要 $1$ 的时间间隔。

## 思路
首先看看这个间隔 $1$ 怎么处理，发现发车时间实际上是 $t_i = \max(t_{i - 1} + 1, t_i)$，递推一遍可以得到实际的 $t$。

模拟样例容易发现，最优解法肯定是一段火车一起回来（其实 $1$ 列火车单独回来也是一段对吧），因为后面的火车如果发车时间太晚了不如一段火车先回来，那就转为了区间划分类 DP，设 $dp_i$ 表示前 $i$ 列火车全部回来的最小时间点，那么枚举最后一段一起回来的火车 $[j, i]$，得到方程：

$$
dp_i = \min_{1 \le j \le i}(\max(dp_{j - 1} + i - j, t_i) + 2 \times s + i - j)
$$

同一项中尽量不要同时有 $i, j$，不好优化。

$$
dp_i = \min_{1 \le j \le i}(\max(dp_{j - 1} - j, t_i - i) + 2 \times s + 2 \times i - j)\\

dp_i = \min_{0 \le j < i}(\max(dp_{j} - j - 1, t_i - i) + 2 \times s + 2 \times i - j - 1)
$$

诶？~~大狗~~ 还记得一开始对 $t_i$ 的处理吗？这个处理保证了 $t_i - i$ 单调递增！而 $dp$ 显然是单调递增的，而 $dp_j - j$ 其实也是单调递增的，因为即使 $s = 1$，$dp$ 每次显然增加不止 $1$。

考虑把 $\max$ 拆开分别维护，那我只需要最大的 $j$ 满足 $dp_{j} - j - 1 \le t_i - i$，那不就维护一个指针 $k$ 就结束了。剩下的就是大于的了，要维护 $dp_j - 2 \times j$ 的最小值，那就维护一个单调递增的单调队列呀！

## Code
```c++
//# pragma GCC optimize("Ofast")
# include <bits/stdc++.h>
# define int LL
# define fr front
# define il inline
# define fir first
# define sec second
# define vec vector
# define it iterator
# define pb push_back
# define lb lower_bound
# define ub upper_bound
# define all(x) x.begin(), x.end()
# define mem(a, b) memset(a, b, sizeof(a))

# define lc (t[p].l)
# define rc (t[p].r)
# define ls(x) (x << 1)
# define rs(x) (x << 1 | 1)
# define lson ls(p), l, mid
# define rson rs(p), mid + 1, r

# define sqr(x) ((x) * (x))
# define bpc __builtin_popcount
# define lowbit(x) ((x) & (-(x)))
# define geti(x, i) (((x) >> (i)) & 1)
# define set1(x, i) ((x) | (1 << (i)))
# define set0(x, i) ((x) & (~(1 << (i))))

# define debug1(x) cerr << #x << " = " << x << " "
# define debug2(x) cerr << #x << " = " << x << "\n"
# define bug cerr << "--------------------------\n"

# define each1(i, x) for(auto (i) : (x))
# define each2(i, x) for(auto (&i) : (x))
# define rep(i, a, b) for(int i = (a); i <= (b); ++ i)
# define pre(i, a, b) for(int i = (a); i >= (b); -- i)
# define G(i, h, u, ne) for(int i = h[(u)]; i; i = ne[i])
# define reps(i, a, b, c) for(int i = (a); i <= (b); i += (c))
# define pres(i, a, b, c) for(int i = (a); i >= (b); i -= (c))
using namespace std;

using DB = double;
using LL = long long;
using LDB = long double;
using PII = pair<int, int>;
using ULL = unsigned long long;

const int N = 5e6 + 10;
const int INF1 = 0x3f3f3f3f, INF2 = INT_MAX;
const LL INF3 = (LL)1e18, INF4 = 0x3f3f3f3f3f3f3f3f, INF5 = LLONG_MAX;

int n, a;
int t[N], q[N], dp[N];

signed main(){
	ios::sync_with_stdio(0);
	cin.tie(0), cout.tie(0);
	
	cin >> n >> a;
	rep(i, 1, n) cin >> t[i];
	sort(t + 1, t + 1 + n);
	t[0] = -1;
	rep(i, 1, n) t[i] = max(t[i - 1] + 1, t[i]);
	
	int k = 0, tt = 0, h = 1;
	rep(i, 1, n) dp[i] = LLONG_MAX;
	dp[0] = 0;
	rep(i, 1, n){
		while(k + 1 < i && dp[k + 1] - k - 2 <= t[i] - i) k ++;
		while(h <= tt && q[h] <= k) ++ h;
		if(h <= tt) dp[i] = min(dp[i], dp[q[h]] - 2 * q[h] + 2 * a + 2 * i - 2);
		dp[i] = min(dp[i], t[i] + i + 2 * a - k - 1);
		while(h <= tt && dp[i] - 2 * i >= dp[q[tt]] - 2 * q[tt]) tt --;
		q[++ tt] = i;
	}
	
	cout << dp[n];
	
	return 0;
}
/*
3 4
1 8 11

20
*/
```

另外提一嘴，我在问蓝色大肥鱼的时候他给我证明出来单调队列是没用的，永远不优，你直接把单调队列删了能过，但是正常人类在知道是单调队列以后就直接写代码了，谁去证明那个，感兴趣可以问问蓝色大肥鱼。
