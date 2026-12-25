先来考虑我们需要什么来求最大生成树。根据 Kruskal 的过程，我们需要将边按边权从大到小插入图中。本题的两点间边权为点上的字符串的 LCS 长度，不妨将所有串放到广义 SAM 上。

建出自动机后，首先预处理出自动机上每一个节点对应的串的编号，然后按长度排序，枚举每个子树里的点，自底向上合并。

然而这样显然是 $n^2$ 的，如何优化？考虑我们处理完一个节点后，并不在乎转移时由他所在 parent 树的子树内的哪个节点合并。所以处理完一个节点后，任取一个在节点对应的子树内的点上传到父亲即可。

之后的步骤与 Kruskal 相同，瓶颈在于并查集，时间复杂度 $O(n\alpha(n))$。实现没有使用基数排序。

# AC 代码

```cpp
#include <bits/stdc++.h>

using namespace std;

typedef long long ll;

const int MAXN = 2e6 + 10;
const int MAXM = 4e6 + 10;

int t[MAXN][26], pos[MAXN], cnt = 1;

inline 
void add(string s, int d) {
	int len = s.length(), k = 1;
	for (int i = 0; i < len; i++) {
		if (!t[k][s[i] - 'a']) t[k][s[i] - 'a'] = ++cnt;
		k = t[k][s[i] - 'a'];
	}
}

int ch[MAXM][26], fa[MAXM], len[MAXM];

int tot = 1;

inline 
void insert(char c, int k, int &last) {
	int p = k; len[last = ++tot] = len[p] + 1;
	for (; p && !ch[p][c]; p = fa[p]) ch[p][c] = last;
	if (!p) return fa[last] = 1, void();
	int q = ch[p][c];
	if (len[p] + 1 == len[q]) return fa[last] = q, void();
	len[++tot] = len[p] + 1;
	for (int i = 0; i < 26; i++) ch[tot][i] = ch[q][i];
	fa[tot] = fa[q], fa[q] = fa[last] = tot;
	for (; ch[p][c] == q; p = fa[p]) ch[p][c] = tot;
}

queue<int> q; vector<int> g[MAXM];

inline 
void build() {
	q.push(1), pos[1] = 1;
	while (!q.empty()) {
		int u = q.front(); q.pop();
		for (int i = 0; i < 26; i++) {
			if (!t[u][i]) continue;
			insert(i, pos[u], pos[t[u][i]]), q.push(t[u][i]); 
		}
	}
}

int p[MAXN];

int find(int k) {
	return k == p[k] ? k : p[k] = find(p[k]);
}

int n, a[MAXM]; ll ans;

string s[MAXN];

int main() {
    scanf("%d", &n);
    for (int i = 1; i <= n; i++) p[i] = i;
    for (int i = 1; i <= n; i++) cin >> s[i], add(s[i], i); build();
    for (int i = 1; i <= n; i++){
        for (int j = 0, k = 1; j < s[i].size(); j++){
            g[k = ch[k][s[i][j] - 'a']].push_back(i);
        }
    }
	for (int i = 2; i <= tot; i++) a[i] = i;
	sort(a + 2, a + tot + 1, [](int x, int y) { return len[x] > len[y]; });
	for (int i = 2; i <= tot; i++) {
		for (int j = 1, u, v; j < g[a[i]].size(); j++) {
			u = find(g[a[i]][j - 1]), v = find(g[a[i]][j]);
			if (u != v) p[u] = v, ans += len[a[i]];
		}
		if (fa[a[i]]) g[fa[a[i]]].push_back(g[a[i]][0]);
	}
	printf("%lld", ans);
}
```
