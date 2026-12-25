# P14402 [JOISC 2016] 危险的滑冰 / Dangerous Skating 题解

绝世图论建模好题。被搬做了模拟赛题，赛时只会 $O(n^3\log n)$。

[题目传送门](https://www.luogu.com.cn/problem/P14402)。

## 题意

略。

## 思路

注意到先前的的冰块肯定不会影响后来的路径，如果影响了那就肯定不优。

然后一个点四周分别考虑，朝着最远的能过去的点连 $1$ 的边，最近的点连 $2$ 的边，最短路就没了。

复杂度 $O(nm\log n)$。

## AC 代码

```cpp
#include<bits/stdc++.h>
#define Code using
#define by namespace
#define wjb std
Code by wjb;
const int N=1e3+10,inf=1e9;
string s[N];
int n,m,sx,sy,tx,ty;
int f[N][N];
struct qu
{
	int x,y,f;
	bool operator<(const qu &a)const{return f>a.f;}
};priority_queue<qu>q;
bool vis[N][N];
int U[N][N],D[N][N],L[N][N],R[N][N];
int d[]={1,0,-1,0,1};
void dijkstra()
{
	for(int i=1;i<=n;i++)for(int j=1;j<=m;j++)f[i][j]=inf;
	f[sx][sy]=0,q.push({sx,sy,0});
	while(!q.empty())
	{
		auto u=q.top();q.pop();
		int i=u.x,j=u.y;
		if(vis[i][j])continue;
		vis[i][j]=1;
		if(f[i][L[i][j]+1]>f[i][j]+1)f[i][L[i][j]+1]=f[i][j]+1,q.push({i,L[i][j]+1,f[i][L[i][j]+1]});
		if(f[i][R[i][j]-1]>f[i][j]+1)f[i][R[i][j]-1]=f[i][j]+1,q.push({i,R[i][j]-1,f[i][R[i][j]-1]});
		if(f[U[i][j]+1][j]>f[i][j]+1)f[U[i][j]+1][j]=f[i][j]+1,q.push({U[i][j]+1,j,f[U[i][j]+1][j]});
		if(f[D[i][j]-1][j]>f[i][j]+1)f[D[i][j]-1][j]=f[i][j]+1,q.push({D[i][j]-1,j,f[D[i][j]-1][j]});
		if(s[i][j+1]=='.'&&f[i][j+1]>f[i][j]+2)f[i][j+1]=f[i][j]+2,q.push({i,j+1,f[i][j+1]});
		if(s[i][j-1]=='.'&&f[i][j-1]>f[i][j]+2)f[i][j-1]=f[i][j]+2,q.push({i,j-1,f[i][j-1]});
		if(s[i+1][j]=='.'&&f[i+1][j]>f[i][j]+2)f[i+1][j]=f[i][j]+2,q.push({i+1,j,f[i+1][j]});
		if(s[i-1][j]=='.'&&f[i-1][j]>f[i][j]+2)f[i-1][j]=f[i][j]+2,q.push({i-1,j,f[i-1][j]});
	}
}
int main()
{
	cin>>n>>m;
	for(int i=1;i<=n;i++)cin>>s[i],s[i]="#"+s[i];
	cin>>sx>>sy>>tx>>ty;
	for(int i=1;i<=n;i++)
		for(int j=1;j<=m;j++)
		{
			L[i][j]=L[i][j-1];
			if(s[i][j]=='#')L[i][j]=j;
		}
	for(int i=1;i<=n;i++)
		for(int j=m;j>=1;j--)
		{
			R[i][j]=R[i][j+1];
			if(s[i][j]=='#')R[i][j]=j;
		}
	for(int j=1;j<=m;j++)
		for(int i=1;i<=n;i++)
		{
			U[i][j]=U[i-1][j];
			if(s[i][j]=='#')U[i][j]=i;
		}
	for(int j=1;j<=m;j++)
		for(int i=n;i>=1;i--)
		{
			D[i][j]=D[i+1][j];
			if(s[i][j]=='#')D[i][j]=i;
		}
	dijkstra();
	if(f[tx][ty]==inf)cout<<-1;
	else cout<<f[tx][ty];
	return 0;
}
```
