好题，但是 NOIP 模拟赛 T2，看不懂题解区题解，所以自己写一个。

::::info[题目大意]
给你一个长度为 $N$ 的序列 $A$ ，满足 $1 \le N \le 10^5 , 1 \le a_i \le 10^9$。

你可以交换 $A$ 上两个位置的数，也可以不交换，求操作后将 $A$ 进行冒泡排序的最小交换次数。
::::

有经典结论：冒泡排序交换次数 $=$ 序列逆序对数量

::::info[证明]
每一次冒泡排序的交换 $(i,i + 1)$ 对除 $(i,i + 1)$ 的逆序对数量没有影响，但是会消除 $(i,i + 1)$ 这一对逆序对。

于是一次冒泡排序的交换会消除恰好一个逆序对，并且当一个序列没有逆序对的时候，这个区间就已经排好序了，所以冒泡排序交换次数 $=$ 序列逆序对数量。
::::

于是特判掉序列已经排好序的情况，题目变成求操作后最小逆序对数量，即之前逆序对数量 $-$ 减少的逆序对数量。

先将这个序列离散化。

考虑如果交换 $(l,r)$ 会减少多少逆序对，发现只会对一个点在 $[l,r]$ 内的点对有影响，再观察可以得到减少了 $$\sum\limits_{k=l+1}^{r-1} [a_l \ge a_k > a_r] + \sum\limits_{k=l+1}^{r-1} [a_l > a_k \ge a_r] + 1$$ 这么多的逆序对，其实就是查询区间 $[l + 1,r - 1]$ 中值为 $[a_l,a_r]$ 的数的个数 $\times 2 + 1$。到这里，你就可以使用主席树 $\mathcal O(n ^ 2 \log n)$ 来解决这个问题了。

考虑将每一个点 $i$ 刻画到一个平面直角坐标系上，点 $i$ 的坐标是 $(i,a_i)$，则选择点 $i$ 和 $j$ 相当于减少以点 $(i + 1,a_i - 1)$ 为左上角，$(j - 1,a_j + 1)$ 为右上角的矩形中的点数 $\times 2 + 1$ 个逆序对。

::::warning[大图警告]
这是一个好一点样例的图片：

输入：
```
8
3 4 6 2 8 5 7 1
```
输出：
```
8
```


