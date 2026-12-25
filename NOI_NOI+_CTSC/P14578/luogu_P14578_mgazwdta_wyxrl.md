## 前置知识
你需要确保你学会了 [网络流](https://www.luogu.com.cn/problem/list?tag=79) 。

## 算法介绍

  对于 **无源汇上下界可行流**  我们首先考虑满足它的流量下界，但是我们会发现在绝大多数情况下通过满足流量下界建出来的图会有剩余流量，也就是不满足 **流量守恒定律** 所以我们会在此图的基础上进行修改。

  ![](https://cdn.luogu.com.cn/upload/image_hosting/z3pw58kv.png)

  我们会发现某的点会有剩余流量流不出去，但是我们的流量是一个区间，所以对于每一条边，它还可以流 $r_i-l_i$ 的流量，所以我们把利用它可以在流量下界的基础上流可以多的流量建一个图：
![](https://cdn.luogu.com.cn/upload/image_hosting/bx9apzg8.png)

  此时流量的上下边界解决了，那我们如何解决 **流量不平恒** 的问题呢？

  我们可以通过给流量多的节点连一条边去汇点，给流量少的点连一条边去源点。
  ## AC代码
  ```cpp
#include<bits/stdc++.h>
using namespace std;
const int N=1005;
const int M=30000;
const int INF=1e8;
int n,m,S,T;
int h[N],e[M],ne[M],f[M],l[M],idx;
int q[N],d[N],cur[N],A[N];
void add(int a,int b,int c,int d){
	e[idx]=b,f[idx]=d-c,l[idx]=c,ne[idx]=h[a],h[a]=idx++;
	e[idx]=a,f[idx]=0,ne[idx]=h[b],h[b]=idx++;
}
bool bfs(){
	memset(d,-1,sizeof d);
	int hh=0,tt=0;
	q[0]=S,d[S]=0,cur[S]=h[S];
	while(hh<=tt){
		int t=q[hh++];
		for(int i=h[t];~i;i=ne[i]){
			int j=e[i];
			if(d[j]==-1&&f[i]){
				d[j]=d[t]+1;
				cur[j]=h[j];
				if(j==T)return true;
				q[++tt]=j;
			}
		}
	}
	return false;
}
int find(int u,int limit){
	if(u==T)return limit;
	int flow=0;
	for(int i=cur[u];~i&&flow<limit;i=ne[i]){
		cur[u]=i;
		int j=e[i];
		if(d[j]==d[u]+1&&f[i]){
			int t=find(j,min(f[i],limit-flow));
			if(!t)d[j]=-1;
			f[i]-=t,f[i^1]+=t,flow+=t;
		}
	}
	return flow;
}
int dinic(){
	int r=0,flow;
	while(bfs()){
		while(flow=find(S,INF)){
			r+=flow;
		}
	}
	return r;
}
int main(){
	scanf("%d%d",&n,&m);
	memset(h,-1,sizeof h);
	S=0,T=n+1;
	for(int i=0;i<m;i++){
		int a,b,c,d;
		scanf("%d%d%d%d",&a,&b,&c,&d);
		add(a,b,c,d);
		A[a]-=c,A[b]+=c;
	}
	int tot=0;
	for(int i=1;i<=n;i++){
		if(A[i]>0){
			add(S,i,0,A[i]);
			tot+=A[i];
		}else if(A[i]<0){
			add(i,T,0,-A[i]);
		}
	}
	if(dinic()!=tot){
		printf("No\n");
	}else{
		printf("Yes\n");
		for(int i=0;i<m*2;i+=2){
			printf("%d\n",f[i^1]+l[i]);
		}
	}
	return 0;
}
```
