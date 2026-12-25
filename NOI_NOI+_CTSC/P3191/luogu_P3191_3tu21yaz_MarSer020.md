$\Large\text{Solution}$

首先看~~标签~~数据范围，$1\le n,m\le 20$，一眼丁真，鉴定为网络流。

然后考虑如何建图：

- 首先考虑可以将源点和每个空地上的人连边，流量为 $1$，代表这个位置上有 $1$ 个人。
- 然后考虑如何给门连边：
	+ 注意到题目限制每个时刻每个门最多出去一个人，那么我们考虑拆点，把每个门拆成若干个时刻上的门，每个点向汇点连边，流量为 $1$，代表每个时刻只能出去一个人。
    + 再考虑一个时刻如果有多个人跑到同一个位置你该怎么办，那就把剩下的人留到下一个时刻再出去，所以每个门每个时刻向这个门下一个时刻的点连边，流量为 $+\infty$。
- 然后你人要从门出去对吧，因为每个空地上都能站无数个人，所以无论如何你的人都不会绕远路，直接把每个空地上的人对最早能到达每个门的时刻的点连边，流量为 $1$，这样就可以了。

然后就有人要问了，你这样连我怎么知道它最早要多久呢？那就直接把时间二分，每次大力重构一遍图，如果此时的最大流就等于人数，那它就是可以的，否则就是不行的。上界大概开个 $500\sim2\times10^3$ 都是可以的，我开的 $10^3$。

然后为了保证复杂度，最开始可以预处理每个空地到每个门的最短路。

这样就可以很好地解决这个问题了，是一道很好的网络流题。

$\Large\text{Code}$

代码比较勾史，将就看看。


```cpp
#include<bits/stdc++.h>
using namespace std;
const int inf=0x3f3f3f3f;
int n,m,s,t,h[100005],tot,lev[100005],mf,dis[25][25][25],cnt,pcnt,l=1,r=1000,mid,ans;
//前面的是dinic板子要用的，cnt是门个数，pcnt是空地个数，dis是空地和门的距离，其他的是二分要用的
char mp[25][25];
queue<int>q;
queue<pair<int,int>>que;//bfs跑最短路用
struct edge{
	int to,val,nxt;
}e[5000005];
void add(int u,int v,int w){
	e[++tot]=(edge){v,w,h[u]},h[u]=tot,e[++tot]=(edge){u,0,h[v]},h[v]=tot;
}
int pid(int x,int y){
    return (x-1)*m+y;
}//获得空地编号
int eid(int x,int y,int z){
    return n*m+(y-1)*x+z;
}//获得某个门某个时刻的点编号
void pre(int x,int y,int cnt){//注意这里是dis=1的位置
    dis[cnt][x][y]=1,que.emplace(make_pair(x,y));
    while(!que.empty()){
        int x=que.front().first,y=que.front().second;
        que.pop();
        if(mp[x-1][y]=='.'&&dis[cnt][x-1][y]==inf)
            dis[cnt][x-1][y]=dis[cnt][x][y]+1,que.emplace(make_pair(x-1,y));
        if(mp[x+1][y]=='.'&&dis[cnt][x+1][y]==inf)
            dis[cnt][x+1][y]=dis[cnt][x][y]+1,que.emplace(make_pair(x+1,y));
        if(mp[x][y-1]=='.'&&dis[cnt][x][y-1]==inf)
            dis[cnt][x][y-1]=dis[cnt][x][y]+1,que.emplace(make_pair(x,y-1));
        if(mp[x][y+1]=='.'&&dis[cnt][x][y+1]==inf)
            dis[cnt][x][y+1]=dis[cnt][x][y]+1,que.emplace(make_pair(x,y+1));
    }//大力最短路
}
void init(){
    cin>>n>>m,s=0,t=1;//因为1号点肯定不会被用到就用来存汇点
    memset(dis,0x3f,sizeof(dis));
    for(int i=1;i<=n;i++)
        for(int j=1;j<=m;j++)
            cin>>mp[i][j],pcnt+=(mp[i][j]=='.');
    for(int i=2;i<n;i++){
        if(mp[i][1]=='D'&&mp[i][2]=='.')//注意判空地
            pre(i,2,++cnt);
        if(mp[i][m]=='D'&&mp[i][m-1]=='.')
            pre(i,m-1,++cnt);
    }
    for(int i=2;i<m;i++){
        if(mp[1][i]=='D'&&mp[2][i]=='.')
            pre(2,i,++cnt);
        if(mp[n][i]=='D'&&mp[n-1][i]=='.')
            pre(n-1,i,++cnt);
    }
}
bool bfs(){
	memset(lev,0,sizeof(lev));
	while(!q.empty())
		q.pop();
	q.emplace(s);
	lev[s]=1;
	while(!q.empty()){
		int u=q.front();
		q.pop();
		for(int i=h[u];i;i=e[i].nxt)
			if(e[i].val){
				int v=e[i].to;
				if(lev[v])
					continue;
				lev[v]=lev[u]+1;
				q.emplace(v);
				if(v==t)
					return 1;
			}
	}
	return 0;
}//板子
int dinic(int x,int fl){
	if(x==t)
		return fl;
	int res=fl,inc;
	for(int i=h[x];i&&res;i=e[i].nxt)
		if(e[i].val){
			int v=e[i].to;
			if(lev[v]!=lev[x]+1)
				continue;
			inc=dinic(v,min(res,e[i].val));
			if(!inc){
				lev[v]=0;
				continue;
			}
			e[i].val-=inc,e[i^1].val+=inc,res-=inc;
		}
	return fl-res;
}//板子
bool check(int x){
    tot=1,mf=0;
    memset(h,0,sizeof(h));
    for(int i=2;i<n;i++)
        for(int j=2,tmp;j<m;j++)
            if(mp[i][j]=='.'){
                tmp=pid(i,j),add(s,tmp,1);
                for(int k=1;k<=cnt;k++)
                    if(dis[k][i][j]<=x)
                        add(tmp,eid(x,k,dis[k][i][j]),1);
            }
    for(int i=1;i<=cnt;i++){
        for(int j=1;j<x;j++)
            add(eid(x,i,j),eid(x,i,j+1),inf),add(eid(x,i,j),t,1);
        add(eid(x,i,x),t,1);
    }//大力重构
    while(bfs())
        mf+=dinic(s,inf);//板子
    return mf==pcnt;//判一下是不是满足条件
}
int main(){
	ios::sync_with_stdio(0);
	cin.tie(0);
	cout.tie(0);
	init();//预处理
    while(l<=r){//二分
        mid=(l+r)>>1;
        if(check(mid))
            ans=mid,r=mid-1;
        else
            l=mid+1;
    }
    if(ans)
        cout<<ans;
    else
        cout<<"impossible";
	return 0;
}
```
