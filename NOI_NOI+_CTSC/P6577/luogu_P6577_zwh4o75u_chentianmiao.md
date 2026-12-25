## 前置知识：编号优先搜索
与 BFS 略有不同，编号优先搜索的原理类似 priority_queue。

其步骤为：

1. 从根节点开始访问；
2. 将该节点的非父亲的邻居加入优先队列；
3. 取出队首节点（即现在可遍历到的节点中编号最小的）；
4. 重复步骤 $2 \sim 3$，直至全树都被遍历。

## 算法介绍
KM 算法，即 Kuhn-Munkres 算法，又称匈牙利算法、顶标调整算法。其作用为在二分图上求最大权完美匹配，相比费用流，KM 算法更显优秀。

### 理解顶标含义

顶标可视为一种边权，对于每一条边 $(x,y)$，有：$lx[x]+ly[y] \ge w[x][y]$。

### 概念及定义

#### 概念

- 当且仅当 $lx[x]+ly[y]=w[x][y]$ 时，该边为等式边。
- 所有点和相等边组成的子图称为等式子图。

#### 定义

- $lx[],ly[]$：顶标；
- $vx[],vy[]$：visit 数组；
- $slack[]$：松弛程度（用于优化）；
- $substitute[]$：$substitute[y]$ 的当前匹配会被y替代；
- $match[]$：$match[y]$ 代表当前右侧点 $y$ 的匹配点 $x$。

__注意：$slack[]$ 初始化为 $inf$，$slack[y]=0$ 时，等式子图中有一条指向它的边。__

### KM 定理

- KM 定理 1：对于任意匹配 $M$ 和任意合法顶标，有任意匹配总权值上限为顶标和，即：$w(M) \le \sum lx[x]+\sum ly[y]$；
- KM 定理 2：最优性条件、转换可行性问题：若对于某个合法顶标生成的等式子图里有一个完美匹配 $M$，则 $M$ 就是最大权值匹配。（对偶性类似：最大流最小割定理）。

#### 证明
KM 定理 1：对于每一条边 $(x,y)$，有：$lx[x]+ly[y] \ge w[x][y]$，对匹配中的所有边进行求和，即得到 $w(M) \le \sum lx[x]+\sum ly[y]$。

KM 定理 2：$M$ 是等式子图中的完美匹配，于是每条边都有 $lx[x]+ly[y]=w[x][y]$，所以 $w(M)=\sum lx[x]+\sum ly[y]$，即匹配 $M$ 的总权值为顶标和。又由 KM 定理 1 知：任意匹配总权值上限为顶标和。所以 $M$ 就是最大权值匹配。

### 算法步骤

1. 初始化合法顶标：$lx[x]=\max_y(w[x][y]),ly[y]=0$；
2. 在等式子图里寻找最大匹配；
3. 若达到完美匹配则输出答案；
4. 否则更新合法顶标；
5. 重复步骤 $2 \sim 4$。

此时还有一个问题：如何更新顶标，扩张等式子图？

我们设等式子图中的左侧点集为 $X$，右侧点集为 $Y$。

松弛程度就是 $slack[y]=\min_{x \in 𝑋}(lx[x]+ly[y]-w[x][y])$。

定义 $Δ=\min_{y \notin Y}(slack[y])$。

接下来：

$\begin{cases} ∀x \in 𝑋 & lx[x]-Δ \\ ∀y \in Y & ly[y]+Δ \\ ∀y \notin Y & slack[y]-Δ\end{cases}$

我们就可以以此扩张等式子图了。

问题解决！

~~当你就这么写提交上去的时候，错了一堆。~~

显然还有坑。

不难发现边权有负，但没有连边的会被视为边权为 $0$，导致答案变大。为了解决这个问题，我们只需将原图补成二分完全图，没有连边的将边权设为 $-inf$ 即可。

边权范围很大，答案很可能超出 `int` 范围，需要 `long long` 存储。

最后提醒一下，__$inf$ 开到 $1 \times 10^{18} $！__，本人因此调了很久。

### 复杂度分析

共 $\mathcal O(n)$ 轮次，每轮内最多 $\mathcal O(n^2)$，总复杂度 $\mathcal O(n^3)$。

## 参考代码
```cpp
#include<bits/stdc++.h>
using namespace std;
typedef long long ll;
const ll N=509,INF=1e18;
ll nX,nY,m;
ll w[N][N];
ll lx[N],ly[N];
ll slack[N];
bool vx[N],vy[N];
bool label[N][N];
ll substitute[N];
ll match[N];
void find(ll x){
	fill(vx+1,vx+nX+1,0);
	fill(vy+1,vy+nY+1,0);
	fill(substitute+1,substitute+nY+1,0);
	fill(slack+1,slack+nY+1,INF);
	match[0]=x;
	ll yp=0;
	do{
		vx[x]=1;
		for(ll y=1;y<=nY;y++){
			if(vy[y]){
				continue;
			}
			ll s=lx[x]+ly[y]-w[x][y];
			if(s<slack[y]){
				slack[y]=s;
				substitute[y]=yp;
			}
		}
		ll delta=INF;
		for(ll y=1;y<=nY;y++){
			if(vy[y]){
				continue;
			}
			if(slack[y]<delta){
				delta=slack[y];
				yp=y;
			}
		}
		if(delta){
			for(ll x=1;x<=nX;x++){
				if(vx[x]){
					lx[x]-=delta;
				}
			}
			for(ll y=1;y<=nY;y++){
				if(vy[y]){
					ly[y]+=delta;
				}else{
					slack[y]-=delta;
				}
			}
		}
		vy[yp]=1;
		x=match[yp];
	}while(x);
	while(yp){
		match[yp]=match[substitute[yp]];
		yp=substitute[yp];
	}
}
void KM(){
	for(ll y=1;y<=nY;y++){
		ly[y]=8e5;
	}
	for(ll x=1;x<=nX;x++){
		find(x);
	}
	ll mxCst=0;
	for(ll y=1;y<=nY;y++){
		mxCst+=w[match[y]][y];
	}
	cout<<mxCst<<endl;
	for(ll y=1;y<=nY;y++){
		cout<<match[y]<<" ";
	}
}
int main(){
	cin>>nX>>m;
	nY=nX;
	for(ll i=1;i<=m;i++){
		ll u,v,x;
		cin>>u>>v>>x;
		w[u][v]=x;
		label[u][v]=1;
	}
	for(ll x=1;x<=nX;x++){
		for(ll y=1;y<=nY;y++){
			if(!label[x][y]){
				w[x][y]=-INF;
			}
		}
	}
	KM();
	return 0;
}
```
