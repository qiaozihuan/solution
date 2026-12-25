# [题解：P11930 \[PA 2025\] 吃树叶 / Liście](https://www.luogu.com.cn/problem/P11930)

本蒟蒻写的第一道紫的数据结构，写篇题解记录一下。

**请注意本题特殊的时空限制。**

---

### 题目描述

小恐龙会吃 $n$ 天的树叶，在第 $i$ 天，他会吃掉编号为 $[1,a_i]$ 的树的 $v_i$ 片叶子。（初始 $v_i = 0$）

有 $m + z$ 次修改和查询。

第 $j$ 次修改：使 $[v_1,v_{p_j}]$ 增加 $w_j$。

第 $j$ 次查询：求 $\sum_{i = 1}^{p_j} v_i \times check_i$。（这里用 $check_i$ 表示 $a_i$ 是否大于等于 $d_j$，若是 $check_i = 1$，否则 $check_i = 0$。

修改会影响所有后面的查询，但是每个查询之间是独立的。

---

### 解题思路

由于需要进行区间加与区间求和操作，考虑分块。

预处理阶段，我们可以先将每一块内部进行排序，方便后面查询。

##### 修改操作

我们可以用一个没有排序过的数组进行区间加，对于整块，用一个懒标记数组存区间加的值；对于散块，下放懒标记后暴力修改，同时重构整个块。

在暴力修改的同时，我们对于每一个块维护一个前缀和数组，方便后面进行查询。

##### 查询操作

对于散块，下放懒标记后暴力查询即可。对于整块，可以用二分查找找到第一个大于等于 $d_j$ 的数，并通过前缀和数组统计贡献。