![](https://cdn.luogu.com.cn/upload/image_hosting/upogcde3.webp?x-oss-process=image)
::::

观察这个图片可以发现，如果一个点要被选作矩形的左上角，但是它的左上角有另一个点，那么选这个点必定不如选它左上角那个点更优，所以对于一个点，如果它的左上角有至少一个点，那么它一定不会成为任意一个矩形的左上角。对于右下角同理。

所以可以得到：
+ 能够作为左上角的点，它们的纵坐标一定是前缀中的最大值。
+ 能够作为右下角的点，它们的纵坐标一定是后缀中的最小值。

于是就把决策优化到了两条链。但是发现链也不太好做。换一个方式统计，考虑一个点只会被左上角在它的左上方，右下角在它的右下方的矩形给统计 $1$ 的贡献。

::::warning[大图警告 $2$]
![](https://cdn.luogu.com.cn/upload/image_hosting/t7cqt6pp.webp?x-oss-process=image)
::::

然后观察可以发现，这些点在两个决策链上都是连续的，也就是说一个点 $i$ 有固定的 $[l1_i,r1_i,l2_i,r2_i]$ 表示对所有左上角在 $[l1_i,r1_i]$ ，并且右下角在 $[l2_i,r2_i]$ 的答案矩形都有 $1$ 的贡献。这个 $l,r$ 都可以在决策链上用二分找到。

发现这个东西非常像一个矩形，于是考虑把所有 $n$ 个 $[l1_i,r1_i],[l2_i,r2_i]$ 矩形扔到另外一个坐标系上。

于是问题就转化成了给定 $n$ 个矩形，求出任意一个点最多被几个矩形覆盖。你发现这个东西就是[窗口的星星](https://www.luogu.com.cn/problem/P1502)的做法，然后就做完了。时间复杂度为 $\mathcal O(n \log n)$。

::::info[Code]
```cpp
#include <iostream>
#include <algorithm>
#include <cstring>
#include <vector>
using namespace std;
#define endl '\n'
#define int long long
#define lowbit(x) (x & (-x))

const int N = 5e5 + 10;
int t,cid,n,m,a[N],c[N],A[N],B[N],s[N],ia[N],ib[N];
vector <int> p1,p2,q1,q2;

struct Query
{
	int l,r,x;
};
vector <Query> scan[N];

struct Bit
{
	int l,r,maxn,tag;
}tree[N * 4];

inline void updatep(int x,int z)
{ 
	while (x) 
		c[x] += z,x -= lowbit(x); 
}

inline int queryp(int x)
{
	int res = 0;
	while (x <= n) res += c[x],x += lowbit(x);
	return res;
}

inline void push_up(int i)
{ tree[i].maxn = max(tree[i * 2].maxn,tree[i * 2 + 1].maxn); }

inline void build(int i,int l,int r)
{
	tree[i].l = l,tree[i].r = r;
	tree[i].maxn = tree[i].tag = 0;
	if (l == r) return ;
	int mid = (l + r) >> 1;
	build(i * 2,l,mid);
	build(i * 2 + 1,mid + 1,r);
	push_up(i);
}

inline void push_down(int i)
{
	if (!tree[i].tag) return ;
	tree[i * 2].maxn += tree[i].tag;
	tree[i * 2 + 1].maxn += tree[i].tag;
	tree[i * 2].tag += tree[i].tag;
	tree[i * 2 + 1].tag += tree[i].tag;
	tree[i].tag = 0;
}

inline void update(int i,int l,int r,int x)
{
	if (tree[i].l > r || tree[i].r < l) return ;
	if (tree[i].l >= l && tree[i].r <= r) 
	{
		tree[i].maxn += x,tree[i].tag += x;
		return ;
	}
	push_down(i);
	if (tree[i * 2].r >= l) update(i * 2,l,r,x);
	if (tree[i * 2 + 1].l <= r) update(i * 2 + 1,l,r,x);
	push_up(i); 
}

inline int query(int i,int l,int r)
{
	if (tree[i].l > r || tree[i].r < l) return 0ll;
	if (tree[i].l >= l && tree[i].r <= r) return tree[i].maxn;
	push_down(i);
	int res = 0ll;
	if (tree[i * 2].r >= l) res = max(res,query(i * 2,l,r));
	if (tree[i * 2 + 1].l <= r) res = max(res,query(i * 2 + 1,l,r));
	return res;
}

signed main()
{
	ios::sync_with_stdio(0);
	cin.tie(0),cout.tie(0);
	cin >> n;
	for(int i = 1;i <= n;i ++) cin >> a[i],s[i] = a[i];
	sort(s + 1,s + n + 1);
	m = unique(s + 1,s + n + 1) - s - 1;
	for(int i = 1;i <= n;i ++) a[i] = lower_bound(s + 1,s + m + 1,a[i]) - s;
	for(int i = 1;i <= n;i ++) c[i] = 0;
	int ans = 0;
	for(int i = 1;i <= n;i ++) 
		ans += queryp(a[i] + 1),updatep(a[i],1);
	int cnt1 = 0,cnt2 = 0;
	int maxn = 0,minn = n + 1;
	for(int i = 1;i <= n;i ++)
		if (a[i] > maxn) maxn = a[i],A[++cnt1] = i;
	for(int i = n;i >= 1;i --)
		if (a[i] < minn) minn = a[i],B[++cnt2] = i;
	reverse(B + 1,B + cnt2 + 1); 
	for(int i = 1;i <= m;i ++) ia[i] = ib[i] = 0;
	for(int i = 1;i <= cnt1;i ++) ia[a[A[i]]] = i;
	for(int i = 1;i <= cnt2;i ++) ib[a[B[i]]] = i;
	for(int i = 1;i <= cnt1 + 1;i ++) scan[i].clear();
	build(1,1,cnt2);
	for(int i = 1;i <= n;i ++)
	{
		int l = 1,r = cnt1,res1 = cnt1 + 1;
		while (l <= r)
		{
			int mid = (l + r) >> 1;
			if (a[A[mid]] > a[i]) res1 = mid,r = mid - 1;
			else l = mid + 1;
		}
		int l1 = res1,r1 = upper_bound(A + 1,A + cnt1 + 1,i) - A - 1;
		l = 1,r = cnt2,res1 = 0;
		while (l <= r)
		{
			int mid = (l + r) >> 1;
			if (a[B[mid]] < a[i]) res1 = mid,l = mid + 1;
			else r = mid - 1;
		}
		int l2 = upper_bound(B + 1,B + cnt2 + 1,i) - B,r2 = res1;
		if (l1 <= r1 && l2 <= r2)
		{
			scan[l1].push_back({l2,r2,2});
			scan[r1 + 1].push_back({l2,r2,-2});
		}
		int p = ia[a[i]];
		if (p && A[p] < i && l2 <= r2)
		{
			scan[p].push_back({l2,r2,1});
			scan[p + 1].push_back({l2,r2,-1});
		}
		int q = ib[a[i]];
		if (q && B[q] > i && l1 <= r1)
		{
			scan[l1].push_back({q,q,1});
			scan[r1 + 1].push_back({q,q,-1});
		}
	}
	int ans1 = 0;
	for(int i = 1;i <= cnt1;i ++)
	{
		for(int j = 0;j < scan[i].size();j ++)
		{
			int l = scan[i][j].l,r = scan[i][j].r,x = scan[i][j].x;
			update(1,l,r,x);
		}
		ans1 = max(ans1,tree[1].maxn);
	}
	cout << (ans ? ans - 1 - ans1 : (m == n)) << endl;
	return 0;
}
```
::::
