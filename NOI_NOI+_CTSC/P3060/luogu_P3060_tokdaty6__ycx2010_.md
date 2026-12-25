## 题目描述

给定一棵树，每个节点上有括号，求树的平衡路径中的最大嵌套层数。

## 分析

把左括号当成 $1$，右括号当成 $-1$。

于是我们发现一个括号序列的最大嵌套层数就等于它的最大前缀和。

使用点分治，我们需要维护的是路径是否合法以及最大前缀和。

判断路径是否合法可以直接用括号匹配，最大前缀和则是需要每一条路径上和的最大值以及最大前缀和的最大值。

## 代码

```cpp
#include <bits/stdc++.h>
using namespace std;

const int N = 40010;
int n, ans;
int h[N], e[N * 2], ne[N * 2], idx;
int a[N], t[N][2];
bool vis[N];
vector<int> v, s;

void add(int a, int b) {
	e[idx] = b, ne[idx] = h[a], h[a] = idx ++ ;
}

int qsiz(int u, int fa) {
	int sz = 1;
	for (int i = h[u]; ~i; i = ne[i]) {
		int j = e[i];
		if (j == fa || vis[j]) continue;
		sz += qsiz(j, u);
	}
	return sz;
}

int dfs(int u, int fa, int al, int &de) {
	int sz = 1, mx = 0;
	for (int i = h[u]; ~i; i = ne[i]) {
		int j = e[i];
		if (j == fa || vis[j]) continue;
		int tmp = dfs(j, u, al, de);
		sz += tmp, mx = max(mx, tmp);
	}
	if (al - sz <= al / 2 && mx <= al / 2) de = u;
	return sz;
}

void dfs2(int u, int fa, int lv, int rv, int nw, int mxp) {
	if (lv == 0) {
		ans = max(ans, max(t[rv][0] + mxp, t[rv][1]));
	}
	for (int i = h[u]; ~i; i = ne[i]) {
		int j = e[i];
		if (j == fa || vis[j]) continue;
		if (a[j]) {
			dfs2(j, u, lv + 1, rv, nw + 1, max(mxp, nw + 1));
		} else {
			if (lv > 0) dfs2(j, u, lv - 1, rv, nw - 1, mxp);
			else dfs2(j, u, lv, rv + 1, nw - 1, mxp);
		}
	}
}

void dfs3(int u, int fa, int lv, int rv, int nw, int mxp) {
	if (rv == 0) t[lv][0] = max(t[lv][0], nw), t[lv][1] = max(t[lv][1], mxp), v.push_back(lv);
	for (int i = h[u]; ~i; i = ne[i]) {
		int j = e[i];
		if (j == fa || vis[j]) continue;
		if (a[j]) {
			if (rv > 0) dfs3(j, u, lv, rv - 1, nw + 1, mxp + 1);
			else dfs3(j, u, lv + 1, rv, nw + 1, mxp + 1);
		} else dfs3(j, u, lv, rv + 1, nw - 1, max(0, mxp - 1));
	}	
}

void calc(int u) {
	if (a[u]) t[1][0] = t[1][1] = 1, v.push_back(1);
	for (int i = h[u]; ~i; i = ne[i]) {
		int j = e[i];
		if (vis[j]) continue;
		s.push_back(j);
		int xx = a[j] ? 1 : -1, yy = a[u] ? 1 : -1;
		dfs2(j, u, a[j], a[j] ^ 1, xx, max(xx, 0));
		int ll = 0, rr = 0;
		if (a[u]) ll ++ ;
		else rr ++ ;
		if (a[j]) {
			if (rr) rr -- ;
			else ll ++ ;
		} else {
			rr ++ ;
		}
		dfs3(j, u, ll, rr, xx + yy, max(0, max(xx, xx + yy)));
	}
	ans = max(ans, t[0][1]);
	for (int i : v) t[i][0] = t[i][1] = -2e9;
	while (v.size()) v.pop_back();
	if (a[u]) t[1][0] = t[1][1] = 1, v.push_back(1);
	reverse(s.begin(), s.end());
	for (int j : s) {
		int xx = a[j] ? 1 : -1, yy = a[u] ? 1 : -1;
		dfs2(j, u, a[j], a[j] ^ 1, xx, max(xx, 0));
		int ll = 0, rr = 0;
		if (a[u]) ll ++ ;
		else rr ++ ;
		if (a[j]) {
			if (rr) rr -- ;
			else ll ++ ;
		} else {
			rr ++ ;
		}
		dfs3(j, u, ll, rr, xx + yy, max(0, max(xx, xx + yy)));
	}
	while (s.size()) s.pop_back();
	for (int i : v) t[i][0] = t[i][1] = -2e9;
	while (v.size()) v.pop_back();
	vis[u] = true;
	for (int i = h[u]; ~i; i = ne[i]) {
		int j = e[i];
		if (vis[j]) continue;
		int dd;
		dfs(j, u, qsiz(j, u), dd);
		calc(dd);
	}
}

int main() {
	scanf("%d", &n);
	memset(h, -1, sizeof h);
	memset(t, 0x8f, sizeof t);
	for (int i = 2, p; i <= n; i ++ ) scanf("%d", &p), add(p, i), add(i, p);
	for (int i = 1; i <= n; i ++ ) {
		char c;
		cin >> c;
		if (c == '(') a[i] = 1;
		else a[i] = 0;
	}
	int dd;
	dfs(1, -1, n, dd);
	calc(dd);
	printf("%d\n", ans);
	return 0;
}
```
