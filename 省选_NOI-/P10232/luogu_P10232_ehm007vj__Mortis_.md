[P10232 \[COCI 2023/2024 #4\] Roboti](https://www.luogu.com.cn/problem/P10232)

注意到 $n, m \le 10^6$，因此对所有点建图是不可能的。我们可以把所有转向点提取出来建图。注意状态需要加一维表示方向，比如用 $(u, d)$ 表示在转向点 $u$，上一步的方向是 $d$。

此时，其他点位于转向点之间的路径上（也有可能不在，即该点的行或列中无转向点，需要特判）。

我们可以发现，对于每个点，它的入度和出度均为 $1$。换句话说，整张图一定由若干个环构成。

如何求出环上两点间的距离？对于每个环，任选其中一点 $i$，预处理出环中 $i$ 到每个点之间的距离。设 $i$ 到点 $u$ 和点 $v$ 的距离分别为 $d_u, d_v$，环的大小为 $s$，则 $u$ 与 $v$ 之间的距离为 $(d_v - d_u + s) \bmod s$。

在处理询问时，枚举第一步和最后一步的方向，找到离起点和终点最近的转向点，求这两个转向点在环上的距离即可（如果这两个转向点不在同一环上则无解）。

注意有一些需要特判的地方，具体可以看代码注释。

:::success[code]
```cpp line-numbers
#include<bits/stdc++.h>
using namespace std;
typedef long long ll;
const int N=1e6+10,INF=0x3f3f3f3f,dx[4]={-1,0,1,0},dy[4]={0,1,0,-1};
char dir;
int n,m,k,q,MaxX,MaxY,X[N],Y[N],D[N];//D -1:左转 1:右转 
int id[N][4],sz[N],cnt,dist[N][4];
vector<pair<int,int>>R[N],C[N];
int get_next(int x,int y,int d){//求点(x,y)在方向 d 上的下一个点      d 0:上 1:右 2:下 3:左 
	if(d==0){
		if(!C[y].size())return -1;//该列无转向点的情况 
		auto pos=lower_bound(C[y].begin(),C[y].end(),make_pair(x,-INF));
		if(pos==C[y].begin())pos=C[y].end();//处理跨越边界情况 
		pos--;
		return (*pos).second;
	}
	else if(d==1){
		if(!R[x].size())return -1;
		auto pos=upper_bound(R[x].begin(),R[x].end(),make_pair(y,INF));
		if(pos==R[x].end())pos=R[x].begin();
		return (*pos).second;
	}
	else if(d==2){
		if(!C[y].size())return -1;
		auto pos=upper_bound(C[y].begin(),C[y].end(),make_pair(x,INF));
		if(pos==C[y].end())pos=C[y].begin();
		return (*pos).second;
	}
	else{
		if(!R[x].size())return -1;
		auto pos=lower_bound(R[x].begin(),R[x].end(),make_pair(y,-INF));
		if(pos==R[x].begin())pos=R[x].end();
		pos--;
		return (*pos).second;
	}
}
void dfs(int u,int d){
	sz[id[u][d]]++;
	int ID=id[u][d],DIST=dist[u][d];
	d=(d+D[u]+4)%4;
	int v=get_next(X[u],Y[u],d);
	if(id[v][d])return ;
	id[v][d]=ID,dist[v][d]=DIST+1;
	dfs(v,d);
}
int calc(int x,int dx,int y,int dy){
	if(id[x][dx]!=id[y][dy])return INF;//不在同一环上 
	return (dist[y][dy]-dist[x][dx]+sz[id[x][dx]])%sz[id[x][dx]];
}
int main(){
	cin.tie(0)->sync_with_stdio(0);
	cin>>n>>m>>k;
	for(int i=1;i<=k;i++){
		cin>>X[i]>>Y[i]>>dir;
		MaxX=max(MaxX,X[i]);
		MaxY=max(MaxY,Y[i]);
		D[i]=(dir=='L'?-1:1);
		R[X[i]].push_back(make_pair(Y[i],i));
		C[Y[i]].push_back(make_pair(X[i],i));
	}
	for(int i=1;i<=MaxX;i++)sort(R[i].begin(),R[i].end());//记得排序 
	for(int i=1;i<=MaxY;i++)sort(C[i].begin(),C[i].end());
	for(int i=1;i<=k;i++)
		for(int d=0;d<4;d++){
			if(id[i][d])continue;
			id[i][d]=++cnt;
			dist[i][d]=0;
			dfs(i,d);
		}
	cin>>q;
	for(int sx,sy,ex,ey;q--;){
		cin>>sx>>sy>>ex>>ey;
		if(sx==ex&&!R[sx].size()||sy==ey&&!C[sy].size()){//无需经过转向点 
			cout<<"0\n";
			continue;
		}
		int ans=INF;
		for(int sd=0;sd<4;sd++)
			for(int ed=0;ed<4;ed++){
				int x=get_next(sx,sy,sd),y=get_next(ex-dx[ed],ey-dy[ed],ed);//需处理终点是转向点的情况。将终点回溯一步，使得若终点是转向点，求得的 y 就是终点本身 
				if(x==-1||y==-1)continue;//该方向无转向点
				ans=min(ans,calc(x,sd,y,ed));
			}
		cout<<(ans==INF?-1:ans)<<'\n';
	}
	return 0;
}
```
:::
