先猜一发结论：**答案所对应的各个城市的海拔高度一定是左上角延申出来一堆联通的 $0$，右下角延申出来一堆联通的 $1$。**

接下来证明为什么是这样。

先证明答案的方案中为什么只有 $0$ 和 $1$。

对于当前任意一种有城市的海拔大于 $1$ 的方案，总是存在一种方案的总体力和小于等于当前方案的总体力和，这个方案可以通过将当前方案所有海拔最高的城市的海拔减去一得到。

现在证明答案的方案为什么是左上角延申出来一堆联通的 $0$，右下角延申出来一堆联通的 $1$。

如果联通的 $0$ 中出现了一个 $1$ 且这个 $1$ 不与其它 $1$ 联通，那么可以将这个 $1$ 改为 $0$，总体力和是小于等于之前的。

反之同理。

于是题意转化为**将整个图通过砍掉一定数量的边，使得从左上角无法走到右下角，求砍掉边的最小权值和。**

也就是有向图最小割。

数据规模很大，注意到图是平面图，根据平面图最小割等于对偶图最短路定理，可以转成对偶图使用 Dijkstra 算法，时间复杂度 $O(n^2\log n^2)$。

关于这个定理这里不再阐述，可以参考这个[板子题的题解](/problem/P4001)和这个[博客](https://www.cnblogs.com/llmmkk/p/15566132.html)。

由于这是有向图，注意建边方向。

码：

```cpp
#include<bits/stdc++.h>
using namespace std;
const int MaxN=500,MaxM=255000,s=1,t=2,Inf=1e8;
int n;
int GetID(int x,int y){return (x-1)*n+y+2;}
vector<pair<int,int> >g[MaxM+1];
int dis[MaxM+1];
bool vst[MaxM+1];
void Dijkstra(int st){
	priority_queue<pair<int,int>,vector<pair<int,int>>,greater<>>q;
	for(int i=1;i<=n*n+2;i++)dis[i]=Inf,vst[i]=false;
	dis[st]=0;
	q.emplace(0,st);
	while(!q.empty()){
		int u=q.top().second;
		q.pop();
		if(vst[u])continue;
		vst[u]=true;
		for(auto&pi:g[u]){
			int v=pi.first,d=pi.second;
			if(dis[u]+d<dis[v]){
				dis[v]=dis[u]+d;
				if(!vst[v])q.emplace(dis[v],v);
			}
		}
	}
}
void Solve(){
	cin>>n;
	n++;
	for(int i=1;i<=n;i++){
		for(int j=1;j<=n-1;j++){
			int val,a=(i==1)?s:GetID(i-1,j),b=(i==n)?t:GetID(i,j);
			cin>>val;
			g[a].emplace_back(b,val);
		}
	}
	for(int i=1;i<=n-1;i++){
		for(int j=1;j<=n;j++){
			int val,a=(j==1)?t:GetID(i,j-1),b=(j==n)?s:GetID(i,j);
			cin>>val;
			g[b].emplace_back(a,val);
		}
	}
	for(int i=1;i<=n;i++){
		for(int j=1;j<=n-1;j++){
			int val,a=(i==1)?s:GetID(i-1,j),b=(i==n)?t:GetID(i,j);
			cin>>val;
			g[b].emplace_back(a,val);
		}
	}
	for(int i=1;i<=n-1;i++){
		for(int j=1;j<=n;j++){
			int val,a=(j==1)?t:GetID(i,j-1),b=(j==n)?s:GetID(i,j);
			cin>>val;
			g[a].emplace_back(b,val);
		}
	}
	Dijkstra(s);
	cout<<dis[t];
}
int main(){
	ios::sync_with_stdio(false);
	cin.tie(0);
	Solve();
	return 0;
}
```
