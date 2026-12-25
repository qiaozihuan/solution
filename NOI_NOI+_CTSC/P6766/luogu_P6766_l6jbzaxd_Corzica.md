先考虑一个子问题，如果现在给一棵指定形态的树，怎么去构造这个序列。

不难想到可以把根的每一棵子树中的点的深度提取出来，从大到小排序，每一次取最靠前且不和自身在一个子树内的点作为后继，根节点放在最后。

但是这样有一个问题，如果有一个子树的大小远远大于其他的点怎么办？答案是显然的，我们要找出这个树的重心作为根节点，重心的最大子树的大小不超过总结点数的一半，这样我们总是能够保证能构造出来这样的序列。

我们得到这些信息需要 $n-1$ 次的全体查询深度。因为度数小于等于 $3$，所以根下面最多只有 $3$ 个子树。在对每一个节点搞 $2$ 次询问确定在哪一个子树，总的询问次数是 $3(n-3)$。

现在的问题是在剩下的 $n$ 次询问内求出这个树的重心。先钦定一个根，对于重心而言，满足子树外节点数量小于等于总结点数的一半，我们找出所有满足这种条件的点。对于这些点来说，如果不是重心，说明有一个子树的大小大于总点数一半。而重心就在那棵子树内，所以我们找所有这种点中 $siz$ 最小的即可。

实现的时候要注意子树的大小，一旦最小的两个子树大小等于最大的那个，要把子树进行合并再去处理。

```cpp
#include "fun.h"
#include <bits/stdc++.h>
using namespace std;
int hoursRequired(int X, int Y);
int attractionsBehind(int X, int Y);
vector<pair<int, int>> a[5];
int n, maxa, maxb, d[100005], c[5], cnt, name[100005];
std::vector<int> createFunTour(int N, int Q) {
	n = N;
	if (n <= 2) {
		vector<int> v;
		for (int i = 0; i < n; i++) v.push_back(i);
		return v;
	}
	maxa = n, maxb = 1;
	int op;
	for (int i = 2; i <= n; i++) {
		op = attractionsBehind(0, i - 1);
		if (n - op <= (n / 2) && op < maxa) {
			maxa = op, maxb = i;
		}
	}
	for (int i = 1; i <= n; i++) {
		if (i == maxb) continue;
		d[i] = hoursRequired(i - 1, maxb - 1);
		if (d[i] == 1) c[++cnt] = i, name[i] = cnt;
	}
	for (int i = 1; i <= n; i++) {
		if (i == maxb) continue;
		if (d[i] == 1) {
			a[name[i]].push_back(make_pair(1, i));
			continue;
		}
		for (int j = 1; j < cnt; j++) {
			if (hoursRequired(i - 1, c[j] - 1) == d[i] - 1) {
				name[i] = name[c[j]];
				break;
			}
		}
		if (!name[i]) name[i] = cnt;
		a[name[i]].push_back(make_pair(d[i], i));
	}
	for (int i = 1; i <= cnt; i++) sort(a[i].begin(), a[i].end());
	for (int i = 2; i <= cnt; i++) {
		if (a[i].size() > a[1].size()) swap(a[i], a[1]);
	}
	a[cnt].push_back(make_pair(0, maxb));
	sort(a[cnt].begin(), a[cnt].end());
	for (int i = 2; i <= cnt; i++) {
		if (a[i].size() > a[1].size()) swap(a[i], a[1]);
	}
	if (a[1].size() == a[2].size() + a[3].size() && cnt == 3) {
		for (pair<int, int> i : a[3]) a[2].push_back(i);
		sort(a[2].begin(), a[2].end());
		cnt--;
	}
	int cur = 0, opp;
	int er = -1,  err = -1;
	for (int j = 1; j <= cnt; j++) {
		if (a[j].size() == 0 || j == cur) continue;
		if (a[j][a[j].size() - 1].first > er) {
			er = a[j][a[j].size() - 1].first;
			err = j;
		}
	}
	cur = err;
	vector<int> ans;
	for (int i = 1; i <= n; i++) {
		ans.push_back(a[cur][a[cur].size() - 1].second - 1);
		opp = a[cur][a[cur].size() - 1].first;
		a[cur].pop_back();
		er = -1,  err = -1;
		if (i == n) break;
		for (int j = 2; j <= cnt; j++) {
			if (a[j].size() > a[1].size()) {
				swap(a[j], a[1]);
				if (cur == j) cur = 1;
				else if (cur == 1) cur = j;
			}
		}
		if (a[1].size() == a[2].size() + a[3].size() && cnt == 3) {
			if (cur == 2) swap(a[2], a[3]);
			if (a[2].size()) {
				if (opp < a[2][a[2].size() - 1].first) {
					ans.push_back(a[2][a[2].size() - 1].second - 1);
					a[2].pop_back();
					i++;
				}
			}
			for (pair<int, int> i : a[3]) a[2].push_back(i);
			sort(a[2].begin(), a[2].end());
			cur = 2;
			cnt--;
		}
		if (i == n) break;
		for (int j = 1; j <= cnt; j++) {
			if (a[j].size() == 0 || j == cur) continue;
			if (a[j][a[j].size() - 1].first > er) {
				er = a[j][a[j].size() - 1].first;
				err = j;
			}
		}
		cur = err;
	}
//	for (int i : ans) cout << i << " ";
	return ans;
};

```
