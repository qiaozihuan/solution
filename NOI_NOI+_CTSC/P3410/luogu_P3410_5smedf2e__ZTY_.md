网络流的很好题目，在学完最大流最小割后就可以入手。

题面是很易懂的，没有简述的必要了。

这种问最大收益的网络流，很容易让人想到总收益和减最小割。

由于所用算法实在太好想，建图相对就显得很复杂。

看题目的描述，有 $n$ 个下属，$m$ 个人，这样就一眼二部图。

建立超级源点 $s$，超级汇点 $t$，其中 $n$ 个人连 $s$，$m$ 个下属连 $t$，中间根据联系再连一些边，模型就已经构思好了。

接下来思考其内核，既然已经想到最小割，那就看有什么是绝对不能割的。

当选择第 $i$ 个人时，想要获得其收益，就必须要选择所对应的下属，那么这里的边是不能割的，便将其置为 $inf$。

所以对于每个人，向其要求的下属连边，边权为 $inf$。

$s$ 向每个人连边，边权为其拍照的收益。

下属向 $t$ 连边，边权为下属的费用。

![](https://cdn.luogu.com.cn/upload/image_hosting/dpacnczd.png)

以上为样例情况，其最小割为 $18$，总收益为 $35$，符合输出。

```cpp
#include <bits/stdc++.h>
#define int long long
using namespace std;
const int N=1e5+9,inf=1<<30;
inline int read(){
	char c=getchar();
	int s=0,f=1;
	while(!isdigit(c)){if(c=='-'){f=-1;}c=getchar();}
	while(isdigit(c)){s=s*10+c-'0';c=getchar();}
	return s*f;
}
struct Edge{int to,next,w;}edge[N];
int cnt=1,head[N],cur[N];
inline void add(int u,int v,int w){
	edge[++cnt]=(Edge){v,head[u],w};
	head[u]=cnt;
}
int dep[N];int n,m,s,t;
inline bool bfs(){
	memset(dep,0,sizeof(dep));
	queue<int>q;
	q.push(s);dep[s]=1;
	memcpy(cur,head,sizeof(head));
	while(!q.empty()){
		int u=q.front();q.pop();
		for(int i=head[u];i;i=edge[i].next){
			int v=edge[i].to,w=edge[i].w;
			if(w>0&&!dep[v]){
				dep[v]=dep[u]+1;q.push(v);
			}
		}
	}
	return dep[t]!=0;
}
inline int dfs(int u,int flow){
	int rest=flow;
	if(u==t){return flow;}
	for(int i=cur[u];i&&rest;i=edge[i].next){
		cur[u]=i;
		int v=edge[i].to,w=edge[i].w;
		if(dep[v]==dep[u]+1&&w>0){
			int tmp=dfs(v,min(rest,w));
			rest-=tmp;
			edge[i].w-=tmp;
			edge[i^1].w+=tmp;
			if(!tmp){dep[v]=0;}
		}
	}
	return flow-rest;
}
inline int dinic(){
	int ans=0;
	while(bfs()){ans+=dfs(s,inf);}
	return ans;
}
signed main(){
	m=read();n=read();
    s=0;t=n+m+1;int sum=0;
	for(int i=1;i<=m;i++){
		int w=read();sum+=w;
		add(s,i,w);add(i,s,0);
		int x=read();
		while(x){
			add(i,m+x,inf);add(m+x,i,0);
			x=read();
		}
	}	
	for(int i=1;i<=n;i++){
		int w=read();
		add(m+i,t,w);add(t,m+i,0);
	}
	cout<<sum-dinic();
	return 0;
}

```
