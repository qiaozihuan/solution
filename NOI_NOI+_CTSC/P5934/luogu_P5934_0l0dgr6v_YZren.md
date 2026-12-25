# [最小生成树](https://www.luogu.com.cn/problem/P5934)

## 思路

- 先看最小生成树，如果要使最后的边可能在生成树上，那么边权大于这条边权值的可以不管，想把这条边放到生成树必须使 $u,v$ 不联通。所以把权值小于 $L$ 的边用 vector 建边（注意是双向建边），最后跑一个最小割即可（源点定为 $u$ 汇点定为 $v$ 就可以了）。

- 最大生成树同理，最后把两次最小割的结果加起来就是答案。

## Code


```cpp
#include<bits/stdc++.h>
#define int long long
#define f(i,j,k) for(int i=j;i<=k;i++)
#define F(i,j,k) for(int i=j;i>=k;i--)
const int maxn=2e5+10;
inline int read(){
	int x=0,f=1;char ch=getchar();
	while (ch<'0'||ch>'9'){if (ch=='-') f=-1;ch=getchar();}
	while (ch>='0'&&ch<='9'){x=x*10+ch-48;ch=getchar();}
	return x*f;
}
inline void write(int x){
	if(x<0) {x=~(x-1); putchar('-');}
	if(x>9) write(x/10);
	putchar(x%10+'0');
}
int n=read(),m=read(),Uto,Vto,S,T,limit,dis[maxn],cur[maxn],ans;
struct node{
	int u,v,w;
} line[maxn];
struct edge{int to,val,id;}; std::vector<edge> vec[maxn];
inline void add(int u,int v,int w){Uto=vec[u].size();Vto=vec[v].size();vec[u].push_back({v,w,Vto});vec[v].push_back({u,0,Uto});}
inline bool bfs(){
	memset(dis,-1,sizeof(dis));
	std::queue<int> q; dis[S]=0; q.push(S);
	while(!q.empty()){
		int p=q.front(); q.pop();
		for(auto y:vec[p]) if(dis[y.to]==-1&&y.val) dis[y.to]=dis[p]+1,q.push(y.to);
	}
	memset(cur,0,sizeof(cur));
	return (dis[T]!=-1);
}
inline int dfs(int x,int inc){
	if(x==T) return inc;
	int delta=inc;
	for(int i=cur[x];i<(int)vec[x].size();i++){
		cur[x]=i; 
		if(dis[vec[x][i].to]==dis[x]+1&&vec[x][i].val){
			int d=dfs(vec[x][i].to,std::min(delta,vec[x][i].val));
			vec[x][i].val-=d; vec[vec[x][i].to][vec[x][i].id].val+=d;
			delta-=d; if(!d) dis[vec[x][i].to]=-1; 
		}
	}
	return inc-delta;
}
inline void dinic(){while(bfs()) ans+=dfs(S,LLONG_MAX);}
inline void work(){
	f(i,1,m) line[i]=(node){read(),read(),read()};
	S=read(),T=read(),limit=read();
	f(i,1,m) if(line[i].w<limit) add(line[i].u,line[i].v,1),add(line[i].v,line[i].u,1);
	dinic();
	f(i,1,n) vec[i].clear();
	f(i,1,m) if(line[i].w>limit) add(line[i].u,line[i].v,1),add(line[i].v,line[i].u,1);
	dinic();
	write(ans);
}
signed main(){work();return !!!!!("YZren");}
```
