我们考虑球的状态。有两种。目前在自由滑行或在人脚下。

考虑每一步球可以怎么做。

* 如果他在自由滑行，那么可以向相同方向走一步（其实可以只考虑上下，左右两种移动情况），疲劳度我们延迟计算，那么分担到这里疲劳度就是 $A$；
* 如果他在自由滑行，那么可以在这个位置停下来，转换到在人脚下的状态。此时可以看作要喊一个人过来踢它。疲劳度为 $d_{pos}\times c$，其中 $d_{pos}$ 表示距离 $pos$ 位置最近的人距离该位置的距离。
* 如果他在人脚下，那么可以随意向任意方向走一步。这步的疲劳度是 $C$。
* 如果他在人脚下，那么可以从这个位置开始滑行，也就是转换到自由滑行状态。这步的疲劳度是 $B$。

对所有位置的三种情况进行图论建模，跑一遍最短路即可。总复杂度 $O(N+WH(\log W+\log H))$。

```cpp
#include <bits/stdc++.h>
#define int long long
#define s(i,j) ((i-1)*w+j)
using namespace std;
vector<pair<int,int>> vc[1000005];
int dist[505][505],f[1000005],vis[1000005];
signed main(){
	memset(dist,1,sizeof(dist));
	int h,w; cin>>h>>w; h++,w++;
	int a,b,c; cin>>a>>b>>c;
	int n; cin>>n;
	memset(f,1,sizeof(f));
	priority_queue<pair<int,int>,vector<pair<int,int>>,greater<pair<int,int>>> pq;
	int s,t;
	for(int i=1;i<=n;i++){
		cin>>s>>t;
		s++,t++;
		dist[s][t]=0;
		if(i==1) f[s(s,t)]=0,pq.push(make_pair(0,s(s,t)));
	}
	for(int i=1;i<=h;i++){
		for(int j=1;j<=w;j++){
			dist[i+1][j]=min(dist[i][j]+1,dist[i+1][j]);
			dist[i][j+1]=min(dist[i][j]+1,dist[i][j+1]);
		}
	}
	for(int i=h;i>=1;i--){
		for(int j=w;j>=1;j--){
			dist[i-1][j]=min(dist[i][j]+1,dist[i-1][j]);
			dist[i][j-1]=min(dist[i][j]+1,dist[i][j-1]);
		}
	}
	for(int i=1;i<=h;i++){
		for(int j=1;j<=w;j++){
			vc[s(i,j)+h*w].push_back(make_pair(s(i,j),dist[i][j]*c));
			vc[s(i,j)+2*h*w].push_back(make_pair(s(i,j),dist[i][j]*c));
			vc[s(i,j)].push_back(make_pair(s(i,j)+h*w,b));
			vc[s(i,j)].push_back(make_pair(s(i,j)+2*h*w,b));
		}
	}
	for(int i=1;i<=h;i++){
		for(int j=1;j<w;j++){
			vc[s(i,j)].push_back(make_pair(s(i,j+1),c));
			vc[s(i,j+1)].push_back(make_pair(s(i,j),c));
			vc[s(i,j)+h*w].push_back(make_pair(s(i,j+1)+h*w,a));
			vc[s(i,j+1)+h*w].push_back(make_pair(s(i,j)+h*w,a));
		}
	}
	for(int i=1;i<h;i++){
		for(int j=1;j<=w;j++){
			vc[s(i,j)].push_back(make_pair(s(i+1,j),c));
			vc[s(i+1,j)].push_back(make_pair(s(i,j),c));
			vc[s(i,j)+2*h*w].push_back(make_pair(s(i+1,j)+2*h*w,a));
			vc[s(i+1,j)+2*h*w].push_back(make_pair(s(i,j)+2*h*w,a));
		}
	}
	while(!pq.empty()){
		int now=pq.top().second; pq.pop();
		if(vis[now]) continue; vis[now]=1;
		for(auto v:vc[now]){
			if(f[v.first]>f[now]+v.second){
				f[v.first]=f[now]+v.second;
				pq.push(make_pair(f[v.first],v.first));
			}
		}
	}
	cout<<f[s(s,t)];
	return 0;
}
```
