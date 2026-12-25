[Problem Link](https://www.luogu.com.cn/problem/P10332)

**题目大意**

> 给定一棵 $n$ 个点的树，每次可以将和已选集合相邻的一个点 $u$ 加入集合（初始必须先加入根），有 $1-p_u$ 的概率直接结束，否则会获得 $w_u$ 的收益并继续，最大化收益期望。
>
> 数据范围：$n\le 10^5$。

**思路分析**

给每个 $w$ 乘上 $p$，到期望收益就是 $\sum_{i=1}^nw_j\prod_{j<i}p_j$。

如果无拓扑序限制，这是经典的 Exchange Argument 问题，按 $w_i+p_iw_j<w_j+p_jw_i$ 排序，即按 $\dfrac{p_i-1}{w_i}<\dfrac{p_j-1}{w_j}$ 排序。

在树上就是树上 Exchange Argument，每次找到 $\dfrac{p_i-1}{w_i}$ 最小的点 $x$ 并和父亲 $y$ 合并，得到新的 $(p_x\times p_y,w_y+p_yw_x)$，用优先队列维护。

由于使用懒惰删除，因此要维护每个点当前的合并次数以判断是否是最新版本。

时间复杂度 $\mathcal O(n\log n)$。

**代码呈现**

```cpp
#include<bits/stdc++.h>
#define ld long double
using namespace std;
const int MAXN=1e5+5;
struct info {
	ld p,w; int id,s;
	friend bool operator <(const info &u,const info &v) {
		return u.w+u.p*v.w<v.w+v.p*u.w;
	}
}	a[MAXN];
int n,fa[MAXN],dsu[MAXN];
int find(int x) { return x^dsu[x]?dsu[x]=find(dsu[x]):x; }
signed main() {
	scanf("%d",&n);
	priority_queue <info> Q;
	for(int i=1;i<=n;++i) scanf("%Lf",&a[i].w),a[i].id=i,a[i].s=1;
	for(int i=1;i<=n;++i) scanf("%Lf",&a[i].p),a[i].w*=a[i].p;
	for(int i=2;i<=n;++i) scanf("%d",&fa[i]),Q.push(a[i]);
	iota(dsu+1,dsu+n+1,1);
	while(Q.size()) {
		auto z=Q.top(); int u=z.id; Q.pop();
		if(z.s!=a[u].s||dsu[u]!=u) continue;
		int x=find(fa[u]);
		a[x].w+=a[x].p*a[u].w,dsu[u]=x;
		a[x].p*=a[u].p,a[x].s+=a[u].s;
		if(x>1) Q.push(a[x]);
	}
	printf("%.18Lf\n",a[1].w);
	return 0;
}
```
