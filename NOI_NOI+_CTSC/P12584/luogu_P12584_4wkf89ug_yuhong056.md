来一篇不是 Hash 的题解。

首先先考虑一个弱化的弱化版：
> 问题 1. 只有 $N−1$ 条旧路，给一条路加边权。
:::info[做法]
额这个真是太弱化了，显然当我们删掉 $(i, i + 1)$ 这条边时，所有 $u \in [1,i],v\in [i+1,n]$ 或反之的边都有 $1$ 的贡献，那么答案显然就是 $2 \times i \times (n - i)$。当 $i = \lfloor\frac{n}{2}\rfloor$ 取到最优。
:::

接下来加强一下这个问题：
> 问题 2. 只有 $N−1$ 条旧路，给两条路加边权。
:::info[做法]
容易发现这两条路贡献其实互不影响，因此上面的做法统计两遍即可。
:::
好的，那么接下来看有新路的情况。

我们先给旧路 $(i,i+1)$ 分个类：

- 如果他有两种方法从 $i$ 走到 $i + 1$（一种经过 $(i,i+1)$，一种经过新路），我们称之为“有用边”
- 如果他只有一种方法从 $i$ 走到 $i + 1$（必须经过 $(i,i+1)$），我们称之为“桥”
- 如果他有 $> 2$ 种方法从 $i$ 走到 $i + 1$（有多种方法走新路），我们称之为“无用边”

对其分类讨论一下：
:::info[桥]
容易发现，给桥加边权，最终的贡献任然是 $2 \times i \times (n - i)$，于是转为问题 2。
:::

:::info[无用边]
首先，听到这个名字，就知道“无用边”是无用的（废话）

为什么“无用边”无用？因为如果你想要产生贡献，必须要让两点之间必须经过一条收费边。

但是这时你只有 $2$ 条收费边，无法覆盖 $3$ 条从 $i$ 到 $i + 1$ 路径，他完全有办法不走你这两条收费边，因此给无用边加边权**无用**。
:::

:::info[有用边]
类似于“无用边”，但是可以同时堵住新边和当前边，贡献任然是 $2 \times i \times (n - i)$。
:::

