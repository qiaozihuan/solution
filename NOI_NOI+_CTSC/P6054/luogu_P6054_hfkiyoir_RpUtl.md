很牛的网络流。

# 思路分析

记 $s_i$ 为 $c_i$ 的前缀和，首先不难求出选手 $i$ 做第 $j$ 套题的期望奖励 $w_{i,j}$。

$$w_{i,j}=\sum_{l=1}^{p+1}\left(s_{l-1}\times (1-f_{i,j,l})\times \prod_{k=1}^{l-1}f_{i,j,k}\right)$$

大概就是枚举选手 $i$ 做对了前 $l-1$ 道题，第 $l$ 道题错了的概率，乘上对应的奖励，把这些加起来就是期望。

求出 $w_{i,j}$ 后，就是如何选出合法的最小方案。因为不同决策之间的选择会互相影响，考虑网络流的最小割建模。

建立一个网络，其中 $(i,j)\to (i,j+1)$ 的边容量为 $w_{i,j}$，割掉这条边表示选择这条边，$S\to (i,1),(i,m+1)\to T$ 的容量为 $+\infty$，防止割掉。$y=0$ 时，直接跑最大流，就可以得到最小割的大小。

考虑添加限制，对于限制 $(i,j,k)$，如果割掉了 $(i,p)\to (i,p+1)$ 的边，则至少割掉 $(j,p+k,j,p+k+1)$ 及其之后的边才是合法的，所以对于任意的 $p$，连接一条 $(i,p)\to (j,p+k)$，容量为 $
\infty$ 的边，一旦不满足限制条件，就会出现一条 $S\to T$ 的增广路。

如果最后的最小割割了 $+\infty$ 的边，就说明无解，反之解为最大流，点数 $O(nm)$，边数 $O(nm+ym)$，总的时间复杂度就是 $O(n^3m^3+n^2m^3y)$，Dinic 即可完成。

```cpp
#include <iostream>
#include <cstdio>
#include <queue>
using namespace std;
const int N=1e4+10,M=2e5+10;
const double inf=1e12;
int n,m,p,y,s[105];
double w[105][105],maxflow,val[M];
int S,T,idx=1,ver[N],to[M],nxt[M],now[N],d[N];
queue<int>q;
void clear(){
	maxflow=0;idx=1;
	for(int i=S;i<=T;i++)ver[i]=0;
} 
int id(int x,int y){
	return x*(m+1)+y;
}
void add(int x,int y,double z){
	to[++idx]=y,nxt[idx]=ver[x],ver[x]=idx,val[idx]=z;
	to[++idx]=x,nxt[idx]=ver[y],ver[y]=idx,val[idx]=0;
}
bool chk(double v){
	return v>0?v>1e-6:(-v)>1e-6;
}
bool bfs(){
	while(q.size())q.pop();
	for(int i=S;i<=T;i++)d[i]=0,now[i]=ver[i];
	q.push(S),d[S]=1;
	while(q.size()){
		int x=q.front();q.pop();
		for(int i=ver[x];i;i=nxt[i]){
			if(!chk(val[i]))continue;
			int y=to[i];
			if(!d[y]){
				d[y]=d[x]+1;
				q.push(y);
				if(y==T)return 1;
			}
		}
	}
	return 0;
}
double dinic(int x,double flow){
	if(x==T||!chk(flow))return flow;
	double used=0,f;int y;
	for(int i=now[x];i;i=nxt[i]){
		now[x]=i,y=to[i];
		if(chk(val[i])&&d[y]==d[x]+1){
			f=dinic(y,min(val[i],flow-used));
			if(chk(f))used+=f,val[i]-=f,val[i^1]+=f;
			else d[y]=0;
			if(!chk(flow-used))break;
		}
	}
	return used;
}
void flow(){
	double incf;
	while(bfs()){
		while(chk(incf=dinic(S,inf))){
			maxflow+=incf;
			if(maxflow>=inf)break;//注意这里，如果无解可能会增广多次 inf 的流，需要特判防止 TLE
		}
		if(maxflow>=inf)break;
	}
	return;
}
int work(){
	scanf("%d %d %d %d",&n,&m,&p,&y);
	S=0,T=(n+1)*(m+1)+1;
	for(int i=1;i<=p;i++)scanf("%d",s+i),s[i]+=s[i-1];
	for(int j=1;j<=m;j++){
		for(int i=1;i<=n;i++){
			double e=1.0,P;w[i][j]=0;
			for(int k=1;k<=p;k++){
				scanf("%lf",&P);
				w[i][j]+=e*(1.0-P)*s[k-1];
				e*=P;	
			}
			w[i][j]+=e*s[p];
		}
	}
	for(int i=1;i<=n;i++){
		add(S,id(i,1),inf);
		for(int j=1;j<=m;j++){
			add(id(i,j),id(i,j+1),w[i][j]);
		}
		add(id(i,m+1),T,inf);
	}
	while(y--){
		int i,j,k;
		scanf("%d %d %d",&i,&j,&k);
		swap(i,j);
		for(int p=1;p<=n;p++){
			if(p+k<1)add(id(i,p),id(j,1),inf);
			else if(p+k>m)add(id(i,p),id(j,m+1),inf);
			else add(id(i,p),id(j,p+k),inf);
		}
	}
	flow();
	if(maxflow>=inf){
		printf("-1\n");
	}else{
		printf("%.4lf\n",maxflow);
	}
	return 0;
} 
int main(){
	int T;
	scanf("%d",&T);
	while(T--)work(),clear();
	return 0;
}
```
