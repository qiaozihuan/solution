## 题意回顾

$ n $ 点 $ m $ 边有向图欧拉路径构造，要求包含给定的 $ t $ 个总长度为 $ K $ 的特征子段，无重边。

$ 2 \le n \le 5 \times 10^4 $，$ 1 \le m \le 2 \times 10^5 $，$ 0 \le t \le 10^4 $，$ 0 \le K \le 10^5 $。

## 分析

$ t=0 $ 问题是简单的，考虑如何处理特征子段。

因为无重边，因此每条边都是唯一的，特征子段每相邻两个点查询边表可以得到一个边特征子段，建立一张以边为点的图，将子段上相邻的边连接。

此时，因为边的唯一性，这张图必须由若干条互不相交的链构成。

我们取出每条链，将链头点对应原图上边的起点连向链尾点对应原图上边的终点，意味着我们省略掉这条链中间的步骤；对于每个这张图上的孤点，即原图中的自由边，我们直接保留在原图上；受到限制的非自由边全部删除。

可以理解为，我们把必须连续经过的边压缩了，此时我们在新图上跑欧拉回路算法即可。

注意最后需要解压缩这些被压缩的边。

## 实现细节

* 特征子段中，如果出现图上根本没有的边，无解。
* 互不相交的链这个特征，注意判断相交链和出现环的情况。
* 建新图时注意特判掉一条边下一条边必须为两条不同的边的情况。
* 原图中，可能没有欧拉回路。
* 为了方便解压缩时的操作，在压缩边的时候，可以开一个边表来记录这条压缩后的边对应一列点，可能压缩后出现重边，此时可以把边表变成压缩边对点列编号的映射，开一个数组用类似链式前向星的思想指向这个点列之前被覆盖掉的这条压缩边对应的上一个点列。
* 最后要特判解压缩失败的情况，即存在点列未被解压缩。

## AC 代码

```cpp
#include <iostream>
#include <cstdio>
#include <algorithm>
#include <map>
#include <utility>
#include <vector>
#include <set>
#include <stack>
#define jsx pair<int, int>
using namespace std;
const int N = 2e5 + 5;
int n, m, q;
int ui[N], vi[N];
map<jsx, int> mp, gt;
vector<int> vec, git[N];
int nxt[N], tyu[N], fub[N], vis[N], yuc[N], boc[N], wfs[N], cur[N];
stack<int> pat;
int prepare(int u, int ls) {
	if(vis[u]) {
		vis[0] = -1;
		return -1;
	}
	vis[u] = 1;
	git[ls].push_back(u);
	if(!nxt[u]) return u;
	return prepare(nxt[u], ls);
}
vector<int> g[N];
void dfs(int u) {
	for(int i = cur[u]; i < g[u].size(); i = cur[u]) {
		cur[u] = i + 1;
		dfs(g[u][i]);
	}
	pat.push(u);
}
vector<int> ans; 
int main() {
	scanf("%d%d", &n, &m);
	int u, v;
	for(int i = 1; i <= m; i++) scanf("%d%d", &u, &v), ui[i] = u, vi[i] = v, mp[(jsx){u, v}] = i;
	scanf("%d", &q);
	bool ok = true;
	for(int qi = 1; qi <= q; qi++) {
		int l;
		scanf("%d", &l);
		vec.clear();
		for(int i = 1; i <= l; i++) scanf("%d", &u), vec.push_back(u);
		for(int i = 1; i < l; i++) {
			tyu[i] = mp[(jsx){vec[i - 1], vec[i]}];
			if(!tyu[i]) ok = false;
		}
		for(int i = 1; i + 1 < l; i++) {
			if(nxt[tyu[i]] != tyu[i + 1] && nxt[tyu[i]]) ok = false;
			else nxt[tyu[i]] = tyu[i + 1];
		}
	}
	if(!ok) {
		puts("NIE");
		return 0;
	}
	for(int i = 1; i <= m; i++) {
		fub[nxt[i]]++;
	}
	int tcp = 1;
	for(int i = 1; i <= m; i++) {
		if(!fub[i] && nxt[i]) {
			int t = prepare(i, i);
			if(t == -1) {
				ok = false;
				break;
			} 
			int ed = vi[t];
			int st = ui[i];
			if(gt.find((jsx){st, ed}) != gt.end()) wfs[i] = gt[(jsx){st, ed}];
			gt[(jsx){st, ed}] = i;
			g[st].push_back(ed), boc[ed]++, tcp++;
		}
		if(!fub[i] && !nxt[i]) g[ui[i]].push_back(vi[i]), boc[vi[i]]++, tcp++;
		if(vis[0] < 0) {
			ok = false;
			break;
		}
	}
	for(int i = 1; i <= n; i++) {
		if(boc[i] != g[i].size()) ok = false;
	}
	if(!ok) {
		puts("NIE");
		return 0;
	}
	dfs(1);
	while(!pat.empty()) {
		int u = pat.top();
		pat.pop();
		tcp--;
		if(ans.size() == 0) {
			ans.push_back(u);
			continue;
		}
		int v = ans.back();
		if(gt.find((jsx){v, u}) != gt.end()) {
			int t = gt[(jsx){v, u}];
			if(wfs[t]) gt[(jsx){v, u}] = wfs[t];
			else gt.erase((jsx){v, u});
			for(int i = 0; i < git[t].size(); i++) {
				ans.push_back(vi[git[t][i]]);
			}
		} else {
			ans.push_back(u);
		}
	}
	if(tcp || gt.size() > 0 || ans.size() != m + 1) {
		puts("NIE");
		return 0;
	}
	puts("TAK");
	for(int i = 0; i < ans.size(); i++) printf("%d\n", ans[i]);
	return 0;
}
```
