update on 2026.1.2：改了几个错别字。

[这篇文章](https://www.luogu.com.cn/article/8ecgnfju)的证明确实详细，但是其中的线性函数对于我来说比较难理解，遂写篇有更详细证明的**完整题解**。

[广告](https://www.cnblogs.com/lewisak)。

## 题目大意

给定一张带边权网格图有向图，但是 $u\to v$ 和 $v\to u$ 都有边而且边权不一样，定义一条边的代价是其两边点填的数之差乘边权后对 $0$ 取 $\max$，求最小边权和。

## 题解

定义：连通块为**高度相同**的**相邻**点组成的**极大连通子图**。

首先对于所有高度小于 $0$ 的点，全把它们补成 $0$ 显然更优，因为它们本身的贡献就被减没了，而大于 $0$ 的点在调整前后都大于等于它们，贡献只减不增，对于大于 $1$ 的同理。

接下来我们就把所有的高度缩减在了 $[0,1]$ 中，接下来证明有一种最优方案是让所有的点压成一个 $0$ 的连通块一个 $1$ 的连通块。

我们不断找到一个高度最小的**不含左上角**的连通块，显然除非现在只有 $0,1$ 两种高度的点并且都挤成了两个连通块，那么这个连通块也**不含右下角**。

* 当这个连通块**与左上角的连通块相邻**，那么我们它的一种不劣调整策略是让它的高度改为与之相邻的**不包含左上角**的最低连通块的高度**或**将其高度改为 $0$。

  证明：观察下图（我们将原图的点转换为方格，线转换为方格之间的线以便于思考）：

  ![](https://cdn.luogu.com.cn/upload/image_hosting/1d481o6i.png)

  其中格子上的数字/字母表示这个格子的高度，**黄色**格子是左上角的连通块，**红色**格子是我们找到的高度最小的不含左上角的连通块，**橙色**格子是与之相邻的不包含左上角的最低连通块，**绿色**格子是与红色相邻的非橙色/黄色格子。

  因为这个图上面画边权比较的麻烦，我们这里设从黄色格子到红色格子的边权和为 $a$，从红色格子到橙/绿格子的边权和为 $b$，（注意这里设的边都是从低到高的边）那么有：

  * 把红色格子高度改为 $y$ 的贡献是：对于橙/绿色格子（$>x$）减少了 $(y-x)\times b$，对于黄色格子（$<x$）增大了 $(y-x)\times a$，整理后的最终贡献是 $(y-x)\times(a-b)$。

  * 把红色格子高度改为 $0$ 的贡献是：对于橙/绿色格子（$>x$）增大了 $x\times b$，对于黄色格子 （$<x$）减小了 $x\times a$，整理后的最终贡献是 $x\times(b-a)$。

  那么这个时候注意到由于 $y>x>0$，所以只要我们当 $a>b$ 时把红色格子高度改为 $0$，否则改为 $y$，我们选择的方案就一定时不劣的，所以红色格子**一定有**一种不劣调整策略是让它的高度改为 $y$ **或**将其高度改为 $0$，结论证毕。

* 当这个连通块**不与左上角的连通块相邻**，我们将这个连通块中所有点的高度都调整为与之相邻的最低连通块的高度（就是上图中的 $y$），注意到因为此时别的连通块对比它改前改后都是比它高的，所以贡献只减不增。

诶这个时候我们发现无论此时的情况如何都能有一种不劣的调整方案来**减少连通块数量**，直到所有的点都是 $0$ 或 $1$ 且已经挤成了两个连通块，于是一定有一种最优方案是让所有的点满足上述情况。

这个时候可能还有人觉得这个有点像贪心，似乎调整只能满足对于当前的不劣，**但是**考虑到我们随意选择另外一种最优调整策略，它都能通过不断不劣的调整成为只有左上和右下所在的两个连通块的情况。

接下来有了这个性质后就简单了，注意到 $0$ 与 $1$ 的分界处会带来边权的贡献，而 $0$ 和 $1$ 的分界绝对会把从左上到右下的所有路径切断，这就是一个最小割模型了，但是这个数据范围不允许裸跑，考虑优化。

题目给的图显然是一个平面图，我们不难想到把其转换为对偶图。

也就是：

![](https://cdn.luogu.com.cn/upload/image_hosting/ra22f1xv.png)

## 代码

```cpp
#include<bits/stdc++.h>
#define int long long
using namespace std;
namespace kong{bool st;}
namespace zhu{
int tot,head[300300],n,s,t,dis[300300],vis[300300];
struct yyy{
	int id,v;
	bool operator <(const yyy &a)const{
		return v>a.v;
	}
};
priority_queue<yyy>q;
struct{
	int nxt,to,w;
}e[3001000];
void add(int u,int v,int w){
	e[++tot]={head[u],v,w};
	head[u]=tot;
	return;
}
int dij(){
	memset(dis,0x3f,sizeof dis);
	q.push({s,0});
	dis[s]=0;
	while(!q.empty()){
		int x=q.top().id;
		q.pop();
		if(vis[x]) continue;
		vis[x]=1;
		for(int i=head[x];i;i=e[i].nxt){
			int v=e[i].to;
			if(dis[x]+e[i].w<dis[v]){
				dis[v]=dis[x]+e[i].w;
				q.push({v,dis[v]});
			}
		}
	}
	return dis[t];
}
int id(int x,int y){
	return (x-1)*(n+1)+y;
}
string main(){
	cin>>n;
	s=id(n+1,n+1)+1,t=s+1;
	for(int i=1;i<=n+1;i++){
		for(int j=1;j<=n;j++){
			int x;
			cin>>x;
			if(i==1){
				add(s,id(i,j),x);
			}
			else if(i==n+1){
				add(id(n,j),t,x);
			}
			else{
				add(id(i-1,j),id(i,j),x);
			}
		}
	}
	for(int i=1;i<=n;i++){
		for(int j=1;j<=n+1;j++){
			int x;
			cin>>x;
			if(j==1){
				add(id(i,j),t,x);
			}
			else if(j==n+1){
				add(s,id(i,n),x);
			}
			else{
				add(id(i,j),id(i,j-1),x);
			}
		}
	}
	for(int i=1;i<=n+1;i++){
		for(int j=1;j<=n;j++){
			int x;
			cin>>x;
			if(i==1){
				add(id(i,j),s,x);
			}
			else if(i==n+1){
				add(t,id(n,j),x);
			}
			else{
				add(id(i,j),id(i-1,j),x);
			}
		}
	}
	for(int i=1;i<=n;i++){
		for(int j=1;j<=n+1;j++){
			int x;
			cin>>x;
			if(j==1){
				add(t,id(i,j),x);
			}
			else if(j==n+1){
				add(id(i,n),s,x);
			}
			else{
				add(id(i,j-1),id(i,j),x);
			}
		}
	}
	cout<<dij()<<'\n';
	return "dij 真能快吗？";
}
}
namespace kong{bool ed;double MB(){return (&st-&ed)/1048576.0;}}
signed main(){
	cerr<<zhu::main()<<"\n"<<kong::MB();
	return 0;
}
```
