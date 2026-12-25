同 [CF2181L](https://www.luogu.com.cn/problem/CF2181L)。

记 $S=\sum_{i=1}^n|t_i|$。

可以对题面中的“词元”进行离散化，这就是一个字符集大小为 $S$ 的 字符串问题。

考虑对于固定的 $k$ 如何计算答案。题意要求为构造一个二元函数 $f$，满足对每一对字符串和字符 $a,b$（$a$ 为字符串 $b$ 为字符），$f(a,b)\in[0,1]$，且对于固定的 $a$，有 $\sum_{i=1}^Sf(a,i)=1$。设第 $i$ 个 LLM 生成的字符为 $b_i$，它前面的 $k$ 个字符（也可能不足 $k$ 个）构成的字符串为 $a_i$，则要最小化 $\sum_{i}-\log_2f(a_i,b_i)$。此处认为 $-\log_2{0}=+\infin$，也就是要求所有 $f(a_i,b_i)\in(0,1]$。

对于每一个字符串 $a$，考虑所有 $a_i=a$ 的 $(a_i,b_i)$，不难发现不同的 $a$ 之间是独立的。设在这些 $b_i$ 中，字符 $j$ 出现了 $c_j$ 次，$f(a,j)=x_j$，则限制为 $\sum_j{c_jx_j}=1$，要最小化：
$$
F=\sum_{j}-c_j\log_{2}{x_j}=-\log_{2}{\prod_jx_j^{c_j}}
$$
由均值不等式可得最优情况下取 $x_j=\dfrac{c_j}{\sum{c}}$，此时有 $F=(\sum{c})\log_2{\sum{c}}-\sum_j{c_j\log_2{c_j}}$，记 $g(x)=x\log_2{x}$，则 $F=g(\sum_j{c_j})-\sum_j{g(c_j)}$。

通过哈希和哈希表即可以 $\mathcal O(S)$ 求出单个 $k$ 的答案。

进一步优化上面的过程。对于子串问题，可以考虑后缀数据结构。下面介绍一种使用[广义 SAM](https://www.luogu.com.cn/problem/P6139) 的做法。

对 $n$ 个字符串建立广义 SAM。对于固定的 $k$，可以将 $a$ 分成两类，一类是 $|a|<k$，另一类是 $|a|=k$，将两种情况分开考虑。

对于 $|a|<k$，容易发现只有 $n$ 个串的长度小于 $k$ 的前缀会有贡献。这样的前缀只有 $cnt_L$ 个，也就是每个由 LLM 生成的字符对应的前缀（不包括这个字符），可以直接考虑其中每种本质不同的 $a$，贡献到所有 $k>|a|$ 的 $k$ 的答案。一种处理方式是类似上面说的用哈希。另一种是利用广义 SAM 节点对应 $\mathrm{endpos}$ 的性质，可以发现一个前缀 $a$ 一定是 $a$ 在自动机上对应的节点所代表的最长串，这种方式的好处是可以直接利用下面的线段树。

对于 $|a|=k$，任何一次下一个字符是由 LLM 生成的出现都会有贡献。考虑对于广义 SAM 上的每个节点，这个节点所代表的字符串一定是 $r-l$ 个长度分别为 $l+1\sim r$ 的字符串，而且它们 $\mathrm{endpos}$ 相同，所以它们作为 $a$ 时的 $b_i$ 都相同，进而 $c,F$ 也相同，只需要计算出这个 $F$，贡献给 $k=l+1,l+2,\dots,r$ 的答案即可。而计算这个 $F$ 是经典的 SAM 维护 $\mathrm {endpos}$ 信息，容易用线段树合并维护。

再形式化地描述一下上面所说的维护流程，如果已经明白如何用数据结构实现可以忽略。

对于字符的可重集 $X$，定义 $F(X)$ 表示将 $X$ 中的字符作为所有 $b_i$，求出的对应的 $F=g(\sum_j{c_j})-\sum_j{g(c_j)}$ 的最小值，令 $F(\varnothing)=0$。首先对于 SAM 上每个节点 $i$，设其所代表的最长字符串长度为 $len_j$，其 $\mathrm{parent}$ 树上的父节点为 $fa_i$，以及两个字符的集合 $X_i,Y_i$。对于每个由 LLM 生成的字符 $t_i[j]$，设前缀 $t_i[1\dots j-1]$ 对应 SAM 上节点为 $u$，则往 $X_u$ 中加入 $t_i[j]$。再令 $Y_u=\bigcup_{v\in\mathrm{subtree(u)}}X_v$，其中 $\mathrm{subtree}(u)$ 为 $u$ 在 $\mathrm{parent}$ 树上的子树。则每个 $F(X_u)$ 贡献给所有 $k>len_u$ 的 $ans_k$，每个 $F(Y_u)$ 贡献给所有 $len_{fa_u}<k\le len_u$ 的 $ans_k$。线段树合并维护的即为所有 $Y$。

复杂度瓶颈有用 map 建广义 SAM 和线段树合并两部分，均为 $\mathcal O(S\log S)$。~~刚好是 g(S)~~。

参考实现如下：

其中 `insert` 为广义 SAM 模板，`SGT` 为线段树合并模板，几个 `read` 用于处理输入。

```cpp
#include <bits/stdc++.h>
typedef double RN;
typedef long long LL;

int read()
{
	int s = 0; int f = 1, c = getchar();
	for (; !isdigit(c); c = getchar()) f ^= (c == '-');
	for (; isdigit(c); c = getchar()) s = s * 10 + (c ^ 48);
	return f ? s : -s;
}
const int inf = 0x3f3f3f3f;
const LL INF = 0x3f3f3f3f3f3f3f3fll;
template<typename T> void Fmin(T &x, T y){ if (y < x) x = y; }
template<typename T> void Fmax(T &x, T y){ if (x < y) x = y; }
const int MAXN = 300005;
struct SAM
{
	int f, len;
	std::map<int, int> tr; 
} sam[MAXN << 1];
int N = 1;
int insert(int c, int p)
{
	auto it = sam[p].tr.find(c);
	if (it != sam[p].tr.end())
	{
		int nxt = it->second;
		if (sam[nxt].len == sam[p].len + 1) return nxt;
		int x = ++N;
		sam[x].tr = sam[nxt].tr;
		sam[x].f = sam[nxt].f, sam[x].len = sam[p].len + 1;
		for (; p && sam[p].tr[c] == nxt; p = sam[p].f) sam[p].tr[c] = x;
		sam[nxt].f = x;
		return x;
	}
	int x = ++N; 
	sam[x].len = sam[p].len + 1;
	for (; p && sam[p].tr.find(c) == sam[p].tr.end(); p = sam[p].f) sam[p].tr[c] = x;
	if (!p) sam[x].f = 1;
	else 
	{
		int nxt = sam[p].tr[c];
		if (sam[nxt].len == sam[p].len + 1) sam[x].f = nxt;
		else 
		{
			int clone = ++N;
			sam[clone].tr = sam[nxt].tr;
			sam[clone].f = sam[nxt].f, sam[clone].len = sam[p].len + 1;
			for (; p && sam[p].tr[c] == nxt; p = sam[p].f) sam[p].tr[c] = clone;
			sam[nxt].f = sam[x].f = clone;
		}
	}
	return x;
}
int n, V, S;
int rt[MAXN << 1];
RN val[MAXN];
std::map<std::string, int> ID;
std::vector<int> a[MAXN], b[MAXN];
namespace SGT
{
	const int MAXS = 10000005;
	RN sgt[MAXS]; int cnt[MAXS], ls[MAXS], rs[MAXS], tot;
	void maintain(int x)
	{
		sgt[x] = sgt[ls[x]] + sgt[rs[x]];
		cnt[x] = cnt[ls[x]] + cnt[rs[x]];
	}
	void modify(int &x, int l, int r, int pos)
	{
		if (!x) x = ++tot;
		if (l == r) return sgt[x] = val[++cnt[x]], void();
		int mid = (l + r) >> 1;
		if (pos <= mid) modify(ls[x], l, mid, pos);
		else modify(rs[x], mid + 1, r, pos);
		maintain(x);
	}
	int merge(int x, int y, int l, int r)
	{
		if (!x || !y) return x | y;
		if (l == r) return sgt[x] = val[cnt[x] += cnt[y]], x;
		int mid = (l + r) >> 1;
		ls[x] = merge(ls[x], ls[y], l, mid);
		rs[x] = merge(rs[x], rs[y], mid + 1, r);
		maintain(x);
		return x;
	}
	RN query(int x){ return !x ? 0 : val[cnt[x]] - sgt[x]; }
}
int read_token()
{
	std::string s; char c = getchar();
	for (; !(33 <= c && c <= 126); c = getchar()) ;
	for (; 33 <= c && c <= 126; c = getchar()) s += c;
	auto it = ID.find(s);
	if (it == ID.end()) return ID[s] = ++V;
	return it->second;
}
void read_text(std::vector<int> &a, std::vector<int> &b)
{
	int m = read(); a.assign(m, 0), b.assign(m, 0);
	for (int i = 0; i < m; i++) a[i] = read_token();
	static char s[MAXN]; scanf("%s", s);
	for (int i = 0; i < m; i++) b[i] = (s[i] == 'L');
}
void init()
{
	n = read();
	for (int i = 1; i <= n; i++) 
		read_text(a[i], b[i]), S += a[i].size();
	for (int i = 1; i <= S; i++)
		val[i] = i * log2(i);
	for (int i = 1; i <= n; i++)
		for (int j = 0, x = 1; j < a[i].size(); j++)
		{
			if (b[i][j]) SGT::modify(rt[x], 1, V, a[i][j]);
			x = insert(a[i][j], x);
		}
}
int id[MAXN << 1];
RN ans[MAXN];
void topo_sort()
{
	static int cnt[MAXN];
	memset(cnt, 0, (S + 1) << 2);
	for (int i = 1; i <= N; i++) cnt[sam[i].len]++;
	for (int i = 1; i <= S; i++) cnt[i] += cnt[i - 1];
	for (int i = 1; i <= N; i++) id[cnt[sam[i].len]--] = i;
}
void solve()
{
	topo_sort();
	for (int x = 1; x <= N; x++)
		ans[sam[x].len + 1] += SGT::query(rt[x]);
	for (int i = N; i; i--)
	{
		int x = id[i];
		RN v = SGT::query(rt[x]);
		int l, r = sam[x].len;
		if (x != 1)
		{
			int f = sam[x].f;
			l = sam[f].len + 1;
			rt[f] = SGT::merge(rt[f], rt[x], 1, V);
		}
		else l = 0;
		ans[l] += v, ans[r + 1] -= v;
	}
}
int main()
{
	init();
	solve();
	int lim = 0;
	for (int i = 1; i <= n; i++) Fmax(lim, (int)a[i].size());
	for (int i = 1; i < lim; i++) ans[i] += ans[i - 1];
	for (int K = 0; K < lim; K++) printf("%.12lf\n", ans[K]);
	return 0;
}
```
