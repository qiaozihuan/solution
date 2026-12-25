Fragment。

宝宝题。以下记 $1/0$ 分别表示 $\texttt+/\texttt -$。

考虑特殊性质 $T$ 全为 $1$ 的做法。此时只需要把 $S$ 整体变为 $1$。发现一次操作等于合并相邻三个极长连续段，但是要求合并的中间项是长度较小的一段。注意到如果一次操作把 $1$ 合并为 $0$ 一定不优，因为使得 $0$ 连续段变长。所以只需考虑把 $0$ 段合并为 $1$ 段。用一个队列维护，如果一个 $0$ 段的长度小于两侧任意一个 $1$ 段那么可以合并把他塞进队列，每次取出队首做合并操作然后判断两侧的 $0$ 段是否可以更新，如果可以再塞进队列。用链表维护合并，时间复杂度 $O(n)$。

对于一般情况，我们把 $S$ 按照 $T$ 的连续段情况划分，对于每一段做上述特殊性质即可，但是注意对于 $T$ 的某一个极长连续段 $[l,r]$，如果 $S_l = S_{l-1}$ 或 $S_r=S_{r+1}$ 那么无解，因为操作只能合并不能分割，同时如果存在一个位置 $i$，$S_i$ 从 $0$ 变为 $1$ 且 $S_{i+1}$ 从 $1$ 变为 $0$ 那么也无解，反之亦然，因为对于相邻的位置，操作只会把他们变为同色而不是互换颜色。时间复杂度 $O(n)$。

```cpp
#include <bits/stdc++.h>
#define uint unsigned int
#define ull unsigned long long
#define LL long long
using namespace std;
const int N = 1e6 + 10;
char S[N], T[N], tmp[N]; int n;

struct Info { int len, col; } A[N]; int pre[N], nxt[N], tot;
bool vis[N];
void del(int u) {
	if (u <= 0 || u > tot) return ;
	pre[nxt[u]] = pre[u], nxt[pre[u]] = nxt[u];
}
bool check(char* S, int n) {
	int p = 1;
	for (int i = 1; i <= n; i ++) if (S[i] != S[p])
		A[++ tot] = {i - p, (S[p] == '+')}, p = i;
	A[++ tot] = {n - p + 1, (S[p] == '+')};
	for (int i = 1; i <= tot; i ++) pre[i] = i - 1, nxt[i] = i + 1;
	nxt[0] = 1, pre[tot + 1] = tot;
	queue<int> q;
	for (int i = 1; i <= tot; i ++) if (!A[i].col && A[i].len < max(A[pre[i]].len, A[nxt[i]].len)) 
		q.push(i), vis[i] = 1;
	while (!q.empty()) {
		int u = q.front(); q.pop();
		if (pre[u]) {
			A[pre[u]].len = A[pre[u]].len + A[nxt[u]].len + A[u].len;
			del(u), del(nxt[u]); u = pre[u];
		} else {
			A[nxt[u]].len = A[pre[u]].len + A[nxt[u]].len + A[u].len;
			del(u), del(pre[u]); u = nxt[u];
		}
		if (pre[u] && !vis[pre[u]] && A[pre[u]].len < A[u].len) q.push(pre[u]), vis[pre[u]] = 1;
		if (nxt[u] <= tot && !vis[nxt[u]] && A[nxt[u]].len < A[u].len)
			q.push(nxt[u]), vis[nxt[u]] = 1;
	} bool res = (nxt[0] == pre[tot + 1] && A[nxt[0]].col);
	for (int i = 1; i <= tot; i ++) A[i].len = 0, A[i].col = 0, vis[i] = 0;
	tot = 0; return res;
}

bool Solve(int l, int r) {
	if (l != 1 && (S[l] == S[l - 1] || S[l] != T[l])) return false;
	if (r != n && (S[r] == S[r + 1] || S[r] != T[r])) return false;
	if (T[l] == '-') for (int i = l; i <= r; i ++) tmp[i - l + 1] = (S[i] == '-' ? '+' : '-');
	else for (int i = l; i <= r; i ++) tmp[i - l + 1] = S[i];
	return check(tmp, r - l + 1);
}

int main() {
	freopen(".in", "r", stdin); freopen(".out", "w", stdout);
	ios :: sync_with_stdio(0); cin.tie(0); cout.tie(0);
	int _; cin >> _;
	while (_ --) {
		cin >> (S + 1) >> (T + 1); n = strlen(S + 1);
		bool Ans = true; int p = 1;
		for (int i = 1; i <= n; i ++) if (T[i] != T[p]) Ans &= Solve(p, i - 1), p = i;
		Ans &= Solve(p, n); cout << (Ans ? "Yes\n" : "No\n");
	}
	return 0;
}
```
