场切了这个题，感觉很帅，于是写了这篇题解。

首先考虑如果确定了选哪些，Elsie 会选择哪些题目改变答案。这是一个经典的贪心。假设我们一开始一个题目都不改，那么有 $\sum a_i$ 的代价。如果选择修改一个题目，相当于把当前代价减去 $a_i+b_i$，这代表 Elsie 必定会选择 $a_i+b_i$ 前 $k$ 大的位置反转。

我们考虑将序列按照 $a_i+b_i$ 排序，那么我们选出的一个子序列中，必定是前 $k$ 个被 Elsie 反转。如果记 $ps$ 表示选的点的位置的集合，最终获得的代价就是 $\sum \limits _{i=k+1}^{|ps|}a_{ps_i}-\sum \limits _{i=1}^k b_{ps_{i}}$。由于 $a$ 全部为正，所以多选一定不劣。这意味着 $ps_k$ 后的全部的问题我们都会选择回答。

于是题目被转化成如下问题：记 $suf_i$ 表示 $i$ 后缀 $a$ 的和，$pre_{i,j}$ 表示 $b$ 的 $i$ 前缀中，前 $j$ 小值的和，求 $\max \limits _{i=k}^n pre_{i,k}+suf_{i+1}$。

暴力做法是 $O(nq\log n)$ 的，可以通过前两档。想要获得满分我们还需要继续优化。

我们有如下结论：$\forall i\le n,j<k\le n,j$ 前缀中的第 $i$ 小值 $\ge k$ 前缀中的第 $i$ 小值。证明显然。转化到 $pre$ 数组上，可以发现如下结论：$\forall i\le n,j<k\le n,pre_{j,i}-pre_{j,i-1}\ge pre_{k,i}-pre_{k,i-1}$。这个结论具体用处下面会提到。

我们想要优化这个东西，容易想到，如果 $k$ 的“决策点”（答案取到最大值的 $ps_k$，如果有多个，取最小的那个）单调，就很好做了。我们考虑反证法。如果存在 $i,j<k$，使得 $i$ 的决策点为 $k$，$i+1$ 的决策点为 $j$，那么有 
$$\left\{\begin{matrix}
suf_{j+1}-pre_{j,i}<suf_{k+1}-pre_{k,i} \\
suf_{j+1}-pre_{j,i+1}\ge suf_{k+1}-pre_{k,i+1}
\end{matrix}\right.$$

简单变形可以得到 $pre_{k,i+1}-pre_{k,i}>pre_{j,i+1}-pre_{j,i}$，由于 $j<k$，与上面的结论矛盾，所以不存在相邻两个决策点逆序，所以决策点单调。于是我们使用决策单调性分治优化这个东西，求 $pre$ 显然可以主席树完成。这样便可以预处理出所有答案，$O(1)$ 回答询问。时间复杂度 $O(n\log^2n)$。

代码如下：
```cpp
#include<bits/stdc++.h>
#define M 200005
#define int long long
using namespace std;
int a[M], b[M], n, q, suf[M], id[M], to[M], ans[M];
map<int, int> mp;
struct SGT{
	struct node{
		int cnt, sum, ls, rs;
	}tr[M << 5];
	int rt[M], tot;
	void Insert(int &p, int pr, int l, int r, int x, int k)
	{
		p = ++tot;
		tr[p] = tr[pr];
		tr[p].cnt++;
		tr[p].sum += k;
		if(l == r) return;
		int mid = (l + r) >> 1;
		if(x <= mid) Insert(tr[p].ls, tr[pr].ls, l, mid, x, k);
		else Insert(tr[p].rs, tr[pr].rs, mid + 1, r, x, k);
	}
	int query(int p, int l, int r, int cnt)
	{
		if(!cnt) return 0;
		if(l == r) return cnt * (tr[p].sum / tr[p].cnt);
		int mid = (l + r) >> 1;
		if(tr[tr[p].ls].cnt >= cnt) return query(tr[p].ls, l, mid, cnt);
		else return tr[tr[p].ls].sum + query(tr[p].rs, mid + 1, r, cnt - tr[tr[p].ls].cnt);
	}
	void init()
	{
		rt[0] = 1;
		tot = 1;
		for(int i = 1; i <= n; i++) Insert(rt[i], rt[i - 1], 1, n, to[id[i]], b[id[i]]);
	}
}sgt;
void calc(int l, int r, int lb, int rb)
{
	if(l > r || lb > rb) return;
	int mid = (l + r) >> 1, anss = -1e18, ps;
	for(int i = max(mid, lb); i <= rb; i++)
	{
		int num = suf[i + 1] - sgt.query(sgt.rt[i], 1, n, mid);
		if(num > anss) anss = num, ps = i;
	}
	ans[mid] = anss;
	calc(l, mid - 1, lb, ps);
	calc(mid + 1, r, ps, rb);
}
signed main()
{
	scanf("%lld%lld", &n, &q);
	int sum = 0;
	for(int i = 1; i <= n; i++) scanf("%lld%lld", &a[i], &b[i]), sum -= b[i], mp[b[i]];
	int tot = 0;
	for(auto &t : mp) t.second = ++tot;
	for(int i = 1; i <= n; i++) to[i] = mp[b[i]];
	for(int i = 1; i <= n; i++) id[i] = i;
	sort(id + 1, id + n + 1, [&](int x, int y){
		if(a[x] + b[x] != a[y] + b[y]) return a[x] + b[x] > a[y] + b[y];
		return b[x] < a[y];
	});
	for(int i = n; i >= 1; i--) suf[i] = suf[i + 1] + a[id[i]];
	sgt.init();
	calc(0, n - 1, 0, n);
	for(int i = 1; i <= q; i++)
	{
		int x;
		scanf("%lld", &x);
		if(x == n) printf("%lld\n", sum);
		else printf("%lld\n", ans[x]);
	}
	return 0;
}
```
