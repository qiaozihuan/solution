[题目传送门](https://www.luogu.com.cn/problem/P4123)

## 前置芝士

[最小割树](https://www.luogu.com.cn/problem/P4897)（~~感觉此题比模版简单~~）

# 思路

在最小割树每次计算最小割时用 map 看是否有过该值，如果没有就用 map 存一下，再将 $ans$ 加一。

# Code

```cpp
#include<bits/stdc++.h>
#define int long long
#define endl "\n"
#define f(i,j,k) for(int i=j;i<=k;i++)
#define F(i,j,k) for(int i=j;i>=k;i--)
using namespace std;
const int maxn=4e4+10;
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
int n,m,q,S,T,u,v,w,Uto,Vto,ans,node[maxn],sum,dis[maxn],cur[maxn],cnt=1,cS[maxn],cT[maxn];
struct edge{int to,val,id,loc;}; vector<edge> vec[maxn];
map<int,int> intmap;
inline void add(int x,int y,int z){Uto=vec[x].size();Vto=vec[y].size();vec[x].push_back({y,z,Vto,++cnt});vec[y].push_back({x,0,Uto,++cnt});};
inline bool bfs(){
	memset(dis,-1,sizeof(dis));
	queue<int> q; q.push(S); dis[S]=0;
	while(!q.empty()){
		int p=q.front(); q.pop();
		for(auto y:vec[p]) if(dis[y.to]==-1&&y.val) dis[y.to]=dis[p]+1,q.push(y.to);
	}
	memset(cur,0,sizeof(cur));
	return dis[T]!=-1;
}
inline int dfs(int x,int inc){
	if(x==T) return inc;
	int delta=inc;
	f(i,cur[x],(int)vec[x].size()-1){
		cur[x]=i;
		if(vec[x][i].val&&dis[vec[x][i].to]==dis[x]+1){
			int d=dfs(vec[x][i].to,min(delta,vec[x][i].val));
			vec[x][i].val-=d; vec[vec[x][i].to][vec[x][i].id].val+=d;
			delta-=d; if(!d) dis[vec[x][i].to]=-1;
			if(!delta) break;
		}
	}
	return inc-delta;
}
inline void init(){
	f(i,1,n) f(j,0,(int)vec[i].size()-1){
		if(vec[i][j].loc%2==1) continue;
		vec[i][j].val+=vec[vec[i][j].to][vec[i][j].id].val;
		vec[vec[i][j].to][vec[i][j].id].val=0;
	}
}
inline void Dinic(){
	sum=0; init();
	while(bfs()) sum+=dfs(S,LLONG_MAX);
	if(intmap.find(sum)==intmap.end()) intmap[sum]=1,ans++;
}
inline void build(int l,int r){
	if(l>=r) return ; 
	S=node[l]; T=node[l+1];
	Dinic(); int nodeS=0,nodeT=0;
	f(i,l,r) dis[node[i]]!=-1?cS[++nodeS]=node[i]:cT[++nodeT]=node[i];
	f(i,1,nodeS) node[l+i-1]=cS[i];
	f(i,1,nodeT) node[l+nodeS+i-1]=cT[i];
	build(l,l+nodeS-1); build(l+nodeS,r);
}
inline void work(){
	n=read(); m=read();
	f(i,1,m) u=read(),v=read(),w=read(),add(u,v,w),add(v,u,w);
	f(i,1,n) node[i]=i;
	build(1,n); write(ans);
}
signed main(){work();return 0;}
```
