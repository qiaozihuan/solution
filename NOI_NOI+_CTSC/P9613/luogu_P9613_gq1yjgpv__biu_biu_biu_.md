## 题意
> 给你一些文本串 $S$，求有多少个长度为 $n$ 的 $T$，使得 $T$ 任意一个子串在 $S$ 中都没有出现过。答案对 $10^9+7$ 取模。$1\le n\le 10^9,1\le |S|\le 100$。

## 题解
这个题的 $n$ 特别大，无法直接处理。

我们建出 AC 自动机，然后可以得到每一个点是否满足其后缀不在 $T$ 中，设这个值为 $f=0/1$。

我们分析一下，相当于就是从根节点到某一个节点不经过任何 $f=1$ 的节点，要经过 $n$ 次的方案数。

显然这是一个矩阵快速幂的板子题，考虑定义 $dp_{i,j}$ 表示 $i\to j$ 经过若干条边的方案数。一开始只能经过 $1$ 条边，可以通过 AC 自动机预处理。

然后直接跑矩阵快速幂，时间复杂度 $O(|T|^3\log n)$。

:::info[代码]
```cpp
#include <bits/stdc++.h>
using namespace std;

const int mod = 1e9+7;
const int N = 105;
int n, m;
int cnt = 1;
int son[N][26];
int nxt[N];
bool fg[N];
struct Mat {
	int a[N][N];
	Mat() {
		memset(a, 0, sizeof a);
	}
	Mat operator * (const Mat &other) const {
		Mat res;
		for (int i = 1; i <= cnt; i++) {
			for (int k = 1; k <= cnt; k++) {
				if (!a[i][k]) continue;
				for (int j = 1; j <= cnt; j++) {
					res.a[i][j] = (res.a[i][j] + 1LL * a[i][k] * other.a[k][j]) % mod;
				}
			}
		}
		return res;
	}
};
void insert(const string &s) {
	int p = 1;
	for (char ch : s) {
		int c = ch - 'a';
		if (!son[p][c]) son[p][c] = ++cnt;
		p = son[p][c];
	}
	fg[p] = true;
}
void getfail() {
	queue<int> q;
	for (int c = 0; c < 26; c++) {
		if (son[1][c]) {
			nxt[son[1][c]] = 1;
			q.push(son[1][c]);
		} else {
			son[1][c] = 1;
		}
	}
	while (!q.empty()) {
		int p = q.front();
		q.pop();
		for (int c = 0; c < 26; c++) {
			int &v = son[p][c];
			if (v) {
				nxt[v] = son[nxt[p]][c];
				fg[v] = fg[v] || fg[nxt[v]];
				q.push(v);
			} else {
				v = son[nxt[p]][c];
			}
		}
	}
}
Mat matpow(Mat x, int y) {
	Mat res;
	for (int i = 1; i <= cnt; i++) res.a[i][i] = 1;
	while (y) {
		if (y & 1) res = res * x;
		x = x * x;
		y >>= 1;
	}
	return res;
}
int main() {
	cin >> m >> n;
	for (int i = 1; i <= n; i++) {
		int x;
		cin >> x;
		string s;
		cin >> s;
		insert(s);
	}
	getfail();
	Mat dp;
	for (int i = 1; i <= cnt; i++) {
		if (fg[i]) continue;
		for (int c = 0; c < 26; c++) {
			int to = son[i][c];
			if (!fg[to]) {
				dp.a[i][to] = (dp.a[i][to] + 1) % mod;
			}
		}
	}
	Mat res = matpow(dp, m);
	long long ans = 0;
	for (int i = 1; i <= cnt; i++) {
		if (!fg[i]) {
			ans = (ans + res.a[1][i]) % mod;
		}
	}
	cout << ans << '\n';
	
	return 0;
}
```
:::
