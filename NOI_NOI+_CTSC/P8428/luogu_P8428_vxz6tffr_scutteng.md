给出一个十分麻烦的神秘做法，不是很推荐大家用这个做法，就当是多看一个思路吧。~~因为是考场上乱想的，所以十分诡异，反正能过就行。~~

树上求最值，考场上~~一眼~~就觉得是树上 DP，于是开始思考，发现一个性质：以 $i$ 为根的子树中的所有牧羊人至少看管了子树中除离 $i$ 最近点的羊以外的所有羊，因为在子树外的牧羊人最多也只能看管到 $i$ 的子树中离 $i$ 最近的羊。因此设计第一个状态：$f[i][0]$ 指在以 $i$ 为根的子树中放置至少多少个牧羊人能够看管住整个子树中除最靠近 $i$ 的羊。

由于要求出答案，再设计一个状态：$f[i][1]$ 指在以 $i$ 为根的子树中放置至少多少个牧羊人能够看管住整个子树中的羊。

考虑如何转移，发现对于一个子树 $u$，其各个儿子子树 $v_i$ 和离子树 $u$ 最近的点（可能在子树外）之间可以互相帮助看管，且只能帮助那些与 $u$ 距离最近的羊。为了处理这种互相帮助的情况，再设计第三个状态：$f[i][2]$ 指在以 $i$ 为根的子树中至少放置多少个牧羊人才能看管住子树中所有的羊和子树外离 $i$ 最近的所有羊。至于构造，就每次转移完记录一下是从哪里转移过来的，最后遍历一遍输出即可，整体复杂度 $O(n)$，~~虽然也很麻烦就是了~~。

这里给出代码：
```cpp
#include<bits/stdc++.h>
using namespace std;
const int N=500050, inf=1e9;
int n, m, i, j, k, x, y, r[N], l=1, v[N], f[N][3], h[N][3], ans[N];
struct B{
	int l, r, q, s, to[3];
} d[N*2];
void cun(int a, int b) {
	d[++l].l = a, d[l].r = b, d[l].q = r[a], r[a] = l;
}
int init1(int k, int last) {
	int i, y, s=inf;
	for (i=r[k]; i; i=d[i].q) {
		y = d[i].r;
		if (y == last) continue;
		d[i].s = min(inf, init1(y, k)+1);
		if (v[y]) d[i].s = 1;
		s = min(s, d[i].s);
	}
	return s;
}
void init2(int k, int last) {
	int i, y, s=inf, s2=inf;
	for (i=r[k]; i; i=d[i].q) {
		if (d[i].s < s) s2 = s, s = d[i].s;
		else if (d[i].s < s2) s2 = d[i].s;
	}
	if (v[k]) s = s2 = 0;
	for (i=r[k]; i; i=d[i].q) {
		y = d[i].r;
		if (y == last) continue;
		if (d[i].s == s) d[i^1].s = min(inf, s2+1);
		else d[i^1].s = min(inf, s+1);
		init2(y, k);
	}
}
void dfs(int k, int last) {
	int i, y, mlen=inf, s = 1, w = 0, p = 0;
	//0:只处理所有儿子子树中除了最靠近目前节点的羊。
	//1:只处理所有儿子子树中的羊
	//2:处理所有儿子子树中的羊和祖先方向最靠近自己的羊（若最靠近该节点的羊没有祖先方向的则该种类无效） 
	if (v[k]) mlen = 0;
	for (i=r[k]; i; i=d[i].q) mlen = min(mlen, d[i].s);
	for (i=r[k]; i; i=d[i].q) {
		y = d[i].r;
		if (y == last) continue;
		dfs(y, k);
	}
	for (i=r[k]; i; i=d[i].q) {
		y = d[i].r;
		if (y == last || d[i].s == inf) continue;
		if (d[i].s == mlen) f[k][0] += f[y][0], f[k][1] += f[y][0], p += f[y][1]-f[y][0];
		else {
			if (f[y][2] == f[y][1] && s) s = 0, w = i;
			f[k][0] += f[y][1], f[k][1] += f[y][1], d[i].to[0] = d[i].to[1] = d[i].to[2] = 1;
		}
	}
	for (i=r[k]; i; i=d[i].q) {
		if (d[i].r == last) {
			if (d[i].s == mlen) f[k][2] = f[k][1]+s, h[k][2] = s;
			else f[k][2] = -1;
		}
	}
	if (!mlen) {
		if (!s) d[w].to[1] = 2;
		else h[k][1] = 1;
		f[k][1] += s;
	}
	else if (p) {
		for (i=r[k]; i; i=d[i].q) {
			if (d[i].s == mlen && d[i].s != inf && d[i].r != last) {
				if (!s) d[w].to[1] = 2;
				else h[k][1] = 1;
				f[k][1] += s;
				break;
			}
		}
	}
	else {
		for (i=r[k]; i; i=d[i].q) {
			if (y == last || d[i].s == inf || d[i].s != mlen) continue;
			d[i].to[1] = 1;
		}
	}
}
void out(int k, int last, int s) {
	int i, y;
	if (h[k][s]) ans[++ans[0]] = k;
	for (i=r[k]; i; i=d[i].q) {
		y = d[i].r;
		if (y == last) continue;
		out(y, k, d[i].to[s]);
	}
}
int main() {
	freopen("pastiri.in", "r", stdin);
	freopen("pastiri.out", "w", stdout);
	scanf("%d%d", &n, &m);
	for (i=1; i<n; i++) scanf("%d%d", &x, &y), cun(x, y), cun(y, x);
	for (i=1; i<=m; i++) scanf("%d", &k), v[k] = 1;
	init1(1, 0), init2(1, 0);
	dfs(1, 0);
	printf("%d\n", f[1][1]);
	out(1, 0, 1);
	for (i=1; i<=ans[0]; i++) printf("%d ", ans[i]);
	return 0;
}

```
