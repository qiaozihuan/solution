由于每支军队只能自上而下地跳，所以按矩阵中的路径建出的图是一个 DAG。

此时我们可以很快想到最小点路径覆盖问题。考虑将所有城镇转化成点，再对每个点都拆出一个虚点，构建一个二分图，最后跑一遍二分图最大匹配即可（实在太典了，故不再赘述）。

答案为城镇的数量减去二分图的最大匹配数。

## AC Code
```cpp
#include<bits/stdc++.h>
using namespace std;
const int N=55,M=2e4+5;
int s,t,n,m,r,c,tot=1,ans,maxflow;
int ver[2*M],edge[2*M],head[M],nxt[2*M],now[M],d[M];
char ch[N][N];
queue<int> q;
int pos(int x,int y){return (x-1)*m+y;}
void add(int x,int y,int z)
{
	ver[++tot]=y,edge[tot]=z,nxt[tot]=head[x],head[x]=tot;
	ver[++tot]=x,edge[tot]=0,nxt[tot]=head[y],head[y]=tot;
}
bool bfs()
{
	for(int i=1;i<=2*n*m+2;i++) d[i]=0;
	while(!q.empty()) q.pop();
	q.push(s); d[s]=1,now[s]=head[s];
	while(!q.empty())
	{
		int x=q.front(); q.pop();
		for(int i=head[x];i;i=nxt[i])
		{
			if(edge[i]&&!d[ver[i]])
			{
				q.push(ver[i]);
				now[ver[i]]=head[ver[i]];
				d[ver[i]]=d[x]+1;
				if(ver[i]==t) return 1;
			}
		}
	}
	return 0;
}
int dinic(int x,int flow)
{
	if(x==t) return flow;
	int rest=flow,k,i;
	for(i=now[x];i&&rest;i=nxt[i])
	{
		if(edge[i]&&d[ver[i]]==d[x]+1)
		{
			k=dinic(ver[i],min(rest,edge[i]));
			if(!k) d[ver[i]]=0;
			edge[i]-=k,edge[i^1]+=k,rest-=k;
		}
	}
	now[x]=i;
	return flow-rest;
}
int main()
{
    scanf("%d%d%d%d",&n,&m,&r,&c);
    s=2*n*m+1,t=s+1;
    int dx[4]={r,r,c,c},dy[4]={-c,c,-r,r};
    for(int i=1;i<=n;i++) scanf("%s",ch[i]+1);
    for(int i=1;i<=n;i++)
    {
    	for(int j=1;j<=m;j++)
    	{
    		if(ch[i][j]=='.')
    		{
    			ans++,add(s,pos(i,j),1),add(pos(i,j)+n*m,t,1);
    			for(int k=0,x,y;k<4;k++)
    			{
    				x=i+dx[k],y=j+dy[k];
    				if(x>=1&&x<=n&&y>=1&&y<=m&&ch[x][y]=='.') add(pos(i,j),pos(x,y)+n*m,1);
				}
			}
		}
	}
	int flow=0;
	while(bfs())
	{
		while(flow=dinic(s,1e9)) maxflow+=flow;
	}
	printf("%d",ans-maxflow);
	return 0;	
}
```