此时的做法类似于 [P2801 教主的魔法](https://www.luogu.com.cn/problem/P2801)，时间复杂度 $O(n\sqrt{n} \log{\sqrt{n}})$，[发现会超时](https://www.luogu.com.cn/record/248538948)。

50 分代码：

```
#include<bits/stdc++.h>
#define ll long long
using namespace std;
const int N = 1e6 + 10;
int n, m, z, a[N], op, block, p, w, pos[N], ls[N], rs[N], cntb;
ll sum[1010][1010], v[N], tag[N];
int sz[N];
struct node {
	int name;
	ll va;
} b[N];
bool cmp(node x, node y) {return x.name < y.name;}
void sortblock(int x) {
	sort(b + ls[x], b + rs[x] + 1, cmp);
	for(int j = ls[x]; j <= rs[x]; j++)
		sum[x][j - ls[x] + 1] = sum[x][j - ls[x]] + b[j].va;
}
void change(int l, int r, int w) {
	if(tag[pos[l]]) {
		for(int i = ls[pos[l]]; i <= rs[pos[l]]; i++)
			v[i] += tag[pos[l]];
		tag[pos[l]] = 0;
	}
	for(int i = l; i <= r; i++)
		v[i] += w;
	for(int i = ls[pos[l]]; i <= rs[pos[l]]; i++) {
		b[i].name = a[i];
		b[i].va = v[i];
	}
	sortblock(pos[l]);
}
ll getans(int l, int r, int p) {
	if(tag[pos[l]]) {
		for(int i = ls[pos[l]]; i <= rs[pos[l]]; i++) {
			v[i] += tag[pos[l]];
			b[i].va += tag[pos[l]];
			sum[pos[l]][i - ls[pos[l]] + 1] += tag[pos[l]] * (i - ls[pos[l]] + 1);
		}
		tag[pos[l]] = 0;
	}
	ll ans = 0;
	for(int i = l; i <= r; i++)
		if(a[i] >= p)
			ans += v[i];
	return ans;
}
int lb(int x, int bl) {
	int l = 0, r = sz[bl] + 1;
	while(l + 1 < r) {
		int mid = l + r >> 1;
		if(b[mid + ls[bl] - 1].name < x)
			l = mid;
		else
			r = mid;
	}
	return r;
}
signed main() {
	ios::sync_with_stdio(0);
	cin.tie(0); cout.tie(0);
	cin >> n >> m >> z;
	block = sqrt(n);
	for(int i = 1; i <= n; i++)
		cin >> a[i];
	for(int i = 1; i <= n; i++) {
		pos[i] = (i - 1) / block + 1;
		if(pos[i] != pos[i - 1])
			ls[++cntb] = i;
		rs[cntb] = i;
	}
	for(int i = 1; i <= n; i++) {
		b[i].name = a[i];
		b[i].va = 0;
	}
	for(int i = 1; i <= cntb; i++) {
		sortblock(i);
		sz[i] = rs[i] - ls[i] + 1;
	}
	for(int i = 1; i <= m + z; i++) {
		cin >> op >> p >> w;
		if(op == 1) {
			if(pos[1] == pos[p])
				change(1, p, w);
			else {
				change(1, rs[pos[1]], w);
				change(ls[pos[p]], p, w);
				for(int j = pos[1] + 1; j < pos[p]; j++)
					tag[j] += w;
			}
		}
		else {
			if(pos[1] == pos[p])
				cout << getans(1, p, w) << '\n';
			else {
				ll ans = getans(1, rs[pos[1]], w) + getans(ls[pos[p]], p, w);
				for(int j = pos[1] + 1; j < pos[p]; j++) {
					int t = lb(w, j);
					ans += sum[j][sz[j]] - sum[j][t - 1] + tag[j] * (sz[j] - t + 1);
				}
				cout << ans << '\n';
			}
		}
	}
	return 0;
}
```

考虑优化掉 $\log{\sqrt{n}}$。

由于空间限制为 `3.81GB`，有十分充裕的空间，我们可以考虑将每一个块中每一个数的二分查找的结果预处理出来，这样在查询时就不需要进行二分，直接访问数组即可。

为了防止 MLE，我们可以将块长开大一些。

~~但还是会超时。~~

考虑去掉对散块修改后暴力重构整个块的操作。

我们可以将每一个数在块内的排名存起来，在修改时记录修改的点所在块内的排名，对于一个块跑一遍前缀和，就能消掉排序时的 $\sqrt{n} \log\sqrt{n}$。

于是就做完了。

### AC code

[AC 记录](https://www.luogu.com.cn/record/248684422)

```
#include<bits/stdc++.h>
#define ll long long
using namespace std;
const int N = 1e6 + 10;
const int block = 2500;
int n, m, z, op, a[N], p, w, pos[N], ls[N / block + 10], rs[N / block + 10], cntb, ma[N / block + 10], rk[N];
int rf[N / block + 10][N];
ll sum[N / block + 10][block + 10], v[N], tag[N / block + 10];
int sz[N / block + 10];
struct node {
	int name;
	ll va;
} b[N], x[N];
bool cmp(node x, node y) {return x.name < y.name;}
ll vis[block + 10];
void change(int l, int r, int w) {
	if(tag[pos[l]]) {
		for(int i = ls[pos[l]]; i <= rs[pos[l]]; i++) {
			v[i] += tag[pos[l]];
			sum[pos[l]][i - ls[pos[l]] + 1] += tag[pos[l]] * (i - ls[pos[l]] + 1);
		}
		tag[pos[l]] = 0;
	}
	for(int i = 1; i <= sz[pos[l]]; i++)
		vis[i] = 0;
	for(int i = l; i <= r; i++) {
		v[i] += w;
		vis[rk[i]] += w;
	}
	ll h = 0;
	for(int i = ls[pos[l]]; i <= rs[pos[l]]; i++) {
		h += vis[i - ls[pos[l]] + 1];
		sum[pos[l]][i - ls[pos[l]] + 1] += h;
	}
}
ll getans(int l, int r, int p) {
	if(tag[pos[l]]) {
		for(int i = ls[pos[l]]; i <= rs[pos[l]]; i++) {
			v[i] += tag[pos[l]];
			b[i].va += tag[pos[l]];
			sum[pos[l]][i - ls[pos[l]] + 1] += tag[pos[l]] * (i - ls[pos[l]] + 1);
		}
		tag[pos[l]] = 0;
	}
	ll ans = 0;
	for(int i = l; i <= r; i++)
		if(a[i] >= p)
			ans += v[i];
	return ans;
}
ll input() {
	int f = 1, res = 0;
	char ch = getchar();
	while(!isdigit(ch)) {
		if(ch == '-')
			f = -1;
		ch = getchar();
	}
	while(isdigit(ch)) {
		res = res * 10 + (ch - '0');
		ch = getchar();
	}
	return res * f;
}
void output(ll x) {
	if(x < 0) {
		putchar('-');
		x = -x;
	}
	if(x > 9) output(x / 10);
	putchar(char(x % 10 + '0'));
}
signed main() {
	n = input(); m = input(); z = input();
	for(int i = 1; i <= n; i++)
		a[i] = input();
	for(int i = 1; i <= n; i++) {
		pos[i] = (i - 1) / block + 1;
		if(pos[i] != pos[i - 1])
			ls[++cntb] = i;
		rs[cntb] = i;
	}
	for(int i = 1; i <= n; i++) {
		b[i].name = a[i];
		x[i].name = a[i]; x[i].va = i;
		ma[pos[i]] = max(ma[pos[i]], b[i].name);
		b[i].va = 0;
	}
	for(int i = 1; i <= cntb; i++) {
		sort(b + ls[i], b + rs[i] + 1, cmp);
		sort(x + ls[i], x + rs[i] + 1, cmp);
		for(int j = ls[i]; j <= rs[i]; j++)
			rk[x[j].va] = j - ls[i] + 1;
		sz[i] = rs[i] - ls[i] + 1;
	}
	for(int i = 1; i <= cntb; i++) {
		int t = 1;
		rf[i][0] = 1;
		for(int j = 1; j <= ma[i] + 1; j++) {
			while(t <= sz[i] && b[t + ls[i] - 1].name < j) t++;
			rf[i][j] = t;
		}
	}
	for(int i = 1; i <= m + z; i++) {
		op = input(); p = input(); w = input();
		if(op == 1) {
			if(pos[1] == pos[p])
				change(1, p, w);
			else {
				change(ls[pos[p]], p, w);
				for(int j = pos[1]; j < pos[p]; j++)
					tag[j] += w;
			}
		}
		else {
			if(pos[1] == pos[p])
				output(getans(1, p, w)), puts("");
			else {
				ll ans = getans(ls[pos[p]], p, w);
				for(int j = pos[1]; j < pos[p]; j++) {
					int t = rf[j][min(ma[j] + 1, w)];
					ans += sum[j][sz[j]] - sum[j][t - 1] + tag[j] * (sz[j] - t + 1);
				}
				output(ans); puts("");
			}
		}
	}
	return 0;
}
```
