注意力惊人…？

我们不妨就求出每一个点变成 $0$ 的时刻，记为 $t_{i,j}$，那么边界上的点由于靠着高度为 $0$ 的点，它的答案为：$\lceil\frac{a_{i,j}}{w}\rceil$。

对于一个点，我们分析它被侵蚀的过程，如果存在一个点的水位与它相差超过 $w$，那么它就会被减少 $w$，否则，它最低也只能变成和它周围相邻格子水位的最小值。如果一个格子与周围格子相差 $<w$，那么它会随着旁边格子不断降低，且由于旁边格子每次降低不会超过 $w$，该格子会一直随着旁边的格子降低，那么，在旁边格子变成 $0$ 水位的下一天，这个格子也会变成 $0$。这里注意两种特殊情况，一种是永远也没有追上，即下界 $\lceil\frac{a_{i,j}}{w}\rceil$，还有当前位置高度为 $0$，此时有旁边一个格子水位为 0 之后该格子的水位也变成了 $0$，不需要等待侵蚀的下一次下雨。总结一下：$t_{i,j} = \max(\min\limits_{|i-x|+|j-y| = 1}{t_{x,y}}+[a_{i,j}\ne0],\lceil\frac{a_{i,j}}{w}\rceil)$。

这个的求法需要先观察到边界上的点已经确定，而转移与图论的最短路是类似的，由于对于转移取最小，dijkstra 算法是成立的，只是点权有下界。

code：

```cpp
#include<bits/stdc++.h>
#define ll long long
using namespace std;
const int N = 25;
int n,m;ll a[N][N],w,dis[N][N];
struct dot{
	int x,y;ll z;
	bool operator<(const dot &b)const{return z>b.z;} 
};
int dx[] = {0,0,1,-1},dy[] = {1,-1,0,0};
bool check(int x,int y){
	if(x<1 || y<1 || x>n || y>m)return false;
	return true;
}
bool vis[N][N];
void solve(int id){
	cin >> n >> m >> w;
	memset(dis,0x3f,sizeof(dis));
	memset(vis,0,sizeof(vis));
	priority_queue<dot> q;
	for(int i=1;i<=n;++i)
		for(int j=1;j<=m;++j){
			cin >> a[i][j];
			if(i == 1|| j == 1 || i==n || j==m){
				q.push({i,j,(a[i][j]+w-1)/w}); 
				dis[i][j] = (a[i][j]+w-1)/w;
			}
		}
	while(!q.empty()){
		dot now = q.top();q.pop();
		int x = now.x,y=now.y;
		if(vis[x][y])continue;
		vis[x][y] = 1;
		for(int i=0;i<4;++i){
			int nx = x + dx[i],ny = y + dy[i];
			if(check(nx,ny)){
				ll val = max((a[nx][ny]+w-1)/w,dis[x][y]+(a[nx][ny] > 0));
				if(dis[nx][ny] > val){
					dis[nx][ny] = val;
					q.push({nx,ny,dis[nx][ny]});
				}
			}
		}
	}
	ll ans = 0;
	for(int i=1;i<=n;++i)
		for(int j=1;j<=m;++j)
			ans = max(ans,dis[i][j]);
	cout<<"Case #"<<id<<": "<<ans<<"\n";
}
int main(){
	ios::sync_with_stdio(false);
	cin.tie(0);cout.tie(0);
	int _,c=0;cin >> _;
	while(_--){
		solve(++c);
	} 
	return 0;
}
```
