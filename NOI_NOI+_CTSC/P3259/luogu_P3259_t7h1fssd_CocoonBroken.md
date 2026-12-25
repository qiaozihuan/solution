背景：

放在训练里的压轴题，一道分层图~~难~~好题，这真把作者卡了好久，~~但为什么会放在树上差分的训练里？~~

题意：

有 $n$ 个点 $m$ 条边，车能开 $limit$ 长的时间，及加油所花时间 $cost$。$n$ 个点包括起点，终点，加油站和其他地方，有些地方可能有红绿灯，有些没有。求在经过不超过 $k$ 个红绿灯的情况下从起点到终点花费的最短时间。

思路：

题目中有很多的输入是无用信息，注意辨别（应该没人和作者一样记录这么多没用的信息吧）。

很明显是分层图最短路，从不超过 $k$ 个红绿灯以及车能行驶的时长就可以体现出。如果没写过分层图，建议看看[这题
](https://www.luogu.com.cn/problem/P4568)。

考虑建红绿灯的分层图，经过 $k$ 个红绿灯就是第 $k$ 层图。然后，我们可以发现，在这些点中，除了起点终点，只有加油站是有用的，其它的点是没有用的。所以我们可以记录下加油站，这样以每个加油站为起点求最短路，对于其他的加油站的每一层的点，能在行驶时长范围内跑到的点，就连接一条边建出新图。

还要计算红绿灯的平均等待时间。

设红灯时长为 $rt$，绿灯时长为 $gt$，到达红绿灯的时间为 $x$，则 $0 \le x \le rt+gt$。

等待时间分两种情况：
1. $0 \le x \lt rt$，也就是红灯，等待时间为 $rt-x$；
2. $rt \le x \le rt+gt$，也就是绿灯，等待时间为 $0$。

那么期望等待时间为 $\frac{rt-x}{rt+gt}$。

可以用函数图像解，设函数 $y=\frac{rt-x}{rt+gt}$，我们要求 $x$ 轴，$y$ 轴和函数图像围成的三角形面积。

不难计算，与 $y$ 轴相交的点为 $(0,\frac{rt}{rt+gt})$，与 $x$ 轴相交的点坐标为 $(rt,0)$。三角形面积就为 $\frac{1}{2} \times rt \times \frac{rt}{rt+gt} = \frac{rt^2}{2 \times (rt+gt)}$。

直接把这个值加到对应的边上就行了。

代码：
```cpp
#include<bits/stdc++.h>
#define int long long
using namespace std;
#define IOS ios::sync_with_stdio(false);cin.tie(0);cout.tie(0)
const int N=1e6+5,M=2e6+5;
int n,m,k,limit,cost;
int Start,End;
inline int where(string x){
	if(x=="start")return 1;
	if(x=="end")return 2;
	int len=x.size();
	for(int i=0;i+2<len;i++){
		if(x[i]=='g'&&x[i+1]=='a'&&x[i+2]=='s')return 3;
	}return 4;
}map<string,int>nid;
struct node{
	int x,y;
	double Time;
};
double rd[N];
vector<int>Gas;
int sid[15][N];
bool vis[N];
struct pq{
	double w;
	int x;
	bool operator<(const pq a)const{
		return w>a.w;
	}
};
struct{
	vector<node>g[N];
	double dis[N];
	bool vis[N];
	void dijkstra(int start){
		for(int i=1;i<N;i++){
			vis[i]=false;
			dis[i]=INT_MAX;
		}
		dis[start]=0;
		priority_queue<pq>q;
		q.push(pq{0,start});
		while(!q.empty()){
			int x=q.top().x;
			q.pop();
			if(vis[x])continue;
			vis[x]=true;
			int len=g[x].size();
			for(int i=0;i<len;i++){
				int y=g[x][i].y;
				if(dis[y]>dis[x]+g[x][i].Time){
					dis[y]=dis[x]+g[x][i].Time;
					q.push(pq{dis[y],y});
				}
			}
		}
		
	}
}G,GG;
signed main(){
	IOS;
	cin>>n>>m>>k>>limit>>cost;
	for(int i=0;i<=k;i++)
		for(int j=1;j<=n;j++)
			sid[i][j]=i*n+j;
	for(int i=1;i<=n;i++){
		string name;
		double rt,gt;
		cin>>name>>rt>>gt;
		int Pla=where(name);
		nid[name]=i;
		if(Pla<4)Gas.push_back(i);
		if(name=="start")Start=i;
		if(name=="end")End=i;
		if(rt)rd[i]=rt*rt/((rt+gt)*2.0);
	}
	for(int i=1;i<=m;i++){
		string start,eend,name;
		double Time;
		cin>>start>>eend>>name>>Time;
		int x=nid[start];
		int y=nid[eend];
		double w=Time;
		if(rd[y]!=0){
			for(int j=0;j<k;j++){
				int sx=sid[j][x],ex=sid[j+1][y];
				G.g[sx].push_back(node{sx,ex,w+rd[y]});
			}
		}else{
			for(int j=0;j<=k;j++){
				int sx=sid[j][x],ex=sid[j][y];
				G.g[sx].push_back(node{sx,ex,w});				
			}
		}
		
		swap(x,y);
		
		if(rd[y]!=0){
			for(int j=0;j<k;j++){
				int sx=sid[j][x],ex=sid[j+1][y];
				G.g[sx].push_back(node{sx,ex,w+rd[y]});
			}
		}else{
			for(int j=0;j<=k;j++){
				int sx=sid[j][x],ex=sid[j][y];
				G.g[sx].push_back(node{sx,ex,w});				
			}
		}
	}
	int len=Gas.size();
	for(int i=0;i<len;i++){
		int x=Gas[i];
		G.dijkstra(sid[0][x]);
		for(int j=0;j<len;j++){
			if(i==j)continue;
			int y=Gas[j];
			int Tim=(x==Start||x==End?0:cost);
			for(int I=0;I<=k;I++){
				if(G.dis[sid[I][y]]>limit)continue;
				for(int J=0;I+J<=k;J++){
					int xx=sid[J][x];
					int yy=sid[I+J][y];
					double ww=G.dis[sid[I][y]]+Tim;
					GG.g[xx].push_back(node{xx,yy,ww});
				}
			}
		}
	}
	GG.dijkstra(sid[0][Start]);
	double ans=INT_MAX;
	for(int i=0;i<=k;i++){
		ans=min(ans,GG.dis[sid[i][End]]);
	}
	printf("%.3lf",ans);
	return 0;
}
```
[提交记录](https://www.luogu.com.cn/record/209155661)。
