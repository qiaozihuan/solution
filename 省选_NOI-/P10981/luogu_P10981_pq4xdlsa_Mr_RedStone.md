## 前言

本文为 P5785，P10979，P10980，P10981 综合题解。

具体来说是**动态开点李超线段树**~~通吃~~四道题目。

观看本题解需要对于斜率优化思想、单调队列维护凸包、李超线段树有一定了解。

## 思路

非常好的斜率优化 + 李超线段树练手题。

下文中 $t_i$ 表示 $T$ 的前 $i$ 项前缀和，$c_i$ 同理。

### P10979

朴素 dp 很好想，令 $f_{i,j}$ 表示前 $i$ 个任务，共分成 $j$ 批完成的最小花费，则有转移：

$$
f_{i,j}=\max_{1\le k<i} f_{k,j-1}+(t_i+js)(c_i-sc_k)
$$

这里用到一个 trick：提前统计对后面的影响。观察到当 $i$ 分进某个批次中，则 $i$ 后面的任务都受到影响，完成时间统一增加 $s$，这样可以砍掉 $j$ 一维，即**转移时不需要知道前面分了多少批**。因此改变状态设计为：$f_i$ 表示完成前 $i$ 个任务的**最小花费与影响花费总和**，转移变为：

$$
f_i=\max_{1\le j < i} f_j+(c_i-c_j)t_i+(c_n-c_j)s
$$

接下来进入斜率优化套路：设最优决策点为 $p$（即假设 $f_i$ 用了 $f_p$ 处的值），并将转移写成 $b=y-kx$ 的形式满足：

1. $b$ 为仅与 $i$ 有关的项和所有与 $i,p$ 无关的项。
2. $y$ 为仅与 $p$ 有关的项。
3. $k$ 为交叉项中仅与 $i$ 有关的项。
4. $x$ 为交叉项中仅与 $p$ 有关的项。

$$
\begin{aligned}
f_i&=f_p+(c_i-c_p)t_i+(c_n-c_p)s\\
&=f_p+c_it_i-c_pt_i+c_ns-c_ps\\
f_i&-c_it_i-c_ns=f_p-c_ps-t_ic_p
\end{aligned}
$$

由此问题转化为：在平面上有若干形如 $(c_p,f_p-c_ps)$ 的点，给定一条斜率为 $t_i$ 的直线，求这条直线穿过平面上任意一点时的**截距最小值**。

由于 $t_i,c_p$ 递增，因此取到最小截距的点一定在所有点构成集合的**下凸包**中，用单调队列维护即可（下凸包中相邻两点斜率单调递增）。

### 后三道

观察数据范围发现存在小于 $0$ 的 $T,C$，因此 $t,c$ 的单调性不复存在，不能再简单维护凸包求答案。此时需要使用李超线段树。

:::info[李超线段树的用处]
维护平面上若干条直线，支持快速查询所有直线与 $x=k$ 交点中的 $y$ 坐标最值。
:::

使用李超线段树时，需要按照 $y=kx+b$ 的形式改写转移，满足：

1. $y$：仅与 $i$ 有关的项和与 $i,p$ 无关的项。
2. $k$：交叉项中仅与 $p$ 有关的项。
3. $x$：交叉项中仅与 $i$ 有关的项。
4. $b$：仅与 $p$ 有关的项。

因此改写后的转移如下：

$$
f_i-c_it_i-c_ns=-c_pt_i+f_p-c_ps
$$

此时可以看成 $y=-c_px+(f_p-c_ps)$ 的若干条直线，找 $x=t_i$ 时的最小 $y$ 值。  

由于本题值域极大，大致为 $[-8\times10^7,8\times10^7]$，因此实现李超树的时候不应将其全部建出，而是使用动态开点的方式，即有直线下传的时候再更新这个区间，否则不用继续下传区间。这样时空复杂度都稳定在 $O(n\log n)$ 左右。具体实现看代码。

## 代码

:::info[P10979]
```cpp
#include<bits/stdc++.h>
using namespace std;
const int NR=3e5+5;
const __int128_t lcz=1;
int n,s;
long long t[NR],c[NR];
long long f[NR];
bool check1(int i,int q0,int q1){
	return (f[q1]-c[q1]*s)-(f[q0]-c[q0]*s)<lcz*t[i]*(c[q1]-c[q0]);
}
bool check2(int i,int q0,int q1){
	return lcz*((f[i]-c[i]*s)-(f[q1]-c[q1]*s))*(c[q1]-c[q0])<lcz*((f[q1]-c[q1]*s)-(f[q0]-c[q0]*s))*(c[i]-c[q1]);
}
int main(){
	scanf("%d %d",&n,&s);
	for(int i=1;i<=n;i++){
		scanf("%lld %lld",&t[i],&c[i]);
		t[i]+=t[i-1];
		c[i]+=c[i-1];
	}
	memset(f,0x3f,sizeof(f));
	f[0]=0;
	deque<int> q;
	q.push_back(0);
	for(int i=1;i<=n;i++){
		while(q.size()>1&&check1(i,q[0],q[1])) q.pop_front();
		int j=q.front();
		f[i]=f[j]+(c[i]-c[j])*t[i]+(c[n]-c[j])*s;
		while(q.size()>1&&check2(i,q[q.size()-2],q[q.size()-1])) q.pop_back();
		q.push_back(i);
	}
	printf("%lld",f[n]);
	return 0;
}
```
:::

:::info[后三道]
```cpp
#include<bits/stdc++.h>
using namespace std;
const int NR=3e5+5;
const int V=8e7;//值域
int n,s;
long long st[NR],sc[NR];//前缀和
long long f[NR];
struct Seg{
	long long k,b;
	long long v(long long x){
		return k*x+b;
	} 
}tr[NR<<1];
int root,sz,ls[NR<<1],rs[NR<<1];
void insert(int& x,long long l,long long r,Seg s){
	if(!x){
		x=++sz;//动态开点
		tr[x]=s;
		return;
	}
	long long mid=(l+r)>>1;
	if(s.v(mid)<tr[x].v(mid)) swap(s,tr[x]);
	if(s.v(l)<tr[x].v(l)) insert(ls[x],l,mid,s);
	if(s.v(r)<tr[x].v(r)) insert(rs[x],mid+1,r,s);
}
Seg query(int x,long long l,long long r,long long k){
	if(!x) return {0,(long long)5e18};
	long long mid=(l+r)>>1;
	Seg t;
	if(k<=mid) t=query(ls[x],l,mid,k);
	else t=query(rs[x],mid+1,r,k);
	return t.v(k)<tr[x].v(k)?t:tr[x];
}
int main(){
	scanf("%d %d",&n,&s);
	for(int i=1;i<=n;i++){
		scanf("%lld %lld",&st[i],&sc[i]);
		st[i]+=st[i-1];
		sc[i]+=sc[i-1];
	}
	memset(f,0x3f,sizeof(f));
	f[0]=0;
	insert(root,-V,V,{0,0});
	for(int i=1;i<=n;i++){
		Seg t=query(1,-V,V,st[i]);
		f[i]=t.v(st[i])+st[i]*sc[i]+sc[n]*s;
		insert(root,-V,V,{-sc[i],f[i]-sc[i]*s});
	}
	printf("%lld",f[n]);
	return 0;
}
```
:::
