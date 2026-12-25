# 洛谷 P9327
## 一道进阶的图论题
### 题目分析
显然这个题是一道图论题，题目给了一张大图，我们要在大图中维护一个小图，使得大图只保留这些边后任意两点间的最短路长度不变同时费用和最小。
### 情况 1
如果两个点只有唯一的最短路，那么显然要保留这条路。

对于 Subtask 1 $l_i=0$，那么显然我们只用求最短路，选择 $c_i$ 最小的路径，这题退化为一道最小生成树。
### 情况 2

对于 Subtask 2 在任何一对十字路口之间最多只有一条路，这句话翻译一下就是考虑整体对待十字路口求解，但是仍然只有部分分。

### 情况 3（正解）
这是一道有重边的题，我们先想办法处理重边，显然我们可以仿照 tarjan 的办法，对边上进行 `xor` 运算，若值为 $1$ 则说明我们需要特殊处理。

我们可以令端点 $x \to y$ 之间有最优的边集为 $p$，显然对于边集中的单个边 $p_i$ 不妨令其端点为 $u \to v$，我们删掉这条边，再跑一遍 $u \to v$ 的最短路，若最短路值不变或更小则说明这么改变是可取的。

具体的，我们可以把价值排序，显然我们取价值最大的删去就是最优解。若两个点不联通我们考虑直接加入边（显然我们不可能让这个图不联通），若两个点有多个联通的边则说明我们需要删去价值最大的那个边，然后按上述方法处理，总复杂度为:

$$O(m \times n \times \log m + m \times \log m)$$

### 参考代码

```cpp
//-std=c++14 
#include<bits/stdc++.h>
#define int long long//十年oi一场空，不开long long见祖宗 
using namespace std;
int n,m,father[500005],dis[500005],vis[500005],ans;//宏定义，学过图论应该都看得懂在干什么 
const int inf=1e12;
vector<pair<int,int> > to[500005];//边集 
priority_queue<pair<int,int> > q;//堆优化 
struct edge{
	int x,y,l,c;
}e[500005];//链式前向星存图，也可vector 
int cmp(edge x,edge y){//升序排序cmp，当然也可降序，不过需要取出末位 
	return x.l==y.l?x.c<y.c:x.l<y.l;
}
int find(int x){ 
	return x==father[x]?x:father[x]=find(father[x]);
}
bool query(int x,int y,int z){//判断情况2 
	for(int i=1;i<=n;i++){
		dis[i]=inf;
		vis[i]=0;
	}
	while(!q.empty()){
		q.pop();
	}
	q.push(make_pair(-(dis[x]=0),x));
	while(!q.empty()){
		int x=q.top().second;
		q.pop();
		if(vis[x]){
			continue;
		}
		vis[x]=1;
		for(auto it:to[x]){
			if(!vis[it.first]&&dis[it.first]>dis[x]+it.second){
				dis[it.first]=dis[x]+it.second;
				q.push(make_pair(-dis[it.first],it.first));
			}
		}
	}
	return z<dis[y];//求出的最短路是否小于初始的最短路 
}
signed main(){
    scanf("%lld%lld",&n,&m);
    for(int i=1;i<=m;i++){
    	scanf("%lld%lld%lld%lld",&e[i].x,&e[i].y,&e[i].l,&e[i].c);
	}
	for(int i=1;i<=n;i++){
		father[i]=i;
	}
	sort(e+1,e+m+1,cmp);//快速排序，在ccf老爷机上面跑可能需要稳定版的 
	for(int i=1;i<=m;i++){
		auto it=e[i];
		if(find(it.x)^find(it.y)){//判断重边 
			father[find(it.x)]=find(it.y);
			ans+=it.c;//只有一条就直接加入 
			to[e[i].x].push_back(make_pair(e[i].y,e[i].l));
			to[e[i].y].push_back(make_pair(e[i].x,e[i].l));
		}
		else if(query(it.x,it.y,it.l)){//否则找到他们中较小的那个 
			ans+=it.c;
			to[e[i].x].push_back(make_pair(e[i].y,e[i].l));
			to[e[i].y].push_back(make_pair(e[i].x,e[i].l));
		}
	}
	printf("%lld\n",ans);//完结撒花 
	return 0;
} 
```
