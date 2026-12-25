选择使用~~淀粉质~~点分治。

调了一个晚上。。。

upd:增加了代码注释，去除了一些错别字。

我们发现对于一条经过当前重心的括号序列，会被分成两部分，在重心之前的我们称为**前缀括号序列**，反之称为**后缀括号序列**，可以分别对前缀括号序列和后缀括号序列化简，即删掉配对的括号，那么，发现最后的形式就是 `((..()..))`。

那么，对于每一个重心的儿子 $v$，我们可以通过一次 DFS 得出 $v$ 的子树中的所有的**化简过后**的后缀括号序列（其实用一个 $l,r$ 记录左括号数和右括号数就可以了，我们可以每次加入一个右括号时就将 $l$ 减一，如果 $l$ 已经为零，那么就让 $r$ 加一），以及**原括号序列**的最大嵌套层数 $mxv$（$mxv$ 的计算可以通过记录一个 $s$，$s$ 代表 $l - r$ 的值，让 $mxv$ 不断与 $s$ 取最值即可），然后建立一个桶 $cnt$，对于每一个 $cnt_i$，记录在先前的子树中，剩余左括号为 $i$ 的前缀括号序列的最大嵌套层数，那么答案就是 $\max\{cnt_r,r+mxv\}$（原来的最大嵌套层数外面在套 $r$ 层）。同时，对于原本就是合法的括号序列，我们可以顺便在 DFS 中计算出答案。现在，我们已经统计了经过重心的括号序列（起点和终点在子树内），从重心出发的括号序列，那么还有在重心结尾的序列没有统计，不过别急，我们可以在后面一次 DFS 中顺便算出。

前文提到了我们的桶 $cnt$，那么让我们想想如何算出 $cnt$。可以再次使用一次 DFS，与先前的 DFS 类似，但是是在前面不断插入的（算前缀括号序列），所以我们对于 $l, r, mxv$ 的计算会出现一些改变，不过 $l, r$ 的计算是比较浅显的，相信读者自己也能够想出，所以就不提了（与前文的计算是类似的，具体看代码），让我们着重讲一下 $mxv$ 怎么算，类似与最大子段和，$mxv$ 要么是之前的 $mxv$ 加上变化的值，要么重新按当前的值算，也就是说，如果为左括号，那么 $mxv = \max \{ 1, mxv + 1 \}$，反之则为 $mxv = \max \{ -1, mxv - 1 \}$。同时，对于之前提到的最后一种情况，由于此次 DFS 是计算前缀括号序列的，所以可以一并算出。

至此，问题已经解决大半了，但仍有些许细节没有完善，我们发现，这样的做法是有缺陷的，当前子树的后缀括号序列只能够和之前子树的前缀括号序列拼接，无法与之后的前缀括号序列拼接，所以要倒着在扫一遍。

记得清空桶，要赋值成极小值。

对于重心是包含在前缀还是在后缀的问题，二者都是可以的，我的代码选择包含在后缀括号序列之中。

至此，问题已全部解决。

:::success[Code]
```
#include <bits/stdc++.h>
using namespace std;
#define rep(i, s, t) for (int i = s; i <= t; i++)
#define pre(i, s, t) for (int i = s; i >= t; i--)
#define pb push_back
const int N = 4e4 + 2, INF = 2e9;
int n, a[N], sz[N], mx[N], st[N], cnt[N], tot, rt, ans; 
// tot 是当前递归到的树的大小，mx 用于记录以该点为根的子树的最大大小，st 标记是否做过重心
vector<int> g[N], all; // all 用于存贮需要还原的 cnt 数组的位置
void grt(int u, int fa) {
	sz[u] = 1, mx[u] = 0;
	for (int v : g[u]) if (v != fa && !st[v]) 
		grt(v, u), sz[u] += sz[v], mx[u] = max(mx[u], sz[v]);
	mx[u] = max(mx[u], tot - sz[u]);
	if (mx[u] < mx[rt]) rt = u;
}
void dfs1(int u, int fa, int l, int r, int mxv, int s) { // 含根
	if (a[u]) l++, s++, mxv = max(mxv, s); // 左括号为 1，否则为 0
	else l ? (l--) : (r++), s--;
	if (l == 0 && r == 0) ans = max(ans, mxv); // 本身就合法的情况
	if (l == 0 && cnt[r] != -INF) ans = max(ans, max(cnt[r], r + mxv)); // cnt_r 必须存在才能转移
	for (int v : g[u]) if (v != fa && !st[v]) dfs1(v, u, l, r, mxv, s);
}
void dfs2(int u, int fa, int l, int r, int mxv, int s) { // 不含根
	if (!a[u]) r++, s--, mxv = max(-1, mxv - 1); // 这里变成了出现左括号就尝试删掉
	else r ? (r--) : (l++), s++, mxv = max(1, mxv + 1);
	if (r == 0) {
		(cnt[l] == -INF) && (all.push_back(l), 1), cnt[l] = max(cnt[l], mxv);
		if (!a[rt] && l == 1) ans = max(ans, mxv); // 处理特殊情况
	}
	for (int v : g[u]) if (v != fa && !st[v]) dfs2(v, u, l, r, mxv, s);
}
void div(int u) {
	rt = 0, grt(u, -1), grt(rt, -1), st[rt] = 1; // 第二次 grt 的目的是算出 rt 的各个子树的大小
	for (int v : g[rt]) if (!st[v]) { // 不要漏判了，不然会 TLE
		dfs1(v, rt, a[rt], !a[rt], a[rt] ? 1 : -1, a[rt] ? 1 : -1);
		dfs2(v, rt, 0, 0, 0, 0);
	}
	for (int x : all) cnt[x] = -INF;
	all.clear(); // 记得清空
	pre(i, g[rt].size() - 1, 0) { // 反向扫一遍
		int v = g[rt][i];
		if (st[v]) continue;
		dfs1(v, rt, a[rt], !a[rt], a[rt] ? 1 : -1, a[rt] ? 1 : -1);
		dfs2(v, rt, 0, 0, 0, 0);
	}
	for (int x : all) cnt[x] = -INF;
	all.clear();
	for (int v : g[rt]) if (!st[v]) tot = sz[v], div(v);
}
signed main() {
	ios::sync_with_stdio(0);
	cin.tie(0), cout.tie(0);
	cin >> n;
	rep(i, 2, n) { int x; cin >> x; g[i].pb(x), g[x].pb(i);	}
	rep(i, 1, n) { char c; cin >> c, a[i] = c == '('; }
	fill(cnt, cnt + n + 1, -INF); // 先赋成极小值
	mx[rt = 0] = INF, tot = n, div(1), cout << ans << '\n';
	return 0;
}
```
:::
