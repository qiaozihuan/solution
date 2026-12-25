不用求出答案序列每一位的做法。

$A\le \frac{Q-1}{n-1}$ 即 $1+(n-1)A\le Q$，等价于保证有解。

朴素 dp 有 $f_{i,j}$ 表示前 $i$ 个位置合法且 $Y_i=j$ 的最小代价，转移是 $f_{i,j}=|j-X_i|+\min_{k=j-B}^{j-A}f_{i-1,k}$。

维护绝对值这种凸函数，转移是区间转移，考虑 slope trick。

那么区间转移就变成了左侧拐点向右平移 $A$，右侧拐点向右平移 $B$，$|j-x_i|$ 直接拆成 $\max(0,j-X_i)+max(0,X_i-j)$，加进拐点集合里就可以了。

发现此处有值域 $[1,Q]$ 的限制比较麻烦。第一眼觉得可以在最终答案区间往值域跳，但是这个是错的，因为跳到的位置有可能是非值域区间转移来的。

所以我们需要实时维护当前合法区间，即对不合法区间进行限制。

自然地想到每次给当前合法区间端点加上一堆拐点，就等价于会直接竖直上升到无穷大，但是这样需要加的拐点数是 $n^2$ 级别。

注意到 $Y_i$ 实际下界不是 $1$ 而是 $l=1+(i-1)A$，不然会导致 $Y_1 < 1$。也就是说关于下界可以在最开始加 $n$ 个拐点跟着一起平移 $A$。

注意到 $Y_i$ 单调递增，只用限制 $Y_n\le Q$ 就已足够，所以直接做，最后答案区间在 $Q$ 右侧的话那么答案就是 $Q$ 位置的值。无需为上界加右侧拐点。

```cpp
#include <bits/stdc++.h>
#define lowbit(o) o & -o
#define pb push_back
#define x first
#define y second
using namespace std;
typedef long long LL;
typedef unsigned long long ULL;
typedef pair<int, int> PII;
typedef pair<LL, LL> PLL;
const int N = 500005;
const int mod = 998244353;
const int inf = 0x3f3f3f3f;
const LL INF = 2e18;
LL x[N], n, q, a, b;
void work()
{
	cin >> n >> q >> a >> b;
	for (int i=1;i<=n;i++)
		cin >> x[i];
	priority_queue<LL> L;
	priority_queue<LL, vector<LL>, greater<LL> > R;
	for (int i=1;i<=n;i++)
		L.push(1);
	LL osL = 0, osR = 0, mn = 0;
	for (int i=1;i<=n;i++)
	{
		if (i > 1)
			osL += a, osR += b;
		if (!R.empty() && x[i] > R.top() + osR)
		{
			mn += x[i] - R.top() - osR;
			L.push(R.top() + osR - osL);
			R.pop();
			R.push(x[i] - osR);
		}
		else
			L.push(x[i] - osL);
		if (!L.empty() && x[i] < L.top() + osL)
		{
			mn += L.top() + osL - x[i];
			R.push(L.top() + osL - osR);
			L.pop();
			L.push(x[i] - osL);
		}
		else
			R.push(x[i] - osR);
	}
	while (!L.empty() && L.top() + osL > q)
		mn += L.top() + osL - q, L.pop();
	cout << mn;
}
signed main()
{
    ios::sync_with_stdio(0);cin.tie(0);cout.tie(0);
    int _T = 1;
    //cin >> _T;
    while (_T--)
    	work();
    return 0;
}
```
