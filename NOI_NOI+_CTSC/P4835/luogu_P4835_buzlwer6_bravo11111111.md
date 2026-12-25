## 题目简述
有 $n$ 个学生，学校里有三位老师（编号 $0$，$1$，$2$）。第一年每个学生已经选择了一位老师。第二年选课开始，每位学生都想换一位老师（即不能选第一年选过的老师）。同时，每个学生对其他 $n-1$ 个学生都有一个从好到坏的印象排序。你需要为每位学生分配一位老师，使得选择同一位老师的所有学生之间，彼此的印象排名都在前 $T$ 名之内。求满足条件的最小非负整数 $T$。

## 解题思路
这是一道经典的 2-SAT 问题。我们之前做的 2-SAT 题是有若干个选项，每个选项可以选择选或不选。还有若干个条件，条件内容类似于选项 $a$ 选或选项 $b$ 选。看上去似乎和这道题没关系，但我们发现，每个学生在这学期能选择的只有两个老师。这正好对应了上文所说的“有若干个选项，每个选项可以选择选或不选。”然后我们可以再简化题目，简化为求出“给出 $T$，判断上同一堂课的学生是否能满足最坏影响小于等于 $T$。”如何建边呢，举个例子当学生 $a$ 选择老师 $0$ 时，学生 $a$ 的排名列表里，位于第 $T+1$ 名及之后的学生都不能与 $a$ 选同一位老师。反之，所有排名大于 $T$ 的学生如果选择老师 $0$，则学生 $a$ 不能选择老师 $0$。最后我们再用二分求出这个 $T$ 的最大值即可。实在不懂，可以看下代码注释。

## 算法流程
二分答案 $T$。

对于每个 $T$，建 2-SAT 图并跑 Tarjan 求强连通分量。

检查是否存在变量及其否定在同一 SCC 中。

根据结果调整二分区间

## 复杂度分析
每次建图 $O(n^2)$，Tarjan $O(n)$。

二分次数 $O(\log n)$，总时间复杂度 $O(n^2 \log n)$。

空间复杂度 $O(n^2)$。

## AC代码
```cpp
#include<bits/stdc++.h>
using namespace std;
int S, tot, n, a[2001], b[2001][2001], dfn[20001], low[200001], cnt[200001], sum[20001][2];
bool vis[20001];
vector<int>v[20001], h;
void tj(int p) {//tarjian
	dfn[p] = low[p] = ++S;
	vis[p] = 1;
	h.push_back(p);
	for (int i = 0; i < v[p].size(); i++) {
		int k = v[p][i];
		if (dfn[k] == 0) {
			tj(k);
			low[p] = min(low[p], low[k]);
		} else if (dfn[k] < dfn[p] && vis[k])
			low[p] = min(low[p], dfn[k]);
	}
	if (dfn[p] == low[p]) {
		bool g = 0;
		tot++;
		while (!h.empty()) {
			int k = h.back();
			h.pop_back();
			vis[k] = 0;
			cnt[k] = tot;
			if (k == p)break;
		}
	}
	return ;
}
bool check(int p) {//判断T是否满足要求
	for (int i = 1; i <= n; i++) {
		for (int j = p + 1; j < n; j++) {
			int k = b[i][j];
			for (int x = 0; x <= 1; x++) {
				for (int y = 0; y <= 1; y++) {
					int fx = sum[i][x], fy = sum[k][y];
					if (fx == fy) { //当有冲突的学生选择同一老师时
						v[x * n + i].push_back((1 - y)*n + k); //学生x选老师(fx)or(fy)时，y只能选另一个
						v[y * n + k].push_back((1 - x)*n + i); //学生y选老师(fx)or(fy)时，x只能选另一个
					}
				}
			}
		}//正常2-sat
	}
	for (int i = 1; i <= 2 * n; i++)if (dfn[i] == 0)tj(i);
	bool g = 1;
	for (int i = 1; i <= n; i++)if (cnt[i] == cnt[i + n])g = 0;
	for (int i = 0; i <= 2 * n; i++)dfn[i] = low[i] = vis[i] = cnt[i] = 0; //别忘了清空，因为要多次使用
	for (int i = 1; i <= 2 * n; i++)while (!v[i].empty())v[i].pop_back();
	tot = S = 0;
	return g;
}
signed main() {
	ios::sync_with_stdio(0);
	cin.tie(0);
	cout.tie(0);
	cin >> n;
	for (int i = 1; i <= n; i++) {
		cin >> a[i];
		if (a[i] == 0)sum[i][0] = 1, sum[i][1] = 2;
		if (a[i] == 1)sum[i][0] = 0, sum[i][1] = 2;
		if (a[i] == 2)sum[i][0] = 0, sum[i][1] = 1;
		for (int j = 1; j < n; j++)cin >> b[i][j];
	}//输入
	int L = 0, R = n - 1, ans = n - 1;
	while (L <= R) {//二分求出T
		int mid = (L + R) / 2;
		if (check(mid)) {
			R = mid - 1;
			ans = mid;
		} else L = mid + 1;
	}
	cout << ans;
	return 0;
}
```
