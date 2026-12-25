分块题目。

# 题意简述

>散落着 $N$ 块磁石。每个磁石的性质可以用一个五元组 $(x,y,m,p,r)$ 描述，其中 $x,y$ 表示其坐标，$m$ 是磁石的质量，$p$ 是磁力，$r$ 是吸引半径。
>
>若磁石 $A$ 与磁石 $B$ 的距离不大于磁石 $A$ 的吸引半径，并且磁石 $B$ 的质量不大于磁石 $A$ 的磁力，那么 $A$ 可以吸引 $B$。
>
>你现在手上持有一块磁石，问你一共可以吸引多少块磁石。
>
>$N\le 2.5\times 10^5$。


# 思路分析

下文中“距离”均指磁石 $i$ 的坐标 $(x_i,y_i)$ 到 $(x_0,y_0)$ 的距离。

一个暴力做法是进行 BFS。找出队头元素后枚举其他**未入队**的元素，判断能否入队。这样不断枚举直到队列为空。

但这样做法是 $O(n^2)$ 的，瓶颈在于枚举未入队的元素，我们要优化这个过程。这里提供一种分块做法。

先按照**距离**进行排序，然后分块，再在块内按照**质量**排序，同时记录每个块内的最大距离。

查询时，找到第一个最大距离大于当前吸引半径的块。记这个块为 $k$，显然对于任何 $1\sim k-1$ 块中的元素，其距离均小于当前吸引半径。这是因为我们先按照距离排序后再分块，块的最大距离也是有顺序的。

- 对于 $1\sim k-1$ 块，因为块内按照质量排过序。所以我们找到第一个质量大于当前磁力的元素下标 $t$，将其之前的元素都加入队列，并将第 $i$ 块的左边界设置为 $t$。

- 对于第 $k$ 块，虽然最大距离大于当前吸引半径，不过不代表块内所有的距离均大于当前吸引半径。我们朴素枚举块内的元素，遇到符合条件的将其入队。

注意：为了避免重复加入同一元素，我们在将元素入队的同时将其打上标记。

时间复杂度为 $O(n\sqrt n)$。

# Code

```cpp
//应为直线距离可能涉及精度问题，所以本代码中的所有距离均用其平方表示。因此要开 long long

#include <iostream>
#include <cstdio>
#include <cmath>
#include <algorithm>
#include <queue>
using namespace std;
typedef long long ll;
const int N=2.5e5+10,M=502;
ll X,Y,n,rr,P,L[M],R[M],cnt=0,mk[N],maxn[M]; 
struct node{
	ll p,r,m,dis,idx;
}a[N];
queue<node>q;
ll Dis(ll x,ll y){
	return (x-X)*(x-X)+(y-Y)*(y-Y);
} 
bool cmpdis(node a,node b){
	return a.dis<b.dis;
}
bool cmpm(node a,node b){
	return a.m<b.m;
}
int main(){
	scanf("%lld %lld %lld %lld %lld",&X,&Y,&P,&rr,&n);
	q.push(node{P,rr*rr,0,0,0});
	ll x,y,m,p,r;
	for(int i=1;i<=n;i++){
		scanf("%lld %lld %lld %lld %lld",&x,&y,&m,&p,&r);
		a[i]=node{p,r*r,m,Dis(x,y),i};
	} 
	
	int t=sqrt(n);
	for(int i=1;i<=t;i++)L[i]=R[i-1]+1,R[i]=i*t;
	if(R[t]!=n)L[++t]=R[t-1]+1,R[t]=n;
	sort(a+1,a+1+n,cmpdis);
	for(int i=1;i<=t;i++)maxn[i]=a[R[i]].dis,sort(a+L[i],a+R[i]+1,cmpm);
	while(q.size()){
		int p=0;node now=q.front();q.pop(),cnt++;
		for(p=1;p<=t;p++){
			if(L[p]>R[p])continue;
			if(maxn[p]>now.r)break;
			for(int i=L[p];i<=R[p];i++){
				if(a[i].m<=now.p){
					if(!mk[i])q.push(a[i]),mk[i]=1;//注意这里
					L[p]++;
					
				}
				else break;
			}
		}
		if(p>t)continue;//注意这里
		for(int i=L[p];i<=R[p];i++){
			if(mk[i])continue;
			if(a[i].m>now.p)break;
			if(a[i].dis<=now.r)q.push(a[i]),mk[i]=1;
		}
	}
	printf("%lld",cnt-1);
	return 0;
} 
```
