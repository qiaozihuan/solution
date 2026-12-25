# 异或运算题解

### 题目大意

给出两个序列 $a$ 和 $b$，有 $T$ 个询问 $l_1,r_1,l_2,r_2$，求出
$$
a_i\oplus b_j~|~ i\in[l_1,r_1],j\in[l_2,r_2]
$$
的第 $k$ **大**值。

### 标签

Trie、可持久化数据结构

整体二分、树状数组

### 算法一

看到数据范围的 $T\leqslant 500$，$n\leqslant 1000$，$m\leqslant 3\times 10^5$。   考虑对于每个询问，枚举 $i$，快速处理 $j$。

思考对于 $j$ 没有 $[l_2,r_2]$ 的限制时该怎么做。若只有一个 $i$，那么就可以给 $b$ 建立一棵 01Trie，并维护子树大小（子树内有多少个数）。从高到低枚举每一位，类似平衡树（01Trie———最好写的平衡树）上二分第 $k$ 大，看看取 $1$ 够不够，若不够就 $k$ 减一下并取 $0$.

思考如何推广这个算法到 $i\in[l_1,r_1]$ 的情况。我们不能分开处理——因为答案的取值是一定的，并且 $i$ 之间互相影响。但是每个节点对应的路径是不一样的。引入*多树二分* 科技，对于每个 $i$，设 $i$ 当前在树上的节点是 $u_i$，若这一位取 $1$，就走与 $a_i$ 这一位不同的边，否则走相同的边。

```c++
for (int j=30; j >= 0; j--)
{
    int s = 0;
    for (int x=l1; x <= r1; x++) s += size[trie[u[x]][a[x]>>j&1]];
    if (s >= k)
    {
        for (int x=l1; x <= r1; x++) u[x] = trie[u[x]][a[x]>>j&1];
    }
    else 
    {
        ans[q[i].id] |= 1<<j;
        k -= s;
        for (int x=l1; x <= r1; x++) u[x] = trie[u[x]][(a[x]>>j&1)^1];
    }
}
```

为什么可以这样做？当 $u_i=0$ 时，就表示 $i$ 对答案已经不可能有贡献了（因为答案前多少位已经确定了，而 $a_i$ 满足不了前多少位）。而当 $u_i\ne 0$ 时，我们把所有 $u_i$ 的子树大小加起来，这样就能得到每个 $a_i\oplus b_j$ 的这一位为 $0$ 的 $j$ 的数量。加起来就是总的数量。

虽然但是这道题是区间查询啊！

当我们一筹莫展时，思考一下我们有什么优势。首先这道题不强制在线，其次这道题静态。

那么我们就可以上莫队了。

$O(m\sqrt m\log m)$ 的优美算法，$50$ 分。

### 算法二

> 没打，欢迎批评指正。打了的评论一下。

考虑优化二分。

怎么优化二分呢？整体二分。

设当前二分第 $d$ 位。对于一些询问，我们要查询出有多少个 $i\in[l_1,r_1]$，$j\in[l_2,r_2]$ 满足 $a_i\oplus b_j$ 的第 $d$ 位为 $0$。   $i$ 这一位枚举，$j$ 这一维考虑用树来维护。

对于每个 $i$，开一个树状数组，维护区间内有多少个 $j$ 满足条件。这个需要空间优化：对于不可能的组合，不开这个点。

时间复杂度为 $O(nm\log^2m)$。

### 算法三

算法二很悬。

由整体二分区间第 $k$ 大我们想到了主席树。具体地，建立一棵可持久化 01Trie，区间查询就是两棵 Trie 减一下。时间复杂度为 $O(Tn\log m)$。

### 代码

算法一

