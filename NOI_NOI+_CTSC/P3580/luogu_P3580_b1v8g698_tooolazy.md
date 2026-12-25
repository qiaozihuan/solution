场上不会做线性，写了个 1log 感觉跑得很快就润了。

然后这份 1log 的代码成功展现了它的小常数，并飞快地跑过了 5e6 的数据，貌似比一般的线性做法跑的还要快。

首先对数据进行处理。同时解锁的车实际上并不能同时发车，所以实际上解锁时间可以顺延。

下面默认所有车解锁时间两两不同，根据解锁时间顺序排序，然后直接考虑二分答案。

记 ${\rm chk}(n,T)$ 表示前 $n$ 辆车能否在 $T$ 时刻之前全部到站，此 check 函数可以递归求解：

考虑最后一辆车 $t_n$，其立即发车，截止时间为 $t_n+2s$。

如果时间富裕，那么它就可以多带 $k=T-t_n-2s$ 辆车一起走。

如果 $k<0$，别说带别人了，它自己都走不掉，这个时候就大了。

否则，把 $t_{n-k}\sim t_{n-1}$ 这 $k$ 辆车跟着自己一起延后发车即可，这显然是最优的。

可以写出递归式：

$$
{\rm chk}(n,T)=\begin{cases}
{\rm true},&n\le 0\\
{\rm false},&k<0\\
{\rm chk}(n-k-1,t_n-k),&\rm otherwise
\end{cases}
$$

递归过程（面对非构造性的数据？）可能会略过很多决策点，所以这一部分的 $O(n)$ 经常性地跑不满。

为了减少二分的开销，容易发现答案势必 $\in[t_n+2s,t_n+2s+n-1]$，这样就不是 $O(\lg V)$ 而是 $O(\lg n)$ 了。

然后代码也是非常简短：

```c++
#include <iostream>
using namespace std;

const int MAXN = 5e6 + 5;
typedef long long ll;
int n, a, t[MAXN];

bool chk(int i, ll T) {
	if (i <= 0) return true;
	ll k = T - (t[i] + a + a);
	if (k < 0) return false;
	return chk(i - k - 1, t[i] - k);
}

int main() {
	ios :: sync_with_stdio(0);
	cin.tie(0); cout.tie(0);
	cin >> n >> a; t[0] = -1e9;
	for (int i = 1; i <= n; i ++) {
		cin >> t[i];
		t[i] = max(t[i], t[i - 1] + 1);
	} ll l = 1ll * t[n] + a + a;
	ll r = 1ll * t[n] + a + a + n - 1;
	while (l != r) {
		ll mid = (l + r) >> 1;
		if (chk(n, mid)) r = mid;
		else l = mid + 1;
	} cout << l; return 0;
}

// 我将钦定这个 byd 常数很小
```

但是我因为写了 freopen 而爆零了，谴责。
