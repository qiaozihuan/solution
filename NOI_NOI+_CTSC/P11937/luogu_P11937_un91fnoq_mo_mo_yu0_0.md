考场做法。

考虑一个点到终点的策略，由于只有传送存在期望，也就是说移动显然可以定策略。

第一种策略就是直接走到终点，写个 bfs 就可以了，期望就是 $dis[i][j]$。第二种是考虑从当前点进入一个白点的最小移动次数为 $cost_{i,j}$，那么可以先走到白点，接着在某个时刻停止传送，直接走到终点。

考虑当前我们在一个白点，那么进入白点的花费只能是 $1$ 或者 $2$。如果相邻点是白色花费就是 $1$，否则直接来回就是 $2$。

你发现我们最终的策略一定是对于一个白色点集 $S$，补集为 $T$，下车跑路。剩下的接着传送。考虑期望次数为 $E$，则 $\displaystyle E=\frac{(\sum_{(i,j)\in S}dis_{i,j})+\sum_{(i,j)\in T}(cost_{i,j}+P)}{n}$。解出来就是 $\displaystyle P=\frac{\sum_{(i,j)\in S} dis_{i,j}+ \sum_{(i,j)\in T} cost_{i,j}}{k}$，其中 $k$ 为 $S$ 的大小。

考虑现在 $k$ 增加一个，我们可以选择把一个点从 $cost$ 的贡献变为 $dis$ 的贡献。那么我们直接按照 $dis-cost$ 排序，枚举 $k$ 的大小一个一个选就可以了。

最后记得加上从 $(1,1)$ 跑到最近的白色点的距离，直接 dp 即可。

```c++
#include<bits/stdc++.h>
#define int long long
#define pll pair<int,int>
using namespace std;

namespace Firefly{

	int n,m;
	const int N=1010;
	const int INF=0x3f3f3f3f3f3f3f3f;
	char ch[N][N];
	int dis[N][N];
	bool vis[N][N];
	int dx[]={1,-1,0,0};
	int dy[]={0,0,-1,1};
	bool check(int x,int y){
		if(ch[x-1][y]=='B')return true;
		if(ch[x+1][y]=='B')return true;
		if(ch[x][y-1]=='B')return true;
		if(ch[x][y+1]=='B')return true;
		return false;
	}	
	struct frac{
		int x,y;
		bool operator <(const frac& B)const{
			return (__int128)x*B.y<(__int128)B.x*y;
		}
	};
	struct node{
		int x,y;		
		bool operator <(const node& B)const{
			return dis[x][y]+check(x,y)<dis[B.x][B.y]+check(B.x,B.y);
		}
	};
	
	void main(){
		cin>>n>>m;
		for(int i=0;i<=n+1;i++)
		for(int j=0;j<=m+1;j++)
		ch[i][j]=0,vis[i][j]=0;
		for(int i=1;i<=n;i++)
		for(int j=1;j<=m;j++)
		cin>>ch[i][j];
		for(int i=1;i<=n;i++)
		for(int j=1;j<=m;j++)
		dis[i][j]=INF;
		dis[n][m]=0;
		queue<pll>q;
		q.push({n,m});
		while(!q.empty()){
			int x=q.front().first,y=q.front().second;
			q.pop();
			if(vis[x][y])continue;
			vis[x][y]=1;
			if(ch[x][y]=='B')continue;
			for(int k=0;k<4;k++){
				int xx=x+dx[k];
				int yy=y+dy[k];
				if(!ch[xx][yy])continue;
				if(dis[x][y]+1<dis[xx][yy]){
					dis[xx][yy]=dis[x][y]+1;
					q.push({xx,yy});
				}
			}
		}
		vector<node>vec;
		for(int i=1;i<=n;i++)
		for(int j=1;j<=m;j++)
		if(ch[i][j]=='B')vec.push_back((node){i,j});
		if(vec.empty()){
			cout<<dis[1][1]<<"/"<<1<<'\n';
			return;
		}
		frac tmp={dis[1][1],1};
		int cnt=0;
		sort(vec.begin(),vec.end());
		int sum=0;
		frac minx={INF,1}; 
		int g=0;
		for(auto i:vec){
			g+=(check(i.x,i.y)?1:2);
		}
		for(auto i:vec){
			++cnt;
			if(dis[i.x][i.y]==INF)break;
			sum+=dis[i.x][i.y];
			g-=(check(i.x,i.y)?1:2);
			minx=min(minx,(frac){sum+g,cnt});
		}
		for(int i=1;i<=n;i++)
		for(int j=1;j<=m;j++)
		dis[i][j]=INF;
		for(int i=1;i<=n;i++)
		for(int j=1;j<=m;j++){
			if(i==1&&j==1){
				dis[i][j]=0;
				continue;
			}
			if(ch[i-1][j]=='C')dis[i][j]=min(dis[i][j],dis[i-1][j]+1);
			if(ch[i][j-1]=='C')dis[i][j]=min(dis[i][j],dis[i][j-1]+1);
		}
		int mindis=INF;
		for(int i=1;i<=n;i++)
		for(int j=1;j<=m;j++)
		if(ch[i][j]=='B')mindis=min(mindis,dis[i][j]);
		minx.x+=minx.y*mindis;
		minx=min(minx,tmp);
		int d=__gcd(minx.x,minx.y);
		minx.x/=d,minx.y/=d;
		cout<<minx.x<<"/"<<minx.y<<'\n';
	}
}
signed main(){
	freopen("path.in","r",stdin);
	freopen("path.out","w",stdout);
	ios::sync_with_stdio(false);
	cin.tie(0),cout.tie(0);
	int T;cin>>T;
	while(T--)
	Firefly::main();
	return 0;
}
```
