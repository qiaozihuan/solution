[更多凸性优化](https://www.luogu.com.cn/article/p7irx95h)

令 $f_i(x)$ 表示考虑前 $i$ 根柱子，且第 $i$ 根柱子被调节成高度为 $x$ 的最小代价。不难得到：

$$
f_i(x)=\min_{x-H\le y\le x+H} f_{i-1}(y)+|h_i-x|
$$

令前面的一坨 $g_{i-1}(x)=\min\limits_{x-H\le y\le x+H} f_{i-1}(y)$，则 $f_i(x)=g_{i-1}(x)+|h_i-x|$。我们注意到 $f_0(x)=0$，因此初值是凸的，并且 $g_{i-1}(x)$ 是拿一段取 $\min$，也是凸的，并且 $|h_i-x|$ 也是凸的，综上有 $f_i(x)$ 是凸的。

考虑 $g_{i-1}(x)$ 在干嘛：

![Slope-tower.PNG](https://s2.loli.net/2026/02/03/QOegxuwliF6Gc2b.png)

其相当于将原来的图像按最低点劈开，然后左边部分往左移 $H$，右边部分往右移 $H$。

还是套路地考虑用堆来维护拐点，只不过这次要用两个堆，用大根堆维护左边的拐点，小根堆维护右边的拐点。由于要支持左右平移，所以我们要支持全局加，这个看似很困难，甚至以为要用平衡树，但其实没有必要，假设有一个堆 $Q$，我们要支持全局加，那么可以对其维护一个全局加的偏移量 $\Delta$，如果要插入一个数 $x$，那么我们转而向堆中加入 $x-\Delta$，而查询时返回 $x+\Delta^\prime$ 即可。

现在还有一个加绝对值，与上一题类似，是在 $h_i$ 的左侧将斜率 $-1$，在右侧将斜率 $+1$，只不过这次要分类讨论，令中间平台是区间 $[L,R]$：

- 若 $h_i$ 在平台上，即 $h_i\in [L,R]$，此时相当于将两边的平台抬起来，直接在左右的堆中都加入拐点 $h_i$ 即可，最优决策点没有变化，并且最优点就取在 $x=h_i$ 处，对最低点没有贡献。
- 若 $h_i$ 加在左半部分，即 $x\le L$。那么加完之后中间的平台会抬起来，左边平下去一段，那这样相当于将原来平台的拐点 $L$ 从左边部分扔到了右边部分。此时会发生变化：

![Slope-safety.PNG](https://s2.loli.net/2026/02/03/tok5ijezZNOwl6m.png)

此时平台往左上移动了，考虑平台的函数值的变化，我们发现新函数的平台和原函数的平台在左右端点处相交了，因此我们可以直接取原平台的左端点 $x=L$ 处的函数值作为平台的值，增量就是 $|h_i-L|=L-h_i$，直接将这个贡献到答案中即可。

- 若 $h_i$ 加在右半部分，即 $x\ge R$，与左边同理。

直接维护即可，时间复杂度 $O(n\log n)$。

:::info[代码]
```cpp
#include <bits/stdc++.h>

using namespace std;

typedef long long ll;
const int N=200010;
int n,H; int h[N];
priority_queue<ll> ql;
priority_queue<ll,vector<ll>,greater<ll> > qr;
ll lt,rt;

ll topl() { return ql.top()+lt; }
ll topr() { return qr.top()+rt; }
void pushl(ll x) { ql.push(x-lt); }
void pushr(ll x) { qr.push(x-rt); }

int main()
{
	cin >> n >> H;
	for (int i=1;i<=n;i++) cin >> h[i];
	
	pushl(-1e18), pushr(1e18); ll ans=0;
	for (int i=1;i<=n;i++)
	{
		lt-=H, rt+=H;
		if (topl()>=h[i]) //left
		{
			ll x=topl(); pushr(x); ql.pop();
			pushl(h[i]), pushl(h[i]);
			ans+=x-h[i];
		}
		else if (h[i]>=topr())
		{
			ll x=topr(); pushl(x); qr.pop();
			pushr(h[i]), pushr(h[i]);
			ans+=h[i]-x;
		}
		else pushl(h[i]), pushr(h[i]);
		while (ql.size() && topl()<0) ql.pop();
	}
	cout << ans << "\n";
	
	return 0;
}
```
:::
