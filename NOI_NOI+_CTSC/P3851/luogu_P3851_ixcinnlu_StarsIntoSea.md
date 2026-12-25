# Solution

不难发现，在移动时常常出现不同位置的情况，而对于每种时刻，向下一个时刻并不难表示，所以考虑分层来解决状态问题，即**分层图最大流**。

建一个  $T+1$ 层的图，其中第 $i$ 层表示 $i-1$ 时刻的情情况，$0$ 时刻就是初始状态。

建边过程：

- 一个人可以往上下左右走，也可以不走。所以对于每个空地（人的位置也算空地）向**下一层**的**上下左右及其自身**位置建边。
- 对于**每一层每一个**`O`点向超级汇点 $t$ 建边。
- 超级源点 $s$ 向所有**第一层**的`P`点建边。
- 如果向下建边时有墙就不建边，也就是墙的部分**始终不建边**。
- 所有边的流量均为 $1$。 

时间复杂度 $O(T^3 R^3 C^3)$，因为有墙且流量为 $1$，所以常数很小（最慢都跑不到10ms）。

# Code 


```cpp
#include <iostream>
#include <string.h>
#include <queue>
using std::cin,std::queue,std::min;
struct node{int v,c,ne;}e[1000005];
int h[7500],idx=1;
char Map[15][15];
int d[7500],cur[7500];
int T,R,C,s,t;

void add(int a,int b,int c){
	e[++idx]={b,c,h[a]};
	h[a]=idx;
}

int hush(int t,int r,int c){
	return t*R*C+(r-1)*C+c;
}

void print(){
	scanf("%d%d%d",&R,&C,&T);
	for(int i=1;i<=R;++i)
		for(int j=1;j<=C;++j)
			cin>>Map[i][j];
}

void build(){
	s=0,t=hush(T+1,1,1);
	for(int i=1;i<=R;++i)
		for(int j=1;j<=C;++j){
			int u,v;
			if(Map[i][j]=='P') add(s,hush(0,i,j),1),add(hush(0,i,j),s,0);
			if(Map[i][j]=='P'||Map[i][j]=='.'){
				for(int tim=0;tim<T;++tim){
					u=hush(tim,i,j),v=hush(tim+1,i,j);
					add(u,v,1),add(v,u,0);
				} 
			}
			if(Map[i][j]=='O'){
				for(int tim=0;tim<=T;++tim){
					u=hush(tim,i,j);
					add(u,t,1),add(t,u,0);
				}
			}
		}
	for(int tim=0;tim<T;++tim)
		for(int i=1;i<=R;++i)
			for(int j=1;j<=C;++j){
				if(Map[i][j]=='P'||Map[i][j]=='.'){
					int u=hush(tim,i,j),v;
					if(Map[i+1][j]!='*'){
						v=hush(tim+1,i+1,j);
						add(u,v,1),add(v,u,0);
					} 
					if(Map[i-1][j]!='*'){
						v=hush(tim+1,i-1,j);
						add(u,v,1),add(v,u,0);
					}
					if(Map[i][j+1]!='*'){
						v=hush(tim+1,i,j+1);
						add(u,v,1),add(v,u,0);
					}
					if(Map[i][j-1]!='*'){
						v=hush(tim+1,i,j-1);
						add(u,v,1),add(v,u,0);
					}
				}
			}
}

bool bfs(){
	memset(d,0,sizeof d);
	d[s]=1;
	queue<int> q;
	q.push(s);
	while(!q.empty()){
		int u=q.front();
		q.pop();
		for(int i=h[u];i;i=e[i].ne){
			int v=e[i].v;
			int w=e[i].c;
			if(!d[v]&&w){
				d[v]=d[u]+1;
				q.push(v);
				if(v==t) return 1;
			}
		}
	}
	return 0;
}

int dfs(int u,int mf){
	if(u==t) return mf;
	int sum=0;
	for(int i=cur[u];i;i=e[i].ne){
		cur[u]=i;
		int v=e[i].v;
		int w=e[i].c;
		if(d[v]==d[u]+1&&w){
			int f=dfs(v,min(w,mf));
			e[i].c-=f;
			e[i^1].c+=f;
			sum+=f;
			mf-=f;
			if(!mf) break;
		}
	}
	if(!sum) d[u]=0;
	return sum;
}

void Dinic(){
	int res=0;
	while(bfs()){
		memcpy(cur,h,sizeof h);
		res+=dfs(s,2147483647);
	}
	printf("%d\n",res);
}

int main(){
	print();
	build();
	Dinic();
}
```
