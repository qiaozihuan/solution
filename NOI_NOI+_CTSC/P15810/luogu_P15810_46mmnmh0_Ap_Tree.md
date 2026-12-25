## P15810 题解

### 前言

模拟赛 T2 放了这道题，只会 $O(n^2)$ 暴力。

### 题目大意

因为冒泡排序每次交换恰好消除一个逆序对，所以冒泡排序交换次数就是逆序对数。

所以题目转化为：给定一个长度为 $n$ 的序列 $A$，要求交换两个数，求交换后的序列中的逆序对的最小值。

### 思路

首先，若序列已经有序，即逆序对数为 0 时，若原序列存在两个相同的数，最优方式为交换这两个相同的数，逆序对数仍为 0。否则，交换一定会增加一个逆序对，最优方案就是逆序对数为 1。

下面解决原序列无序的情况。

#### $O(n^2)$ 做法

考虑交换两个数 $a_i$ 和 $a_j$，不妨令 $i < j$，只有当 $a_i > a_j$ 时，交换才会使逆序对数量减少，否则逆序对数量不变或增加。又因为原序列无序，则一定有这样的两个数。

考虑交换这两个数之后会产生多少贡献，贡献为 $1+\sum_{k=i+1}^{j-1} [a_j<a_k\leq a_i]+\sum_{k=i+1}^{j-1} [a_j\leq a_k<a_i]$。于是我们可以枚举 $i$ 和 $j$，然后考虑如何快速计算贡献。可以把一个点表示为 $(i,a_i)$，然后用二维前缀和维护即可，每次查询矩形 $[i+1,j-1]\times [a_j+1,a_i]$ 和 $[i+1,j-1]\times [a_j,a_i-1]$。将两次查询结果与端点本身的贡献 $1$ 相加即可。

#### $O(n\log n)$ 做法（正解）

贪心地想，我们其实想让符合条件的 $(k,a_k)$ 的的数量尽可能多，即左上端点为 $(i,a_i)$，右下端点为 $(j,a_j)$ 的矩形内的点尽可能多。若存在 $x$，$x<i$ 且 $a_x\geq a_i$ 则可以将左上端点替换为 $(x,a_x)$，因为原来在矩形中的点现在一定还在，而且新增的部分可能产生新的贡献，所以替换之后答案一定不会更劣。则备选的 $i$ 一定是前缀最大值。同理，备选的 $j$ 一定是后缀最小值。

然后我们可以考虑一个点 $(k,a_k)$ 会对哪些 $(i,j)$ 产生贡献，发现一定满足如下关系：（先以不取等号为例）$i<k<j$ 且 $a_i>a_k>a_j$。

因为前缀最大值一定单调不降，最大值对应的位置也一定单调不降。所以对应的 $i$ 的范围是一段连续的区间 $[x_1,x_2]$，其中 $l_1$ 为前缀最大值中第一个满足 $a_i>a_k$ 的位置，$r_1$ 为前缀最大值中最后一个满足 $i<k$ 的位置，可以用二分求出。$j$ 的范围 $[y_1,y_2]$ 也同理可以求出。注意：这里的位置 $i$ 和 $j$ 的**并不一定**是原序列中的位置，而是在前缀最大值和后缀最小值序列中的位置。

然后再把 $i$ 和 $j$ 的区间抽象成一个矩形，左上端点为 $(x_1,y_1)$，右下端点为 $(x_2,y_2)$。每次一个 $k$ 会对这个矩形产生 $1$ 的贡献，于是我们只需要维护：

**给定一些矩形，求平面上的最大覆盖次数**

可以用扫描线和线段树维护，用扫描线扫 $x$ 那一维，然后用线段树维护区间加和区间最大值即可。

上面的分析忽略了等号，我们只需要给等号加上，然后 $a_i\geq a_k>a_j$ 和 $a_i>a_k \geq a_j$ 各扫一遍即可。

最后把原序列的逆序对数量减去答案即可，原序列的逆序对数量可以用树状数组求出。设原序列里逆序对数为 $ans$，平面内最大覆盖次数为 $res$，因为交换的两个端点还会使逆序对减少 $1$，所以最终答案为 $ans-res-1$。

### 代码

