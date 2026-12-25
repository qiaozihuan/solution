### [题目传送门](https://www.luogu.com.cn/problem/P16680)

题意：给定 $v_1\sim v_n$，$m_1\sim m_n$ 和 $L$，你需要将其划分成任意段，记为 $k$ 段，设第 $i$ 段为 $[l_i,r_i]$，则需满足：

+ $\forall 1<i\leq k,m_{r_{i-1}}<m_{l_i}$
+ $\sum_{i=1}^k\Big(L-\sum_{j=l_i}^{r_i}v_j\Big)^2$ 最小。

输出这个最小值。

---

给一个比较无脑的时间复杂度较高的做法。

首先我们有一个朴素的线性 DP：令 $f_i$ 表示 $[1,i]$ 完成划分的最小值，令 $s$ 为 $v$ 的前缀和序列，转移时枚举一个 $1\leq j\leq i,m_{j-1}<m_j$ 使 $[j,i]$ 为划分的最后一段，可得

$$f_i=\min_{1\leq j\leq i,m_{j-1}<m_j}\Big(f_{j-1}+(s_i-s_{j-1}-L)^2\Big)$$

直接做时间复杂度是 $O(n^2)$ 的，无法通过。

观察发现转移方程内的式子可以转化为一个形如 $kx+b$ 的一次函数的形式，其实我们可以通过李超线段树取求它在某一点处的极值。那么 $1\leq j\leq i,m_{j-1}<m_j$ 该怎么限制呢？其实直接套用 cdq 分治去优化 DP 即可，这样可以通过 cdq 分治合并的特性和双指针将这两维限制消掉，在双指针中将满足条件的一次函数插入到李超树中再转移即可。单层处理时间复杂度 $O(n\log n)$（因为李超树中的线段都是直线，是全局覆盖的，将李超树的插入复杂度优化到了 $O(\log n)$），那么根据主定理分析可得总的时间复杂度为 $O(n\log^2 n)$，可以通过。

需要注意开 ```__int128``` 避免爆炸。

```cpp
#include <bits/stdc++.h>
using namespace std;
#define il inline
#define bll __int128
typedef long long ll;
const int N = 1e5 + 10;
const bll inf = ((bll)(1) << 70);
struct line
{
	bll k, b;
}sg[N];
il bll calc(line L, bll x)
{
	return L.k * x + L.b;
}
struct node
{
	int idx, lc, rc;
}ST[N * 128];
int root, tot, n;
il int upd(int ind, bll l, bll r, int u)
{
	if(!ind) ind = ++tot, ST[ind].idx = n + 1;
	int v = ST[ind].idx;
	bll mid = (l + r) >> 1;
	if(calc(sg[u], mid) < calc(sg[v], mid))
	{
		ST[ind].idx = u;
		swap(u, v);
	}
	if(l == r) return ind;
	if(calc(sg[u], l) < calc(sg[v], l)) ST[ind].lc = upd(ST[ind].lc, l, mid, u);
	if(calc(sg[u], r) < calc(sg[v], r)) ST[ind].rc = upd(ST[ind].rc, mid + 1, r, u);
	return ind; 
}
il int update(int ind, bll l, bll r, bll tl, bll tr, int u)
{
	if(!ind) ind = ++tot, ST[ind].idx = n + 1;
	if(tl <= l && r <= tr)
	{
		upd(ind, l, r, u);
		return ind;
	}
	bll mid = (l + r) >> 1;
	if(tl <= mid) ST[ind].lc = update(ST[ind].lc, l, mid, tl, tr, u);
	if(tr > mid) ST[ind].rc = update(ST[ind].rc, mid + 1, r, tl, tr, u);
	return ind;
}
il bll ask(int ind, bll l, bll r, bll tl, bll tr)
{
	if(!ind) return inf;
	if(l == r) return calc(sg[ST[ind].idx], tl);
	bll mid = (l + r) >> 1;
	bll ans = calc(sg[ST[ind].idx], tl);
	if(tl <= mid) ans = min(ans, ask(ST[ind].lc, l, mid, tl, tr));
	if(tr > mid) ans = min(ans, ask(ST[ind].rc, mid + 1, r, tl, tr));
	return ans;
}
int mx[N], v[N], m[N];
bll s[N];
struct node2
{
	int idx;
	bll x;
}f[N], tmp[N];
ll L;
il void build()
{
	for(int i = 1;i <= tot;++i) ST[i].idx = n + 1, ST[i].lc = ST[i].rc = 0;
	tot = root = 0;
}
il void print(bll x)
{
    if(x < 0)
    {
        putchar('-');
        print(-x);
    }
    else if(x < 10) putchar(x + '0');
    else print(x / 10), putchar(x % 10 + '0');
}
il bool cmp(node2 &n1, node2 &n2)
{
	return m[n1.idx] < m[n2.idx];	
} 
il void cdq(int l, int r)
{
	if(l == r) return;
	int mid = (l + r) >> 1;
	cdq(l, mid);
	sort(f + l, f + 1 + mid, cmp);
	sort(f + mid + 1, f + 1 + r, cmp);
	build();
	int j = l;
	for(int i = mid + 1;i <= r;++i)
	{
		while(j <= mid && m[f[j].idx] < m[f[i].idx])
		{
			sg[f[j].idx].k = -2 * s[f[j].idx];
			sg[f[j].idx].b = f[j].x + s[f[j].idx] * s[f[j].idx] + L * L + 2 * s[f[j].idx] * L;
			root = update(root, -inf, inf, -inf, inf, f[j].idx);
			++j;
		}
		bll c = s[f[i].idx] * s[f[i].idx] - 2 * s[f[i].idx] * L;
		f[i].x = min(f[i].x, ask(root, -inf, inf, s[f[i].idx], s[f[i].idx]) + c);
	}
	for(int i = l;i <= r;++i) tmp[f[i].idx] = f[i]; 
	for(int i = l;i <= r;++i) f[i] = tmp[i];
	cdq(mid + 1, r);
}
int main()
{
    ios::sync_with_stdio(false);
    cin.tie(0), cout.tie(0);
    cin >> n >> L;
    for(int i = 1;i <= n;++i)
    {
        cin >> v[i];
        s[i] = s[i - 1] + v[i];
        f[i].x = (s[i] - L) * (s[i] - L);
        f[i].idx = i;
    }
    for(int i = 1;i <= n;++i) cin >> m[i];
    f[0].x = 0;
    sg[n + 1].b = inf;
    cdq(0, n);
    print(f[n].x);
    return 0;
}
```
