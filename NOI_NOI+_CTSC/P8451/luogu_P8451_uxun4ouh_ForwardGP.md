## $\text{Task}$

题目链接：[[LSOT-1] Crosspain](https://www.luogu.com.cn/problem/P8451)。

实现数据结构：

1. 维护一个带有版本回退与新增元素操作的字符串集合。
2. 查询某版本字符串集合中的元素在给定字符串中出现的总次数。

## $\text{Solution}$

题目的询问明显是 AC 自动机上查询，但发现有版本回退操作，可持久化 AC 自动机是不现实的。但是考虑到没有强制在线，可以通过**操作树**将回退操作转换为撤销操作。

此时只需要在对操作树进行深度优先搜索时加入或删除字符串即可。

因此先将所有操作 1 对应的字符串插入 ACAM，每次加入/删除字符串显然就是在该字符串对应的 fail 树节点位置进行单点加减操作，每次查询时在 AC 自动机上走到一个节点时，将 fail 祖先链上的所有点权求和加入答案。

单点加链查询，可以等价转换为子树加单点查询，因此树状数组维护即可。

## $\text{Code}$

```c++
#include <bits/stdc++.h>
using namespace std;

constexpr int N = 1e6+5;
constexpr int M = 5e5+5;
#define lowbit(x) ((x)&(-x))

struct Aho_Corasick {
	struct Trie {
		int son[26];
		void init() {
			memset(son, 0, sizeof son);
		}
	} trie[N];
	int fail[N], tot;
	queue<int> q;
	vector<int> e[N];
	
	int insert(string& s) {
		int u = 0, len = s.size();
		for (int i = 0; i < len; i++) {
			int& son = trie[u].son[s[i]-'a'];
			if (!son) trie[son = ++tot].init();
			u = son;
		}
		return u;
	}
	
	int dfn[N], out[N], timer;
	void dfs(int u) {
		dfn[u] = ++timer;
		for (auto v : e[u]) dfs(v);
		out[u] = timer;
	}
	
	void build() {
		for (int i = 0; i < 26; i++) {
			if (trie[0].son[i]) q.push(trie[0].son[i]);
		}
		while (!q.empty()) {
			int u = q.front();
			q.pop();
			for (int i = 0; i < 26; i++) {
				if (trie[u].son[i]) {
					fail[trie[u].son[i]] = trie[fail[u]].son[i];
					q.push(trie[u].son[i]);
				} else {
					trie[u].son[i] = trie[fail[u]].son[i];
				}
			}
		}
		for (int i = 1; i <= tot; i++) {
			e[fail[i]].emplace_back(i);
		}
		dfs(0);
	}
	
	int tree[N];
	void update(int x, int v) {
		while (x <= timer) {
			tree[x] += v;
			x += lowbit(x);
		}
	}
	int query(int x) {
		int rst = 0;
		while (x) {
			rst += tree[x];
			x -= lowbit(x);
		}
		return rst;
	}
	
	int getans(string& s) {
		int u = 0, rst = 0, len = s.size();
		for (int i = 0; i < len; i++) {
			u = trie[u].son[s[i]-'a'];
			rst += query(dfn[u]);
		}
		return rst;
	}
	
} acam;

int n, opt[M], rst[M], pos[M];
string s[M];
vector<int> e[M];

void dfs(int u) {
	if (opt[u] == 1) {
		acam.update(acam.dfn[pos[u]], 1);
		acam.update(acam.out[pos[u]]+1, -1);
	}
	if (opt[u] == 2) {
		rst[u] = acam.getans(s[u]);
	}
	for (auto v : e[u]) dfs(v);
	if (opt[u] == 1) {
		acam.update(acam.dfn[pos[u]], -1);
		acam.update(acam.out[pos[u]]+1, 1);
	}
}

int main() {
	ios::sync_with_stdio(false);
	cin.tie(0); cout.tie(0);
	cin >> n;
	for (int i = 1, x; i <= n; i++) {
		cin >> opt[i] >> x >> s[i];
		e[x].emplace_back(i);
		if (opt[i] == 1) {
			pos[i] = acam.insert(s[i]);
		}
	}
	acam.build();
	dfs(0);
	for (int i = 1; i <= n; i++) {
		if (opt[i] == 2) printf("%d\n", rst[i]);
	}
	
	return 0;
} 
```
