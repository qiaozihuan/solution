### 算法

网络流

这道题和[P2472 [SCOI2007] 蜥蜴](https://www.luogu.com.cn/problem/P2472)有一点像，但更简单

我们可以用网络流做这道题，还不会的可以把模板写一下[P3376 【模板】网络最大流](https://www.luogu.com.cn/problem/P3376)

### 思路

网络流的难点在于建图，而这道题的图是根据时间 $tt$ 建的。

在每个时间 $tt$ 内，遍历 $r \times c$ 的图，将当前节点与 $tt + 1$ 时它的前后左右方连上，遇到障碍跳过就好。

根据 “空地可以容纳任意多的探险队员”，每个点连上的边流量为 $\inf$，同时，因为“但山洞的出口都非常狭窄，一个单位时间只能允许一名队员通过”，所以在出口出的流量为 1。

建完图跑一个 dinic。
### 注意事项  
1. 在解释说明里，我们可以发现，入口处的流量不是 $\inf$，是 1。
2. 队员站在出口就算逃出，所以时间 $tt = t + 1$。
3. 汇点别开重了，数据开大点。

代码如下。
```cpp
#include<iostream>
#include<cstdio>
#include<algorithm>
#include<cstring>
#include<queue>
using namespace std;
const int inf=1<<30;
using namespace std;
int r,c,s,t,tt,p[20][20],d[20][20];
int dep[1000005];
int head[1000005],next1[1000005],ver[1000005],tot=1,cur[1000005],edg[1000005],from[10000005];
void add(int x,int y,int z){
	ver[++tot]=y,from[tot]=x,edg[tot]=z,next1[tot]=head[x],head[x]=tot;
	ver[++tot]=x,edg[tot]=0,next1[tot]=head[y],head[y]=tot;
}
int bfs(){
	memset(dep,-1,sizeof(dep));
	memcpy(cur,head,sizeof(head));
	dep[s]=0;
	queue<int>q;
	q.push(s);
	while(q.size()){
		int x=q.front();
		q.pop();
		for(int i=head[x];i;i=next1[i]){
			int y=ver[i];
			if(dep[y]==-1&&edg[i]>0){
				q.push(y);
				dep[y]=dep[x]+1;
			}
		}
	}	
	return dep[t]!=-1;
}
int dfs(int u,int flow){
	if(u==t){
		return flow;
	}
	int rest=flow;
	int i,mi;
	for(i=cur[u];i&&rest;i=next1[i]){
		int y=ver[i];
		if(edg[i]&&(dep[y]==dep[u]+1)){
			mi=dfs(y,min(edg[i],rest));
			rest-=mi;
			edg[i]-=mi;
			edg[i^1]+=mi;
		}
	}
	cur[u]=i;
	return flow-rest;
}
int dinic(){
	int ans=0;
	while(bfs()){
		ans+=dfs(s,inf);
	}
	return ans;
}
int main(){
	cin>>r>>c;
	cin>>tt;
	tt++;	
	s=0,t=114514;
	for(int i=1;i<=r;i++){
		string ss;
		cin>>ss;
		for(int j=0;j<c;j++){
		if(ss[j]=='.') p[i][j+1]=1;
		if(ss[j]=='P') p[i][j+1]=2,add(s,(i-1)*c+j+1,1);
		if(ss[j]=='O') p[i][j+1]=3;
		} 
	} 
	for(int i=1;i<=tt;i++)
	 for(int j=1;j<=r;j++)
	  for(int k=1;k<=c;k++){
		if(p[j][k]==0)continue;
		if(p[j][k]==3) add((j-1)*c+k+(i-1)*r*c,t,1);
        
		if(j-1>=1&&p[j-1][k]!=0) 
		add((j-1)*c+k+(i-1)*r*c,(j-2)*c+k+i*r*c,inf);
        
		if(j+1<=r&&p[j+1][k]!=0) 
		add((j-1)*c+k+(i-1)*r*c,j*c+k+i*r*c,inf);
        
		if(k-1>=1&&p[j][k-1]!=0) 
		add((j-1)*c+k+(i-1)*r*c,(j-1)*c+k-1+i*r*c,inf);
        
		if(k+1<=c&&p[j][k+1]!=0) 
		add((j-1)*c+k+(i-1)*r*c,(j-1)*c+k+1+i*r*c,inf);

		add((j-1)*c+k+(i-1)*r*c,(j-1)*c+k+i*r*c,inf);
	}

	cout<<dinic();
	return 0;
}  
```
感谢观看。ovo

撒花。✿✿✿
