#### 题目大意：

有 $n$ 个位置，每个位置有好几种控制器，价格不同。

要造 $k$ 台机器人，每台在每个位置选一种控制器，选法不能重复。

问这 $k$ 台机器人的总花费最小是多少。

其实，就是找出所有组合里花费最小的 $k$ 个，加起来。

#### 思路：

首先，我们对每个位置进行排序， 接着我们从最便宜的组合开始找，从而枚举第 $i$ 小的组合。

我们给每个位置排个序：按第二便宜减去最便宜的值从小到大排。这样能保证后面扩展的时候，费用不会变小，这样才可以保证正确性。

我们用一个小根堆来维护，每次弹出当前费用最小的状态，然后按固定的三种规则向后扩展，压入堆。

因为扩展规则是单向的，所以绝对不会重复访问同一个状态。

弹 $k-1$ 次堆顶后，把费用累加起来就是答案。

#### 代码：

```cpp
#include<bits/stdc++.h>
using namespace std;
#define fi first
#define se second
#define ll long long
typedef pair<int, int> PII;
const int maxn = 1e5 + 10;
int n, k;
int m[maxn], p[maxn][20], tmp[maxn];
int a[maxn][20];//重排位置之后的价格
struct node {
	ll x, y, v;//当前位置；当前选第几种；当前总费用
	bool operator < (const node &t) const {//小根堆
		return v > t.v;
	}
};
int main() {
	cin >> n >> k;
	vector<PII> t;//用来存储差值
	for (int i = 1; i <= n; i++) {
		cin >> m[i];
		for (int j = 1; j <= m[i]; j++) cin >> p[i][j];
		sort(p[i] + 1, p[i] + m[i] + 1);//从小到大排序
		if (m[i] > 1) t.push_back({p[i][2] - p[i][1], i});//如果这个位置有第二便宜的，存下差值
		else t.push_back({-p[i][1], i});//如果只有一种，存复数表示放最后
	}
	sort(t.begin(), t.end());//按差值从小到大排序，这样位置1到n的差值是非递减的
	for (int i = 1; i <= n; i++) {//按位置上面的顺序重新排列，存到a数组里
		int id = t[i - 1].se;
		for (int j = 1; j <= m[id]; j++) a[i][j] = p[id][j];
		tmp[i] = m[id];
	}
	for (int i = 1; i <= n; i++) m[i] = tmp[i];
	ll x, y, v = 0;
	for (int i = 1; i <= n; i++) v += a[i][1];//基础费用，也就是所有位置都选最便宜的
	for (int i = 1; i <= n; i++) {//找到第一个有多种选择的位置
		if (t[i - 1].fi >= 0) {
			x = i;
			break;
		}
	}
	ll ans = v;
	priority_queue<node> q;
	k--;
	q.push({x, 2, v + a[x][2] - a[x][1]});//初始状态：把第一个有第二种的位置x换成第2便宜，放进堆
	while (!q.empty() && k) {
		k--;
		node u = q.top();
		q.pop();
		x = u.x, y = u.y, v = u.v;
		ans += v;//累加答案
		if (y < m[x]) q.push({x, y + 1, v - a[x][y] + a[x][y + 1]});//从当前位置继续往后取更贵的
		if (x < n) q.push({x + 1, 2, v - a[x + 1][1] +a[x + 1][2]});//当前位置不变，把下一个位置从最便宜升到第2便宜
		if (x < n && y == 2) q.push({x + 1, 2, v - a[x][2] + a[x][1] - a[x + 1][1] + a[x + 1][2]});//当前位置退回最便宜，同时把下一个位置升到第2便宜，只有当前位置y=2时这个操作才有意义）
	}
	cout << ans << '\n';
	return 0;
}
```
