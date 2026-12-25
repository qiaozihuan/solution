$\mathrm{O}(N^2 \times \log^2 n)$ 卡过。

# 题解部分 

首先枚举每一个 $i$。定义 $l,r$，初始时都等于 $i$。

定义 $k=d_i$，$c=0$，接下来执行以下循环直到 $l<1$ 或 $r>N$。

- 若 $k>0$，则 $k$ 减去 $a_{r+1}$，将 $r$ 加一。
- 若 $k<0$，则 $k$ 加上 $a_{l-1}$，将 $l$ 减一。 
- 若 $k=0$，将 $c$ 加一。我们会发现 $\left[ l-1,i \right]$ 与 $\left[ i+1,r+1 \right]$ 会有 $c$ 个四砖共点（可画图理解），我们记录四元组 $(l,r,i,c)$，然后随意经行 $k>0$ 的情况和 $k<0$ 的情况。
 
我们总共统计出来了 $tot$ 个四元组，对于两个四元组 $(l_1,r_1,i_1,c_1)$ 与 $(l_2,r_2,i_2,c_2)$，我们发现这两个四元组同时存在当且仅当 $i_1+1 \le l_2$ 且 $r_1 \le i_2$。

解释一下这个结论。

显然，若有 $l_2 \le l_1$，$r_2 \ge r_1$。则 $\left[ l_2,i \right]$ 与 $\left[ i+1,r_2 \right]$ 至少有 $c$ 个四砖共点。 

那么，若满足 $i_1+1 \le l_2$ 且 $r_1 \le i_2$，则 $\left[ l_1, i_1 \right]$ 与 $\left[ i_1+1, i_2 \right]$ 至少有 $c_1$ 个四砖共点，$\left[ i_1+1, i_2 \right]$ 与 $\left[ i_2+1, r_2 \right]$ 至少有 $c_2$ 个四砖共点。

则分成 $\left[ l_1, i_1 \right]$、$\left[ i_1+1, i_2 \right]$、 $\left[ i_2+1, r_2 \right]$ 三段至少有 $c_1+c_2$ 个四砖共点。

明白这个以后，我们首先用 $\mathrm{O}(N^2)$ 的时间筛出来所有四元组。 

将四元组排序后，我们把到此为止的四元组答案存在 $(i+1,r)$，每一次查询上一个同时存在的四砖共点 $(x,y)$，使得 $x \le l$ 且 $y \le i$，并继承答案。 

这就是标准的二维数点了，用树状数组做。

$tot$ 最坏情况下是 $N^2$ 级别的，那么这部分的时间复杂度是 $\mathrm{O}(tot \times \log^2 N)$ 也就是 $\mathrm{O}(N^2 \times \log^2 N)$。

# 卡常部分

卡常方法：

1. 除了 $tot$ 以外都用 `short`，这样会快。
2. `lowbit` 不要用函数调用，用 `#define`

~~绝对的除卡时之外的最劣解~~

# 代码

```c++
#include <iostream>
#include <cstdio>
#include <algorithm>
#define MAXN 5001
#define lowbit(x) (x&-x)
using namespace std;
short n,d[MAXN];
int tot;
struct Node{
	short l,r,tt,v;
}ct[MAXN*MAXN];
bool cmp(Node _1,Node _2) {
	return _1.r<_2.r;
}
short tree[MAXN][MAXN];
void add(short x,short y,short num) {
	for (short i=x;i<=n;i+=lowbit(i))
		for (short j=y;j<=n;j+=lowbit(j))
			tree[i][j]=max(tree[i][j],num);
}
short query(short x,short y) {
	short res=0;
	for(short i=x;i>=1;i-=lowbit(i))
		for(short j=y;j>=1;j-=lowbit(j))
			res=max(res,tree[i][j]);
	return res;
}
signed main(void) {
	ios::sync_with_stdio(false);
	cin.tie(0); cout.tie(0);
	cin >> n;
	for (short i=1;i<=n;i++) cin >> d[i];
	for (short i=1;i<=n;i++) {
		short l=i,r=i;
		short t=d[i],vg=0;
		for (;;) {
			if (t==0) {
				if (l>1&&r<n) ct[++tot]=Node{l-1,r+1,i,vg+1};
				vg++;
			}
			if (t<0) {
				l--;
				if (l==0) break;
				t+=d[l];
			} else {
				r++;
				if (r==n+1) break;
				t-=d[r];
			}
		}
	}
	sort(ct+1,ct+1+tot,cmp);
	for (int i=1;i<=tot;i++) {
		short q=query(ct[i].l,ct[i].tt);
		if (q+ct[i].v>query(ct[i].tt+1,ct[i].r)) add(ct[i].tt+1,ct[i].r,q+ct[i].v);
	}
	cout << query(n,n);
	return 0;
}
```
