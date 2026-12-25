### 解题思路

看到最优方案，可以拆分为不同子问题，并且按时间顺序选择展厅（同一天除外）便不会对后续选择造成影响，考虑动态规划。

**先考虑没有同一天展厅的情况：**

设 $f_i$ 表示选到第 $i$ 个展厅的最大利润，$d_{j, i}$ 表示从展厅 $j$ 移动到展厅 $i$ 的旅行成本。将展厅按时间排序，得到转移方程：

$f_i = \max \left\{ f_j + m_i - d_{j,i} \right\}$，${j \in [0,i)}$

已知：
 - 当 $l_j <= l_i$ 时，$d_{j,i} = (l_i - l_j) \times u$。
 - 当 $l_j > l_i$ 时，$d_{j, i} = (l_j - l_i) \times d$。

将此代入转移方程，并将与 $j$ 无关的项提到 $\max()$ 之外，得到：

 - 当 $l_j <= l_i$ 时，$f_i = \max \left\{f_j + l_j \times u \right\} + m_i - l_i \times u$。
 - 当 $l_j > l_i$ 时，$f_i = \max(f_j - l_j \times d) + m_i + l_i \times d$。

此时可以使用两个树状数组分别维护 $f_j + l_j \times u$ 和 $f_j - l_j \times d$ 的最大值，因为需要知道 $l_j$ 和 $l_i$ 的相对位置关系，所以将位置 $l$ 作为下标。

对于前者，像平常的树状数组一样，用 $tree1_{pos}$ 维护 $1$ 到 $pos$ 的最大值；对于后者，与前者相反，用 $tree2_{pos}$ 维护 $pos$ 到 $mx$（最远展销会的位置）的最大值。

**考虑有同一天的情况：**

可以将所有同一天的展销会一起处理。已知这些展销会的取法一定不会走回头路（这样成本会更大），但是不知道应该从哪一个展销会开始。

所以先分别处理每一个展销会（不考虑其他同一天的展销会），得到从其开始的利润（即代码中第一遍遍历得到的 $f1_i$ 和 $f2_i$ 的初始值）。再分别（按位置）从小到大和从大到小遍历同一天的这些展销会，考虑从上一个展销会转移过来能否更优。

设从小到大转移时，展销会 $i$ 的最大利润为 $f1_i$，则 $f1_i = \max \left\{f1_{i-1} + dis_{i-1, i} , f1_i \right\}$，$f2$ 反之。最终的 $f_i = \max \left\{ f1_i, f2_i \right\}$，并用以更新树状数组。

这样，从（同一天的）这些展销会中任意一个展销会开始和任意一个展销会结束，并不走回头路地选取，所有的情况都被考虑到了。

**补充细节：** 最后应当回到 $s$ 的位置，所以需要在转移的最后补上一个位置为 $s$ 的项。

### AC 代码

```cpp
#include <bits/stdc++.h>
#define N (int)(5e5+3)
#define ll long long
using namespace std;

int n, u, d, s, mx;
ll tree1[N], tree2[N], f[N], f1[N], f2[N];
struct node {
	int t, l, m;
} a[N];

inline bool cmp(node i, node j) {
	if(i.t != j.t)
		return i.t < j.t;
	return i.l < j.l;
}

inline int lowbit(int i) {
	return (i & (-i));
}

void modify1(int pos, ll num) {
	for(int i=pos; i<=mx; i+=lowbit(i))
		tree1[i] = max(tree1[i], num);
}

ll query1(int pos) {
	ll ret = f[0];
	for(int i=pos; i>=1; i-=lowbit(i))
		ret = max(ret, tree1[i]);
	return ret;
}

void modify2(int pos, ll num) {
	for(int i=pos; i>=1; i-=lowbit(i))
		tree2[i] = max(tree2[i], num);
}

ll query2(int pos) {
	ll ret = f[0];
	for(int i=pos; i<=mx; i+=lowbit(i))
		ret = max(ret, tree2[i]);
	return ret;
}

inline void insert(int pos, ll num1, ll num2) {	// 分别插入两棵树状数组 
	modify1(pos, num1), modify2(pos, num2);
}

inline void init() {
	mx = max(mx, s);  // 更新树状数组最大位置 
	memset(f, 0xc0, sizeof(ll)*(n+2));
	memset(f1, 0xc0, sizeof(ll)*(n+2));
	memset(f2, 0xc0, sizeof(ll)*(n+2));
	memset(tree1, 0xc0, sizeof(ll)*(mx+2));
	memset(tree2, 0xc0, sizeof(ll)*(mx+2));
	a[n+1] = node{INT_MAX, s, 0};	// 最后应当回到 s 的位置 
	insert(s, (ll)s * u, -(ll)s * d);	// 从 s 点出发，插入树状数组 
}

int main() {
	scanf("%d%d%d%d", &n, &u, &d, &s);
	for(int i=1; i<=n; i++) {
		scanf("%d%d%d", &a[i].t, &a[i].l, &a[i].m);
		mx = max(mx, a[i].l);
	}
	init();
	sort(a+1, a+1+n, cmp);
	for(int i=1, j; i<=n+1; i++) {
		for(j=i; a[j+1].t==a[i].t && j+1<=n; j++);
		if(j != i) {  // 处理同一天的展厅 
			for(int k=i; k<=j; k++) 
				f1[k] = f2[k] = max(query1(a[k].l) + a[k].m - (ll)a[k].l * u, query2(a[k].l) + a[k].m + (ll)a[k].l * d);
		    for(int k=i+1; k<=j; k++)
				f1[k] = max(f1[k], f1[k-1] - (ll)(a[k].l-a[k-1].l) * u + a[k].m);
		    for(int k=j-1; k>=i; k--)
				f2[k] = max(f2[k], f2[k+1] - (ll)(a[k+1].l-a[k].l) * d + a[k].m);
		    for(int k=i; k<=j; k++) {
		        f[k] = max(f1[k], f2[k]);
		        insert(a[k].l, f[k] + (ll)a[k].l * u, f[k] - (ll)a[k].l * d);
		    }
			i = j;
			continue;
		}
		f[i] = max(query1(a[i].l) + a[i].m - (ll)a[i].l * u, query2(a[i].l) + a[i].m + (ll)a[i].l * d);
		insert(a[i].l, f[i] + (ll)a[i].l * u, f[i] - (ll)a[i].l * d);
	}
	printf("%lld\n", f[n+1]);
	return 0;
}

```
