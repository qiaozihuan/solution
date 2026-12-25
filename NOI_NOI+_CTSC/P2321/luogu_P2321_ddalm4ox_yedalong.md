[![](https://img.shields.io/badge/Luogu-P2321-blue?style=for-the-badge&logo=luogu)](https://www.luogu.com.cn/problem/P2321)

最近可能是奶龙看多了，这么简单的题目都不会写了。  
死因是不会判断包含关系。

## Solution

首先看一下如何判断包含关系。两个盒子一起做 BFS，一起加 $0$ 或加 $1$，给两个人每时每刻的位置 $(x,y)$ 打上标记即可实现。对于盒子 $i$ 不包含盒子 $j$，当他们两个状态相同时，$j$ 能输出 $i$ 不能，毙了。

然后接下来就可以根据包含关系建个图，要求最长链，做个缩点，将图转化成 DAG 就可做了。

:::success[code]
```cpp line-numbers
#include <bits/stdc++.h>
using namespace std;
int k,n,m,a[55][55][2],x,dfn[55],low[55],cnt,sum[55],ans,dis[55],idx,f[55];
bool pd[55][55],vis[55][55],instk[55],flag;
stack<int> s;
vector<int> edge[55],e[55];
void dfs(int now){
	dfn[now]=low[now]=++idx;
	instk[now]=1;
	s.push(now);
	for(auto to:edge[now])
		if(!dfn[to]) dfs(to),low[now]=min(low[now],low[to]);
		else if(instk[to]) low[now]=min(low[now],dfn[to]);
	if(low[now]==dfn[now]){
		cnt++;
		while(!s.empty()){
			int top=s.top();s.pop();
			instk[top]=0,sum[cnt]++,f[top]=cnt;
			if(top==now) break;
		}
	}
}
void find(int i,int j,int x,int y){
	if(!pd[i][x]&&pd[j][y]){
		flag=0;
		return;
	}
	if(vis[x][y]) return;
	vis[x][y]=1;
	find(i,j,a[i][x][0],a[j][y][0]);
	find(i,j,a[i][x][1],a[j][y][1]);
}
int dfss(int now){
	if(dis[now]) return dis[now];
	for(auto to:e[now]) dis[now]=max(dis[now],dfss(to));
	dis[now]+=sum[now];
	ans=max(ans,dis[now]);
	return dis[now];
}
int main(){
	cin>>k;
	for(int i = 1;i<=k;i++){
		cin>>n>>m;
		for(int j = 1;j<=m;j++) cin>>x,pd[i][++x]=1;
		for(int j = 1;j<=n;j++) cin>>a[i][j][0]>>a[i][j][1],a[i][j][0]++,a[i][j][1]++;
	}
	for(int i = 1;i<=k;i++)
		for(int j = 1;j<=k;j++)
			if(i!=j){
				flag=1,memset(vis,0,sizeof vis);
				find(i,j,1,1);
				if(flag) edge[i].push_back(j);
			}
	for(int i = 1;i<=k;i++) if(!dfn[i]) dfs(i);
	for(int i = 1;i<=k;i++)
		for(auto j:edge[i])
			if(f[i]!=f[j])
				e[f[i]].push_back(f[j]);
	for(int i = 1;i<=cnt;i++) dfss(i);
	cout<<ans;
	return 0;
}
