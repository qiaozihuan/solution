## 题目概括：
[P12576 [UOI 2021] 数字图](https://www.luogu.com.cn/problem/P12576)

给定一个有 $n$ 点 $m$ 边的有向图，初始指针指向 $1$ 两个玩家轮流操作，先手希望最大化指针所指，后者反之，他们可以将指针通过一条边移到相邻节点上。比赛将在一方主动结束或次数达到 $10^{100}$ 时结束，求最后指针所指。
## 思路分析：
1. 我们面对这种题目会发现直接做几乎是不可做的，同时注意到题目中有最大值和最小值的关键字，自然考虑到二分答案。
2. 那我么我们来考虑怎么快速判断答案是否可以大于等于 $x$ 呢？我们考虑在什么情况下答案会发生变化，很显然只要当一个大于等于 $x$ 的点转向小于 $x$ 的点或者一个小于 $x$ 的点转向大于等于 $x$ 的点时答案才会发生变化，因此我们可以给点分类，这样就形成了一个二分图。
3. 问题就转化成了两个人在二分图上移动，每跨一条边答案就会反转，而我们要求出 $1$ 位置的答案，首先很容易想到如果 $1$ 大于等于 $x$ 那么一定就会赢得比赛，因为先手可以刚开始就结束游戏。其次我们注意到如果在二分图上一个点的出度为 $0$ 这意味着输赢无法转换，但是我们已经特判掉了先手直接能赢的情况，所以自然剩下的都是输的。
4. 有了这点我们就能反向建图然后进行拓扑求出每个点的胜负状态再反推前面的，最后考虑 $1$ 的胜负状态即可。
5. 至此我们就能判断答案是否大于等于某个数，我们就可以二分值域来解决问题。
## 具体实现流程：
1. 缺省源，其中 `v` 是点权，`type_` 记录点分类，`wol` 记录胜负状态。
```cpp
#include <bits/stdc++.h>
using namespace std;
vector<int> e[250001], g[250001];
int n, m, v[250001], in[250001], type_[250001], wol[250001];
```
2. 对点分类并特判开局可以赢的情况。
```cpp
bool check(int x) {
	memset(in, 0, sizeof(in));
	memset(wol, -1, sizeof(wol));
	for (int i = 1; i <= n; i++)
		if (v[i] >= x)
			type_[i] = 1;
		else
			type_[i] = 2;
	if (type_[1] == 1)
		return true;
```
3. 构造反向二分图。
```cpp
	for (int i = 1; i <= n; i++)
		g[i].clear();
	for (int i = 1; i <= n; i++)
		for (int j = 0; j < e[i].size(); j++)
			if (type_[i] != type_[e[i][j]]) {
				in[i]++;
				g[e[i][j]].push_back(i);
			}
```
4. 拓扑得到每个点的胜负情况并确定答案是否大于等于 $x$。
```cpp
	queue<int> q;
	for (int i = 1; i <= n; i++)
		if (in[i] == 0) {
			wol[i] = false;
			q.push(i);
		}
	while (!q.empty()) {
		int u = q.front();
		q.pop();
		for (int i = 0; i < g[u].size(); i++) {
			int v = g[u][i];
			if (wol[v] != -1)
				continue;
			if (wol[u] == 0) {
				wol[v] = 1;
				q.push(v);
			}
			else if (--in[v] == 0) {
				wol[v] = 0;
				q.push(v);
			}
		}
	}
	return wol[1] == 1;
}
```
5. 读入数据并建图。
```cpp
int main() {
	cin >> n >> m;
	int l = 2e9, r = -2e9, ans;
	for (int i = 1; i <= n; i++) {
		cin >> v[i];
		l = min(l, v[i]);
		r = max(r, v[i]);
	}
	for (int i = 1; i <= m; i++) {
		int u, v;
		cin >> u >> v;
		e[u].push_back(v);
	}
```
6. 二分并输出答案。
```cpp
	while (l <= r) {
		int mid = (l + r) / 2;
		if (check(mid)) {
			ans = mid;
			l = mid + 1;
		}
		else
			r = mid - 1;
	}
	cout << ans;
	return 0;
}
```
## 完整代码：
```cpp
#include <bits/stdc++.h>
using namespace std;
vector<int> e[250001], g[250001];
int n, m, v[250001], in[250001], type_[250001], wol[250001];
bool check(int x) {
	memset(in, 0, sizeof(in));
	memset(wol, -1, sizeof(wol));
	for (int i = 1; i <= n; i++)
		if (v[i] >= x)
			type_[i] = 1;
		else
			type_[i] = 2;
	if (type_[1] == 1)
		return true;
	for (int i = 1; i <= n; i++)
		g[i].clear();
	for (int i = 1; i <= n; i++)
		for (int j = 0; j < e[i].size(); j++)
			if (type_[i] != type_[e[i][j]]) {
				in[i]++;
				g[e[i][j]].push_back(i);
			}
	queue<int> q;
	for (int i = 1; i <= n; i++)
		if (in[i] == 0) {
			wol[i] = false;
			q.push(i);
		}
	while (!q.empty()) {
		int u = q.front();
		q.pop();
		for (int i = 0; i < g[u].size(); i++) {
			int v = g[u][i];
			if (wol[v] != -1)
				continue;
			if (wol[u] == 0) {
				wol[v] = 1;
				q.push(v);
			}
			else if (--in[v] == 0) {
				wol[v] = 0;
				q.push(v);
			}
		}
	}
	return wol[1] == 1;
}
int main() {
	cin >> n >> m;
	int l = 2e9, r = -2e9, ans;
	for (int i = 1; i <= n; i++) {
		cin >> v[i];
		l = min(l, v[i]);
		r = max(r, v[i]);
	}
	for (int i = 1; i <= m; i++) {
		int u, v;
		cin >> u >> v;
		e[u].push_back(v);
	}
	while (l <= r) {
		int mid = (l + r) / 2;
		if (check(mid)) {
			ans = mid;
			l = mid + 1;
		}
		else
			r = mid - 1;
	}
	cout << ans;
	return 0;
}
```