好的接下来似乎讨论完了？交一发，[WA 了](https://www.luogu.com.cn/record/299878233)。

随便造几组样例玩一下，发现一种新的方式：

```
1 - 2 = 3 - 4 = 5 - 6
\_______(新路)______/
 \_____(新路2)_____/
```

这里，任何一条旧边都是无用边，按上面的讨论，答案为 $0$。

但是聪明的读者肯定会发现：上方的 `=` 为设置收费时，可以获得的贡献。

这里，$u \in {3,4},v \in {1,2,5,6}$ 或反之的边就都会造成贡献。

我们尝试将他刻画一下：
> 如果堵路 $(i,i+1)$ 和 $(j,j+1)$（$i < j$）
>
> 满足，$[i+1,j]$ 不走 $(i,i+1)$ 和 $(j,j+1)$ 无法走到外部时，
>
> 我们会得到 $2 \times (j - i) \times (N - j + 1)$ 的贡献。

这个条件很模糊“满足，$[i+1,j]$ 不走 $(i,i+1)$ 和 $(j,j+1)$ 无法走到外部时”，考虑刻画一下。

我们把他拆成两个条件：
> 条件一：$[j + 1,n]$ 不走 $(i,i+1)$ 和 $(j,j+1)$ 无法到 $[i+1,j]$。

和

> 条件二：$[1,i]$ 不走 $(i,i+1)$ 和 $(j,j+1)$ 无法到 $[i+1,j]$。

还是不好处理，考虑转换。

容易发现：如果 $[j + 1,n]$ 和 $[1,i]$ 有新边相连，其实完全不影响，因此我们只需要考虑：
> 条件一：$[j + 1,n]$ 没有新边直接连接到 $[i + 1,j]$。

和

> 条件二：$[1,i]$ 没有新边直接连接到 $[i + 1,j]$。

这个是好刻画的，考虑：

设 $L_i$ 为**包含** $(i,i+1)$ 的新路中最大的左端点，

设 $R_i$ 为**包含** $(i,i+1)$ 的新路中最小的右端点。

那么就转换为：
> 条件一：$R_j < i$

和

> 条件二：$L_i > j$

现在已经知道如何判合法了，那么如何找最大的贡献呢？

还是那个贡献式子：$2 \times (j - i) \times (N - j + 1)$，我们设 $x = j - i$，那么转为 $2 \times x \times (N - x)$，显然：

当 $|x - \frac{n}{2}|$ 最小时，贡献最大。

接下来我们看看如何实现：
:::info[如何给旧路 $(i,i+1)$ 分个类]
可以发现：对于一条新路 $(a, b)$，对于所有 $a \le i < b$ 的边 $(i, i + 1)$，都多了一种方式来从 $[1, i]$ 走到 $[i + 1, n]$。

这相当于区间加。

显然，~~线段树~~ 离线一下，转成差分就做完了。
:::

:::info[如何维护“桥”的贡献]
显然，我们要取两个桥贡献的最大值，你直接维护一个最大值和次大值即可。
:::

:::info[如何求 $L_i$ 和 $R_i$]
从左往右扫，看看如何找到所有满足跨过当前边 $(i,i+1)$ 的新边 $(a,b)$，显然这要满足：

$$a \le i < b$$

这个是好用堆维护的。
:::

:::info[如何在所有满足条件的 $(i,j)$ 中找最大贡献]
首先我们先看看对于当前 $i$，如何维护所有满足 $L_j < i$ 的 $j$。

容易发现 $L_j < i$ 对于 $i$ 满足单调性，对于每次 `i++`，把所有满足 $L_j = i - 1$ 的 $j$ 加入即可。

接下来看如何找最大贡献。

前面提到：当 $|x - \frac{n}{2}|$ 最小时，贡献最大。

拆开：当 $|(j - i) - \frac{n}{2}|$ 最小时，贡献最大。

转成几何意义：当 $j - i$ 与 $\frac{n}{2}$ 最接近时，贡献最大。

即：当 $j$ 与 $\frac{n}{2} + i$ 最接近时，贡献最大。

所以对于前面满足的 $j$，直接用权值线段树或平衡树找与 $\frac{n}{2} + i$ 最接近的即可。

同时因为 $L_i$ 的限制，找的实际上是与 $\min(\frac{n}{2} + i, L_i - 1)$ 最接近的。

找到 $j$ 之后，不要忘了判断 $j < L_i$。
:::

---

:::success[代码]
```cpp
#include<bits/stdc++.h>

using namespace std;
using ll = long long;

const int MAXN = 5e5 + 55;

int d[MAXN];
int L[MAXN], R[MAXN];
vector<int>det[MAXN];

int M;

bool cmp(const pair<int, int> &a, const pair<int, int> &b) {
	return a.first < b.first;
}

long long findEdges(int N, std::vector<int> A, std::vector<int> B) {
	M = A.size();
	vector<pair<int, int> >Edge;
	for(int i = 0; i < M; i++) {
		Edge.push_back({min(A[i], B[i]), max(A[i], B[i])});
		d[min(A[i], B[i])]++;
		d[max(A[i], B[i])]--;
	}
	sort(Edge.begin(), Edge.end(), cmp);
	priority_queue<pair<int, int> >pq1;
	priority_queue<int, vector<int>, greater<int>> pq2;
	for(int i = 1, j = 0; i <= N; i++) {
		for(; j < M && Edge[j].first <= i; j++)pq1.push(Edge[j]), pq2.push(Edge[j].second);
		while(pq1.size() && pq1.top().second <= i)pq1.pop();
		while(pq2.size() && pq2.top() <= i)pq2.pop();
		if(pq1.size())L[i] = pq1.top().first - 1;
		if(pq2.size())R[i] = pq2.top();
		det[L[i] + 1].push_back(i);
	}
	for(int i = 1; i < N; i++) {
		d[i] += d[i - 1];
	}
	ll mx1 = 0, mx2 = 0;
	ll ans = 0;
	for(int i = 1; i < N; i++) {
		if(d[i] == 0) {
			if(2LL * i * (N - i) > mx1) {
				mx2 = mx1;
				mx1 = 2LL * i * (N - i);
			} else {
				mx2 = max(mx2, 2LL * i * (N - i));
			}
		}
		if(d[i] == 1) {
			ans = max(ans, 2LL * i * (N - i));
		}
	}
	set<int>all_r;
	for(int l = 1; l <= N; l++) {
		for(int id : det[l]) {
			all_r.insert(id);
		}
		int best = l + N / 2;
		{
			auto it = all_r.lower_bound(best);
			if(it != all_r.end()) {
				int r = *it;
				if(l < r && r < R[l])ans = max(ans, 2LL * (r - l) * (N - (r - l)));
			}
		}
		{
			auto it = all_r.upper_bound(min(best, R[l] - 1));
			if(it != all_r.begin()) {
				int r = *prev(it);
				if(l < r)ans = max(ans, 2LL * (r - l) * (N - (r - l)));
			}
		}
	}
	ans = max(ans, mx1 + mx2);
	return ans;
}
```
:::
