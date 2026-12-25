## [P3505 [POI 2010] TEL-Teleportation](https://www.luogu.com.cn/problem/P3505)
这道题是在暑假集训的老师讲的，思路说的挺明白但当时听的一头雾水，其实再看真的很简单，特此发一篇题解记录。
### 题目大意
在 $n$ 个节点的无向图中，最多添加几条无向边，并保证编号为 $1$ 和 $2$ 节点路径条数大于等于 $5$。

数据范围：$1 \le n \le 4\times 10^4,1 \le m \le 1\times10^6$。
### 大致思路
虽然题目中提到了最短路，但和最短路算法没什么关系，考虑贪心，因为不存在节点数小于 $4$ 的路径，所以在只考虑最短路径的情况下从 $1$ 到 $2$ 的路径可以分为四个层。

分别是：离 $1$ 节点的最短路为 $1$ 的、离 $1$ 节点的最短路为 $2$ 的、离 $2$ 节点的最短路为 $1$ 的、离 $2$ 节点的最短路为 $2$ 的。

实际就是这样：

![](https://cdn.luogu.com.cn/upload/image_hosting/vdw9nxud.png)

四个集合间的点只能与相邻的点链接，因为这样就会缩短 1、2 间的距离。

先不考虑原始图除这四个点以外的点。其实很容易算出满足以上条件的最多连边：设集合 $1\sim4$ 的节点数量为：$n1,n2,n3,n4$。易得总边数 $M$ 为：

$$M=n1+\frac{(n1-1)\times n1}{2}+n1\times n2+\frac{(n2-1)\times n2}{2}+n2\times n3+\frac{(n3-1)\times n3}{2}+n3\times n4+\frac{(n4-1)\times n4}{2}+n4$$

用函数统计总边数的代码：
```cpp
int cal(int a,int b,int c,int d){
	return a+a*(a-1)/2+a*b+b*(b-1)/2+b*c+c*(c-1)/2+c*d+d*(d-1)/2+d;
}
```
答案就是 $M$ 减去已有的边 $m$。

### 细节

除这四个集合外的其他点怎么处理？会发现这些点一定来自 2、3 集合，并且也只能链接 2、3 集合（比较好想就不证了）。满足这个条件的点我们可以划分到 2、3 集合中的任意一个。因为 2、3 集合本身可以相互连边，并且集合间的点可以相互连边。所以游离的节点可以被划分到两个集合中。

当时课上的思路是列举每个游离的节点的个数，将其分为两份分别放到 2、3 节点中然后统计最大值就可以 AC 了。

具体代码：
```cpp
for(int i=0;i<=rst;i++){//rst为游离的节点数
	ans=max(ans,cal(t[1],t[2]+i,t[3]+rst-i,t[4]));
}
```
但是，~~上英语课的时候~~突然想到，不管划分到 2、3 哪个集合中，在这两个集合内所作出的贡献都是相同的，仅有的差异是对集合 1、4 添加边数的不同。相邻的集合中的点越多，所作出的贡献越大，所以把游离的点都加到 1、4 中点数最多的集合中计算就好了。
### 代码
```cpp
#include<bits/stdc++.h>
#define Xuanbo return 0
using namespace std;
const int N=4e4+4;
vector<int> g[N],c1,c4;
int n,m,ans;
int c[N];//节点被分到的层
int t[5];//集合i中点的个数
int rst;//游离点的数量
int cal(int a,int b,int c,int d){
	return a+a*(a-1)/2+a*b+b*(b-1)/2+b*c+c*(c-1)/2+c*d+d*(d-1)/2+d;
}
int main(){
	cin>>n>>m;
	for(int i=1;i<=m;i++){
		int u,v;cin>>u>>v;
		g[u].emplace_back(v);
		g[v].emplace_back(u);
	}
	for(int u:g[1]){
		c[u]=1;
		for(int v:g[u])if(!c[v]&&v!=1)c[v]=2;
	}
	for(int u:g[2]){
		c[u]=4;
		for(int v:g[u])if(!c[v]&&v!=2)c[v]=3;
	}
	for(int i=3;i<=n;i++){
		if(c[i])t[c[i]]++;
		else rst++;
	}
	if(t[4]>t[1])cout<<cal(t[1],t[2],t[3]+rst,t[4])-m;
	else cout<<cal(t[1],t[2]+rst,t[3],t[4])-m;
	Xuanbo;
}
```
~~求点赞~~
