## 题目描述

一条**无限长**的数轴上有 $n$ 个不能动的跳棋，每次询问把一颗可以动的跳棋放在一个位置可以**最多**进行几次跳跃。每次询问**互相独立**。

设第 $i$ 颗不能动的棋子的坐标为 $x_i\left(\forall i\in\left[1,n\right]\right)$.

则跳棋移动的规则如下：

- 这颗跳棋必须是允许移动的。
- 若这颗棋子位于 $a$，目标位置为 $b$，则应**仅有一颗**棋子位于二个位置之间且中间棋子到 $a,b$ 的距离相等。

形式化的讲应有：

$$\sum_{k=1}^n \left[x_k\in\left[b,a\right]\right]=1$$

且 $\exists k\ x_k=\dfrac{a+b}{2}$.


- 只能向左边跳。


对于 $100\%$ 的数据满足 $1\le n\leq 3\times 10^6$，$1\le q\leq3\times 10^5$，$1\le x\le 10^{18}$，$x_i+1\lt x_{i+1}(\forall i \in [1,n-1])$。

## 解法

考虑如下几种情况：

$$
\Box\blacksquare\Box\Box\blacksquare\Box\Box\blacksquare\Box
$$

- 当前面两个不动棋子的间隔等于当前两个不动棋子的间隔时，没有影响。

$$
\Box\blacksquare\Box\Box\blacksquare\Box\Box{\color{blue}\Box}{\color{blue}\Box}\blacksquare\Box
$$

- 当前面两个不动棋子的间隔小于当前两个不动棋子的间隔时，有一些位置是无法在往前跳的（蓝色位置）。

$$
\Box\blacksquare\Box\Box\blacksquare{\color{green}\Box}{\color{green}\Box}{\color{blue}\Box}{\color{blue}\Box}\blacksquare{\color{red}\Box}{\color{red}\Box}\blacksquare\Box
$$

- 当前面两个不动棋子的间隔小于当前两个不动棋子的间隔时，前面的有些位置是无法到达的（红色的位置只能跳到蓝色的位置，无法到达绿色区域）。

因此我们发现，每两个不动棋子之间会根据间隔关系，在前两个不动棋子产生的区间的基础上，新增一个区间（如第二种情况）或删除某些区间（第三种情况的绿色区域）。

由此，我们便有一种初步的做法：维护当前棋子与下一个棋子间的间隔被划分成的若干个区间，每次暴力将当前的所有区间翻转到下一个棋子，并将每个区间的答案加一（跳多了一个棋子），遇到第二种情况，就加入一个答案为零的区间，遇到第三种情况，就删除边界的一些区间，或调整边界区间的长度。将询问离线，每次操作，将每个区间包含的询问处理掉即可。

但直接一个一个区间翻转，在构造数据（让相邻棋子的间隔单调递增，这样每次都会增加一个区间，相当于总共翻转 $\frac{n(n+1)}{2}$ 个区间）下显然可以被卡到 $O(n^2)$，由此我们考虑优化，是否可以不模拟区间翻转呢？

观察到，每次翻转其实只是将若干个区间的头尾关系掉换，并在若干个区间的头或尾处加入或删除一些区间。

因此，我的处理办法是，使用双端队列维护每一个区间右端点到棋子的距离（即到棋子的最远距离），每次需翻转时，不实际翻转整个队列，而是钦定其队头指向左边的棋子或右边的棋子。

$$
\Box{\color{red}{\blacksquare}}\Box\Box{\color{green}{\blacksquare}}\Box\Box\Box{\color{blue}{\blacksquare}}\Box
$$

即若第一次的队头指向红色的不动棋子，翻转过绿色棋子后就指向蓝色的不动棋子，而不是绿色的。这样实际上是钦定其队头永远指向所有奇数的不动棋子，或偶数的不动棋子，以此简化一些操作。

同时，我们记一个 tag 表示队列中所有区间距离的偏移量，这样在每次加入或删除区间时便无需调整这个队列。

最后，当当前两个不动棋子间有询问时，之间在队列里二分出第一个右端点大于询问位置的区间即可，这里要分一下奇偶性（即队头是朝哪边的即可）。

## 代码

```cpp
#include <bits/stdc++.h>
using namespace std;
#define ll long long
const int N=3e6+66,M=3e5+55;
int n,Q,cur=1,ans[M];
ll ax[N],tagd=0;
struct Node{
	ll x; int id;
}p[M];

bool cmp(Node x,Node y){
	return x.x<y.x||(x.x==y.x&&x.id<y.id);
} 

struct Dist{
	ll d; int t;
};

struct Que{
	Dist c[N<<1];
	int hd=N,tl=N-1;
	Dist front(){ return c[hd]; }
	Dist back(){ return c[tl]; }
	int size(){ return tl-hd+1; } 
	void push_front(Dist x){ c[--hd]=x; } 
	void push_back(Dist x){ c[++tl]=x; }
	void pop_front(){ if(hd<=tl) ++hd; }
	void pop_back(){ if(hd<=tl) --tl; }
}q;

void solve1(int i){
	if(i&1) q.push_back({ax[i+1]-ax[i]-1-tagd,i});	// 奇数个棋子在队尾加
	else{	// 否则在队头加
		q.push_front({-tagd,i});
		tagd+=ax[i+1]-ax[i]-ax[i]+ax[i-1];
	}
}

void solve2(int i){
	ll t=ax[i+1]-ax[i]-1;
	if(i&1){
		while(q.size()>1&&q.c[q.tl-1].d+tagd>=t)q.pop_back();	// 删除多余区间
		if(q.back().d+tagd>t) q.c[q.tl].d=t-tagd;	// 更改最后一个区间的边界
	}else{
		while(q.size()>1&&q.back().d-q.front().d>=t)tagd=-q.front().d,q.pop_front();
		if(q.back().d+tagd>t) tagd=t-q.back().d;
	}
}

int bi_search(ll x){
	int l=q.hd,r=q.tl,res=0;
	while(l<=r){
		int mid=(l+r)>>1;
		if(q.c[mid].d>=x){
			res=mid;
			r=mid-1;
		}else l=mid+1;
	}
	return res;
}

int main(){
	ios::sync_with_stdio(0); cin.tie(0);
	cin>>n>>Q;
	for(int i=1;i<=n;++i) cin>>ax[i];
	for(int i=1;i<=Q;++i) cin>>p[i].x,p[i].id=i;
	ax[0]=2*ax[1]-ax[2],ax[n+1]=1e18;
	sort(p+1,p+Q+1,cmp);
	while(cur<=Q&&p[cur].x<=ax[1])++cur;
	q.push_back({ax[2]-ax[1]-1,0});
	for(int i=1;i<=n&&cur<=Q;++i){
		while(cur<=Q&&p[cur].x==ax[i]) ++cur;
		ll t1=ax[i+1]-ax[i]-1,t2=ax[i]-ax[i-1]-1;
		if(t1>t2) solve1(i); 	// 加入新区间
		else if(t1<t2) solve2(i); 	// 删除多余区间
		for(;cur<=Q&&p[cur].x<ax[i+1];++cur){
			if(!q.size()) continue;
			ll x=(i&1?p[cur].x-ax[i]:ax[i+1]-p[cur].x)-tagd; 	// 根据队头朝向确定二分的值
			int t=bi_search(x);
			ans[p[cur].id]=i-q.c[t].t;
		}
	}
	for(int i=1;i<=Q;++i) cout<<ans[i]<<'\n';
	return 0;
}
```