```cpp
#include <bits/stdc++.h>
using namespace std;
#define int long long
const int N = 1e5+10;
int n,tot;
int a[N],b[N];
int pr[N],pr_pos[N],bk[N],bk_pos[N];
struct Line {int l,r,val;};
vector<Line> tmp[N];

int BIT[N];
int lowbit(int x) {return x & (-x);}
void add(int p,int x) {
	for (int i = p;i <= n;i += lowbit(i)) 
		BIT[i] += x;
}
int que(int p) {
	int res = 0;
	for (int i = p;i >= 1;i -= lowbit(i)) 
		res += BIT[i];
	return res;
}

struct Tree {
	int l,r;
	int mx,tag;
}tr[N<<2];
void push_up(int i) {tr[i].mx = max(tr[2*i].mx,tr[2*i+1].mx);}
void push_down(int i) {
	if (tr[i].tag) {
		int t = tr[i].tag;tr[i].tag = 0;
		tr[2*i].mx += t,tr[2*i].tag += t;
		tr[2*i+1].mx += t,tr[2*i+1].tag += t;
	}
}
void build(int i,int l,int r) {
	tr[i].l = l,tr[i].r = r,tr[i].tag = 0;
	if (l == r) {tr[i].mx = 0;return ;}
	int mid = (r-l)/2 + l;
	build(2*i,l,mid);build(2*i+1,mid+1,r);
	push_up(i);
}
void update(int i,int l,int r,int x) {
	int ll = tr[i].l,rr = tr[i].r;
	if (l <= ll && r >= rr) {
		tr[i].mx += x,tr[i].tag += x;
		return ;
	}
	if (l > rr || ll > r) return ;
	push_down(i);
	update(2*i,l,r,x);update(2*i+1,l,r,x);
	push_up(i);
}
int query(int i,int l,int r) {
	int ll = tr[i].l,rr = tr[i].r;
	if (l <= ll && r >= rr) return tr[i].mx;
	if (l > rr || ll > r) return 0ll;
	push_down(i);
	return max(query(2*i,l,r),query(2*i+1,l,r));
}

signed main() {
	ios::sync_with_stdio(false);
	cin.tie(0);cout.tie(0);
	cin >> n;
	for (int i = 1;i <= n;i ++) cin >> a[i],b[i] = a[i];
	sort(b+1,b+n+1);int T = unique(b+1,b+n+1)-b-1;
	for (int i = 1;i <= n;i ++) a[i] = lower_bound(b+1,b+T+1,a[i])-b;
	int ans = 0;
	for (int i = n;i >= 1;i --) {
		ans += que(a[i]-1);
		add(a[i],1);
	}
	if (!ans) {
		if (T == n && n != 1) cout << 1;
		else cout << 0;
		return 0;
	}
	int mx = 0,pos = 0;
	for (int i = 1;i <= n;i ++) {
		if (a[i] > mx) {
			mx = a[i];
			pos = i;
		}
		pr[i] = mx,pr_pos[i] = pos;
	}
	int mn = n+1;pos = 0;
	for (int i = n;i >= 1;i --) {
		if (a[i] < mn) {
			mn = a[i];
			pos = i;
		}
		bk[i] = mn,bk_pos[i] = pos;
	}
	for (int k = 1;k <= n;k ++) {
		int x1 = lower_bound(pr+1,pr+n+1,a[k])-pr;
		int x2 = lower_bound(pr_pos+1,pr_pos+n+1,k)-pr_pos-1;
		int y1 = upper_bound(bk_pos+1,bk_pos+n+1,k)-bk_pos;
		int y2 = lower_bound(bk+1,bk+n+1,a[k])-bk-1;
		if (x1 <= x2 && y1 <= y2) {
			tmp[x1].push_back({y1,y2,1});
			tmp[x2+1].push_back({y1,y2,-1});
		}
	}
	for (int k = 1;k <= n;k ++) {
		int x1 = upper_bound(pr+1,pr+n+1,a[k])-pr;
		int x2 = lower_bound(pr_pos+1,pr_pos+n+1,k)-pr_pos-1;
		int y1 = upper_bound(bk_pos+1,bk_pos+n+1,k)-bk_pos;
		int y2 = upper_bound(bk+1,bk+n+1,a[k])-bk-1;
		if (x1 <= x2 && y1 <= y2) {
			tmp[x1].push_back({y1,y2,1});
			tmp[x2+1].push_back({y1,y2,-1});
		}
	}
	build(1,1,n);
	int res = 0;
	for (int i = 1;i <= n;i ++) {
		for (auto now : tmp[i]) {
			int l = now.l,r = now.r,v = now.val;
			update(1,l,r,v);
		}
		res = max(res,query(1,1,n));
	}
	cout << ans-res-1 << '\n';
	return 0;
}
```
