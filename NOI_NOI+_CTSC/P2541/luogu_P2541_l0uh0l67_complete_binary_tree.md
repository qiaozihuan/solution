很经典的问题。

容易发现如果每次都暴力转移，会增加 $n$ 种状态，而且不好判重。

有没有什么不会判重的，而且每次只会增加 $O(1)$ 种的状态呢？有的兄弟，有的：

- 首先 $P_i$ 从小到大排序；

- 接着按照 $P_{i,2}-P_{i,1}$ 从小到大排序；

- 定义状态 $(x,y)$ 为当前取了 $x$ 行第 $y$ 个，且 $1 \sim x-1$ 行不再变动

- 显然次小状态是 $P_1$ 选第 $2$ 个、其他选第 $1$ 个（即选的集合为 $\{2,1,1,\dots,1\}$）。显然此状态为 $(1,2)$。

考虑优先队列维护当前最小值。

考虑取出最小值后的转移：

1. $(x,y) \to (x,y+1)$，即这一位往右一位。

2. $(x,y) \to (x+1,2)$，即转移到下一位。

3. 当 $y=2$，将这一行回退一个（$\to (x,1)$），然后转到下一行（$\to (x+1,2)$）。

::::info[为什么这个状态不重不漏？]
~~读者自证不难~~

:::info[首先证明不漏。]

$(x,y)$ 状态相当于 $\{a_1,a_2,\dots,a_{x-1},y,a_{x+1},\dots,a_n\}$。

显然 $(1,2)$ 不漏（只有一种状态）。

剩下的归纳法：

1. $y > 2$

   它可以从 $(x,y-1)$ 转移过来，所以只需证明 $(x,2)$ 不漏即可（归约到 $(x,2)$）。

2. $y=2$

   它可以从 $(x-1,y')(y' \ge 1)$ 转移得来。而 $y \ge 2$ 规约到 $x-1$ 的 $1,2$ 两类，$y=1$ 归约到 $x-1$ 的第 $3$ 类。

3. $y=1$

   由于 $y=1$ 只能由 $y=2$ 转移得来，所以 $(x,1)$ 可以规约到 $(x,2)$。

所以满足不漏。
:::

:::info[然后证明不重。]

$(x,y)$ 状态相当于 $\{a_1,a_2,\dots,a_{x-1},y,a_{x+1},\dots,a_n\}$。

显然 $(1,2)$ 不重（只有一种状态）。

剩下的~~还是~~归纳法：

1. $y>2$

    只能由 $(x,y-1)$ 转移而来，所以只需证明 $(x,2)$ 不重即可（归约到 $(x,2)$）。

2. $y=2$

    只能由 $(x-1,y)$ 转移而来，归约到 $(x-1,y)$。

    $y \ge 2$ 分别归约到 $x-1$ 的 $1,2$ 两类，$y=1$ 归约到 $x-1$ 的第 $3$ 类。

3. $y=1$

    只能由 $(x,2)$ 转移而来，归约到 $(x,2)$。

:::

::::

:::info[为什么这个状态一定能求出前 $k$ 小？（为什么最优的更劣解一定在优先队列中？）]
由于我们按照了 $P_{i,2}-P_{i,1}$ 进行排序，并且 $P_i$ 内部也进行了排序，所以当取出 $(x,y)$ 时，可能的更劣解只有：

- $(x',y')(x'<x)$：已经被加入。（反证：如果未被加入，考虑 $(x',y'-1)$ 一定比 $(x',y')$ 小）

- $(x,y+1)$：这次加入。

- $(x',y')(x'>x)$：

  - $y'>2$：已经被加入。（反证：如果未被加入，考虑 $(x',y'-1)$ 一定比 $(x',y')$ 小）
 
  - $x'=x+1,y'=2$：此次加入/之前被加入。（如果之后被加入肯定比之前被加入大）
 
  - $x'>x+1,y'=2$：已经被加入。（反证：如果未被加入，因为按照 $P_{i,2}-P_{i,1}$ 排序，$(x'-1,2)$ 肯定更小）
:::

这是一个很巧妙的状态，利用强制钦定 $y\ge2$ 来保证不重不漏。

由于每次只会产生 $3$ 种状态，所以转移时间复杂度 $O(k \log n)$，有个 $3$ 倍常数。

代码：

```cpp
#include<bits/stdc++.h>
using namespace std;
typedef long long ll;
const int N=1e5+5;
struct node{
	ll sum;int x,y;
	node(ll sum=0,int x=0,int y=0):sum(sum),x(x),y(y){}
	inline bool operator<(const node& a)const{return sum>a.sum;}
};
struct controller{
	int n;
	ll p[15];
	inline bool operator<(const controller& a)const{return (p[2]-p[1])<(a.p[2]-a.p[1]);}
	inline operator ll*(){return p;}
}c[N];
priority_queue<node>pq;
int n,k;
int main(){
	ios::sync_with_stdio(0),cin.tie(0),cout.tie(0);
	cin>>n>>k;
	for(int i=1;i<=n;++i){
		cin>>c[i].n;
		for(int j=1;j<=c[i].n;++j)cin>>c[i][j];
		c[i][++c[i].n]=1e15;
		sort(c[i]+1,c[i]+c[i].n+1);
	}
	sort(c+1,c+n+1);
	ll sum=0,ans=0;
	for(int i=1;i<=n;++i)sum+=c[i][1];
	ans=sum;
	pq.push(node(sum-c[1][1]+c[1][2],1,2));
	for(int i=1;i<k;++i){
		auto now=pq.top();pq.pop();
		ans+=now.sum;
		pq.push(node(now.sum-c[now.x][now.y]+c[now.x][now.y+1],now.x,now.y+1));
		if(now.x<n)pq.push(node(now.sum-c[now.x+1][1]+c[now.x+1][2],now.x+1,2));
		if(now.x<n&&now.y==2)pq.push(node(now.sum-c[now.x][2]+c[now.x][1]-c[now.x+1][1]+c[now.x+1][2],now.x+1,2));
	}
	cout<<ans<<'\n';
	return 0;
}
```

鸣谢：参考了题解区中其他题解的做法，尤其是第一篇题解~~但是感觉还是太难懂了，于是自己写一篇~~。
