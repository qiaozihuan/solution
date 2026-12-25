## $\texttt{1. Meaning}$

[传送门](https://www.luogu.com.cn/problem/P7883)

给定平面上的 $n$ 个点，求最近的点对（的距离）。

## $\texttt{2. Key Ideas}$

朴素做法：$O(n^2)$

双重循环枚举点对，更新答案。

$n_{max}=4×10^5$，会 $\texttt{TLE}$。

由于是点对之间的问题，考虑使用分治法，类似于归并排序过程。

而对于分治法，我们需要将大问题转化为多个子问题，自然需要将点集 $E$ 分为两个点集 $E_1$ 和 $E_2$。先用 $x$ 从小到大排序，取中间点 $P_{mid=(l+r)/2}$，用直线 $x=X_{P_{mid}}$ 分割两个点集。

如图。

（图 $1$）
![](https://cdn.luogu.com.cn/upload/image_hosting/pq996pvf.png)

$ans_{\{E\}}=min{\{ans_{\{E_1\}},ans_{\{E_2\}},dis(x,y)_{∀x∈\{E_1\},∀y∈\{E_2\}}\}}$


$ans_{\{E\}}$ 表示 $\{E\}$ 点集内部的最近点对。

由于答案取的是 $min$，所以可以进行一个优化，如下：

全局变量 $ans$ 记录当前最近点对，初值是 $9×10^{18}$；对于 $ans=x$，若 $y>x$，则一定存在至少一对点对比 $y$ 距离更近，则 $y$ 一定不是答案。

建立临时集合 $E_t$，对于当前操作区域（$[lpos,rpos]$）中的 $P_{i}$，若 $|X_{P_{mid}} - X_{P_i}|>ans$，则不加入集合。后续操作只在该集合中进行，因为只有这个集合是有意义的。

如图，假设 $ans=2$，则图中所标的黄色点是有意义的。

（图 $2$）
![](https://cdn.luogu.com.cn/upload/image_hosting/0bb646fn.png)

但是仍然不能优化太多，如图，存在像下图一样几乎没有优化的例子。

（图 $3$）
![](https://cdn.luogu.com.cn/upload/image_hosting/exb4p6qu.png)

此时我们只做了 $x$ 维度上的优化，我们可以推广到 $y$ 维度上。

我们以 $y=Y_{P_{i}}$ 为上边界，$y=Y_{P_{i}}-ans$ 为下边界，两条圈定 $E_t$ 的分界线（图 $3$ 中 $Z$ 与 $A_1$）为左右边界，做一个 $ans×2ans$ 的长方形。

而 $P_{i}$ 的最近点对一定在该长方形内。

如图，以图 $1$ 中 $D$ 点为例，做长方形。有一一点已标紫

（图 $4$）
![](https://cdn.luogu.com.cn/upload/image_hosting/uc7d4yv0.png)

考虑长方形内点的个数，经验算，任意两点距离都 $\geq ans$ 的点的个数，最多 $6$ 个，所以复杂度基本降到常数级。

这就是最关键的优化。有一点：为了遍历到第一个不合法就停止，需要对 $y$ 排序。

朴素 $sort$ 它，总复杂度 $O(n \log n^2)$，可能会被卡。

#### $\texttt{P.S.}$ 分治共 $\log n$ 层，排序占一个 $\log n$，所以是 $\log n^2$。

利用归并排序的本身特点，进行归并操作。一共 $O(n)$。最终复杂度 $O(n \log n)$，全局再排序一下 $x$：

#### 最终定格在 $O(n \log n)$。

## $\texttt{3. AC Code}$

```cpp
#include<bits/stdc++.h>
using namespace std;
#define int long long

int n, ans = 9e18;
struct Node 
{ 
	int x, y;
	friend bool operator < (const Node &a, const Node &b)
	{ return a.y < b.y; }
};
Node p[1000010], b[1000010];

bool cmpx(Node a, Node b)
{ return a.x < b.x; }

bool cmpy(Node a, Node b)
{ return a.y < b.y; }

int dis(int x1, int x2, int y1, int y2)
{ return (x1 - x2) * (x1 - x2) + (y1 - y2) * (y1 - y2); }

void merge(int lpos, int rpos)
{
	int l = lpos, r = (lpos + rpos) / 2 + 1;
	for (int i = lpos; i <= rpos; i++)
	{
		b[i] = {0, 9000000000000000000};
		if (l <= (lpos + rpos) / 2) b[i] = min(b[i], p[l]);
		if (r <= rpos) b[i] = min(b[i], p[r]);
		if (l <= (lpos + rpos) / 2 && !(b[i] < p[l]) && !(p[l] < b[i])) l++;
		else r++;
	}
	for (int i = lpos; i <= rpos; i++) p[i] = b[i];
}

void dfs(int lpos, int rpos)
{
	if (lpos >= rpos) return;
	int mid = (lpos + rpos) / 2;
	int t = p[mid].x;
	dfs(lpos, mid);
	dfs(mid + 1, rpos);
	merge(lpos, rpos);
	int sz = 0;
	for (int i = lpos; i <= rpos; i++)
		if ((p[i].x - t) * (p[i].x - t) < ans)
			b[++sz] = p[i];
	for (int i = 1; i <= sz; i++)
		for (int j = i + 1; j <= sz; j++)
		{
			if ((b[j].y - b[i].y) * (b[j].y - b[i].y) > ans) break;
			ans = min(ans, dis(b[i].x, b[j].x, b[i].y, b[j].y));
		}
}

signed main()
{
	cin >> n;
	for (int i = 1; i <= n; i++) cin >> p[i].x >> p[i].y;
	sort(p + 1, p + n + 1, cmpx);
	dfs(1, n);
	printf("%lld\n", ans);
	return 0;
}
```

---

**[GeoGebra](https://www.geogebra.org/classic)** 做图、**[洛谷图床](https://www.luogu.com.cn/image)**
