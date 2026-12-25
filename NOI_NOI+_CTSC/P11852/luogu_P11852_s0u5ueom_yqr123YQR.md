点对 $(u,v)$ 的答案小于等于 $x$ 等价于由所有边权小于等于 $x$ 的边组成的子图中，$u,v$ 边双联通。

套用 [P2542 [AHOI2005] 航线规划](https://www.luogu.com.cn/problem/P2542) 的做法，在合并边双时采用重构树状物，将答案挂在 LCA 上。

复杂度 $O(m\log m+n\log n+q)$。代码出乎意料地不是很长。

::::success[Code]
```cpp
#include<bits/stdc++.h>
using namespace std;
typedef long long ll;
typedef unsigned long long ull;
namespace IO {
	constexpr int bufsize = 230005;
	char buf[bufsize], *f1, *f2;
	char gtchar() {return f1 == f2 && (f2 = buf + fread(f1 = buf, 1, bufsize, stdin)) == buf? EOF: *f1++;}
	template<typename T> void read(T &ret)
	{
		int f = ret = 0;
		char ch = gtchar();
		while(!isdigit(ch)) f = ch == '-', ch = gtchar();
		while(isdigit(ch)) ret = (ret << 3) + (ret << 1) + (ch ^ 48), ch = gtchar();
		if(f) ret = -ret;
	}
	template<typename T, typename ...t> void read(T &a, t &...b) {read(a), read(b...);}
}using IO::read;
template<typename t, typename T = t> void chmax(t &a, const T &b) {if(a < b) a = b;}
template<typename t, typename T = t> void chmin(t &a, const T &b) {if(a > b) a = b;}
constexpr int maxn = 1005, maxm = 1e6 + 5;
int cnt, n, m, q, f[maxn << 1], val[maxn << 1], st[11][maxn << 1], dfn[maxn << 1];
vector<int> g[maxn << 1];
array<int, 3> e[maxm];
int find(int x) {return x == f[x]? x: f[x] = find(f[x]);}
namespace LCT {
	struct node {
		int ch[2], f, t;
	} s[maxn << 1];
	#define ch(k, m) s[k].ch[m]
	#define f(k) s[k].f
	#define t(k) s[k].t
	int get(int x) {return x == find(ch(find(f(x)), 1));}
	bool isroot(int k) {return k != find(ch(find(f(k)), get(k)));}
	void rotate(int k)
	{
		int t = get(k), p = find(f(k)), pp = find(f(p));
		f(k) = pp;
		if(!isroot(p)) ch(pp, get(p)) = k;
		f(ch(p, t) = find(ch(k, t ^ 1))) = p;
		f(ch(k, t ^ 1) = p) = k;
	}
	void addtag(int k) {if(k) swap(ch(k, 0), ch(k, 1)), t(k) ^= 1;}
	void pushdown(int k) {if(t(k)) addtag(find(ch(k, 0))), addtag(find(ch(k, 1))), t(k) = 0;}
	void update(int k)
	{
		if(!isroot(k)) update(find(f(k)));
		pushdown(k);
	}
	void splay(int k)
	{
		update(k);
		while(!isroot(k))
		{
			int p = find(f(k));
			if(!isroot(p)) rotate(get(k) == get(p)? p: k);
			rotate(k);
		}
	}
	void access(int k)
	{
		for(int i = k, pre = 0; i; i = find(f(pre = i)))
			splay(i), ch(i, 1) = pre;
	}
	void makeroot(int k) {access(k), splay(k), addtag(k);}
	void flatten(int k, vector<int> &p)
	{
		if(!k) return;
		pushdown(k);
		flatten(find(ch(k, 0)), p);
		p.push_back(k);
		flatten(find(ch(k, 1)), p);
	}
	//
	void trylink(int a, int b, int c)
	{
		makeroot(a), access(b), splay(b);
		int tmp = b;
		while(ch(tmp, 0)) pushdown(tmp = find(ch(tmp, 0)));
		splay(tmp);
		if(tmp != a) f(a) = b;
		else
		{
			vector<int> p; flatten(tmp, p);
			++n, f[n] = n, val[n] = c;
			for(int i : p) f[i] = n, g[n].push_back(i);//, printf("%d %d %d\n", n, i, c);
		}
	}
}
void dfs(int k, int pre)
{
	st[0][dfn[k] = ++cnt] = pre;
	for(int i : g[k]) dfs(i, k);
}
int choose(int a, int b) {return dfn[a] < dfn[b]? a: b;}
int lca(int a, int b)
{
	if(a == b) return a;
	if((a = dfn[a]) > (b = dfn[b])) swap(a, b);
	// printf("%d %d\n", a, b);
	int t = __lg(b - a++);
	return choose(st[t][a], st[t][b - (1 << t) + 1]);
}
int main()
{
	read(n, m);
	for(int i = 1; i <= n; i++) f[i] = i;
	for(int i = 1; i <= m; i++) read(e[i][1], e[i][2], e[i][0]);
	sort(e + 1, e + 1 + m);
	for(int i = 1; i <= m; i++)
	{
		int a = find(e[i][1]), b = find(e[i][2]);
		if(a == b) continue;
		LCT::trylink(a, b, e[i][0]);
	}
	for(int i = 1; i <= n; i++) if(f[i] == i) dfs(i, 0);
	for(int i = 1; i < 11; i++) for(int j = 2; j + (1 << i) - 1 <= n; j++)
		st[i][j] = choose(st[i - 1][j], st[i - 1][j + (1 << i - 1)]);
	read(q);
	val[0] = -1;
	for(int i = 1, u, v; i <= q; i++) read(u, v), printf("%d\n", val[lca(u, v)]);
	return 0;
}
```
::::