```c++
#include <cstdio>
#include <cmath>
#include <algorithm>
#include <random>
using namespace std;
void fio(string file);
random_device seed_;
mt19937 myrand(seed_());
int rand(int x, int y);

const int N = 1005, M = 3e5+5, Tt = 505, Tr = 5.2e6+4;
int a[N], b[M], trie[Tr][2], size[Tr], cnt[Tr], fa[Tr], blo[M], u[N], ans[Tt];
struct Que
{
	int l1, r1, l2, r2, k, id;
	bool operator <(Que b)
	{
		if (blo[l2] != blo[b.l2]) return blo[l2] < blo[b.l2];
		if (blo[l2]&1) return r2 < b.r2;
		else return r2 > b.r2;
	}
} q[Tt];
int num;

void qsort(int l, int r)
{
	Que key = q[rand(l,r)];
	int i = l, j = r;
	while (i <= j)
	{
		while (q[i] < key) i++;
		while (key < q[j]) j--;
		if (i <= j)
		{
			swap(q[i],q[j]);
			i++, j--;
		}
	}
	if (l < j) qsort(l,j);
	if (i < r) qsort(i,r);
}

void pushup(int x)
{
	size[x] = size[trie[x][0]]+size[trie[x][1]]+cnt[x];
}

void add(int x)
{
	int u = 1, fat = 0;
	for (int i=30; i >= 0; i--)
	{
		fat = u;
		if (trie[u][b[x]>>i&1] == 0) trie[u][b[x]>>i&1] = ++num;
		u = trie[u][b[x]>>i&1];
		fa[u] = fat;
	}
	cnt[u]++;
	while (u) pushup(u), u = fa[u];
}

void del(int x)
{
	int u = 1, fat = 0;
	for (int i=30; i >= 0; i--) u = trie[u][b[x]>>i&1];
	cnt[u]--;
	while (u) pushup(u), u = fa[u];
}

int main()
{
	int n, m;
	scanf("%d %d",&n,&m);
	int len = sqrt(m);
	for (int i=1; i <= n; i++) scanf("%d",&a[i]);
	for (int i=1; i <= m; i++) scanf("%d",&b[i]);
	int T;
	scanf("%d",&T);
	for (int i=1; i <= T; i++)
	{
		scanf("%d %d %d %d %d",&q[i].l1,&q[i].r1,&q[i].l2,&q[i].r2,&q[i].k);
		q[i].id = i;
	}
	for (int i=1; i <= m; i++) blo[i] = (i-1)/len+1;
	qsort(1,T);
	int l = 1, r = 0;
	num = 1;
	for (int i=1; i <= T; i++)
	{
		int l1 = q[i].l1, r1 = q[i].r1, l2 = q[i].l2, r2 = q[i].r2, k = q[i].k;
		while (r < r2) add(++r);
		while (r > r2) del(r--);
		while (l < l2) del(l++);
		while (l > l2) add(--l);
		k = (r1-l1+1)*(r2-l2+1)-k+1;
		for (int x=l1; x <= r1; x++) u[x] = 1;
		ans[q[i].id] = 0;
		for (int j=30; j >= 0; j--)
		{
			int s = 0;
			for (int x=l1; x <= r1; x++) s += size[trie[u[x]][a[x]>>j&1]];
			if (s >= k)
			{
				for (int x=l1; x <= r1; x++) u[x] = trie[u[x]][a[x]>>j&1];
			}
			else 
			{
				ans[q[i].id] |= 1<<j;
				k -= s;
				for (int x=l1; x <= r1; x++) u[x] = trie[u[x]][(a[x]>>j&1)^1];
			}
		}
	}
	for (int i=1; i <= T; i++) printf("%d\n",ans[i]);
	return 0;
}

int rand(int x, int y)
{
	return myrand()%(y-x+1)+x;
}

void fio(string file)
{
	freopen((file+".in").c_str(),"r",stdin);
	freopen((file+".out").c_str(),"w",stdout);
}
```

算法三

```c++
#include <cstdio>
#include <string>
using namespace std;
void fio(string file);

const int N = 1005, M = 3e5+5, Tr = 1.8e7+5;
int a[N], b[M], trie[Tr][2], size[Tr], cnt[Tr], fa[Tr], u[N], v[N], rt[M];
int num;

void pushup(int x)
{
	size[x] = size[trie[x][0]]+size[trie[x][1]]+cnt[x];
}

void add(int j, int x)
{
	int i = ++num;
	rt[x] = i;
	for (int k=30; k >= 0; k--)
	{
		int ch = b[x]>>k&1;
		trie[i][ch^1] = trie[j][ch^1];
		if (!trie[i][ch])
		{
			trie[i][ch] = ++num;
			fa[num] = i;
		}
		i = trie[i][ch], j = trie[j][ch];
		cnt[i] += cnt[j];
	}
	cnt[i]++;
	while (i)
	{
		pushup(i);
		i = fa[i];
	}
}

int main()
{
	int n, m;
//	fio("xor");
	scanf("%d %d",&n,&m);
	for (int i=1; i <= n; i++) scanf("%d",&a[i]);
	for (int i=1; i <= m; i++)
	{
		scanf("%d",&b[i]);
		add(rt[i-1],i);
	}
	int T;
	scanf("%d",&T);
	while (T--)
	{
		int l1, r1, l2, r2, k;
		scanf("%d %d %d %d %d",&l1,&r1,&l2,&r2,&k);
		k = (r1-l1+1)*(r2-l2+1)-k+1;
		for (int i=l1; i <= r1; i++) u[i] = rt[r2], v[i] = rt[l2-1];
		int ans = 0;
		for (int i=30; i >= 0; i--)
		{
			int s = 0;
			for (int j=l1; j <= r1; j++)
			{
				int ch = a[j]>>i&1;
				s += size[trie[u[j]][ch]]-size[trie[v[j]][ch]];
			}
			if (s >= k)
			{
				for (int j=l1; j <= r1; j++)
				{
					int ch = a[j]>>i&1;
					u[j] = trie[u[j]][ch], v[j] = trie[v[j]][ch];
				}
			}
			else 
			{
				ans |= 1<<i;
				k -= s;
				for (int j=l1; j <= r1; j++)
				{
					int ch = (a[j]>>i&1)^1;
					u[j] = trie[u[j]][ch], v[j] = trie[v[j]][ch];
				}
			}
		}
		printf("%d\n",ans);
	}
	return 0;
}

void fio(string file)
{
	freopen((file+".in").c_str(),"r",stdin);
	freopen((file+".out").c_str(),"w",stdout);
}
```
