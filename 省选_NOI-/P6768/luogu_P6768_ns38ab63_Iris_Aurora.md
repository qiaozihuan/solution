### 题目思路
题意可转化为求最慢进入雨棚的的牛进入雨棚的最短时间，发现答案具有单调性，考虑二分。

设当前检验的时间为 $x$，我们将源点和田地（编号 $1 \dots n$）连边，容量为田地上牛的数量，汇点和雨棚（编号 $n+1 \dots 2n$）连边，容量为雨棚的容量。

我们可以用 Floyd 预处理出两点之间的最短路，若 $(i,j)$ 的最短路长度小于 $x$，在图上建一条 $i$ 到 $j+n$ 的边，容量为正无穷。

在图上跑一遍最大流，若最大流等于牛的数量的总和，则 $x$ 是一个可行的时间。

tips：一定不要像我一样边的数组只开 4000，不然你会喜提 TLE on test #4。

附上代码：

```cpp
#include<bits/stdc++.h>
#define FL(i,a,b) for(ll i=(a);i<=(b);i++)
#define FR(i,a,b) for(ll i=(a);i>=(b);i--)
#define ll long long
using namespace std;
const ll MAXN = 2e2 + 10;
const ll MR = 5e4 + 10;
const ll inf = 2e9;
ll n,m,s,t,sum=0;
ll a[MAXN],b[MAXN],d[MAXN][MAXN];
ll head[MAXN<<1],now[MAXN<<1],tot=1;
ll dis[MAXN<<1];
inline int read(){
	int x=0,y=1;
	char c=getchar();
	while(c<'0'||c>'9'){
		if(c=='-') y=-1;
		c=getchar();
	}
	while(c>='0'&&c<='9') x=x*10+c-'0',c=getchar();
	return x*y;
}
struct edge{
	ll v,w,nxt;
}e[MR<<1];
void add_edge(ll u,ll v,ll w){
	e[++tot].v=v;
	e[tot].w=w;
	e[tot].nxt=head[u];
	head[u]=tot;
}

bool bfs(){
	FL(i,0,t) dis[i]=inf;
	queue<ll> q;
	q.push(s);
	dis[s]=0;
	now[s]=head[s];
	while(!q.empty()){
		ll x=q.front();
		q.pop();
		for(ll i=head[x];i!=-1;i=e[i].nxt){
			ll v=e[i].v;
			if(e[i].w>0&&dis[v]==inf){
				q.push(v);
				now[v]=head[v];
				dis[v]=dis[x]+1;
				if(v==t) return 1;
			}
		}
	}
	return 0;
}

ll dfs(ll x,ll sum){
	if(x==t) return sum;
	ll k,res=0;
	for(ll i=now[x];i!=-1&&sum;i=e[i].nxt){
		now[x]=i;
		ll v=e[i].v;
		if(e[i].w>0&&(dis[v]==dis[x]+1)){
			k=dfs(v,min(sum,e[i].w));
			if(k==0) dis[v]=inf;
			e[i].w-=k;
			e[i^1].w+=k;
			res+=k;
			sum-=k;
		}
	}
	return res;
}
bool check(ll x){
	//printf("check %lld\n",x);
	for(register int i=0;i<=t;i++) head[i]=-1;
	tot=1;
	for(register int i=1;i<=n;i++){
		add_edge(s,i,a[i]);
		add_edge(i,s,0);
		add_edge(i+n,t,b[i]);
		add_edge(t,i+n,0);
		for(register int j=1;j<=n;j++){
			//printf("dis[%lld][%lld]=%lld\n",i,j,d[i][j]);
			if(d[i][j]<=x){
				add_edge(i,j+n,inf);
				add_edge(j+n,i,0);
			}
		}
	}
	ll res=0;
	while(bfs()){
		//puts("work");
		res+=dfs(s,inf);
	}
	return (res>=sum);
} 
signed main(){
	n=read();
	m=read();
	s=0,t=2*n+1;
	memset(d,0x3f,sizeof(d));
	for(register int i=1;i<=n;i++) a[i]=read(),b[i]=read(),d[i][i]=0,sum+=a[i];
	for(register int i=1;i<=m;i++){
		ll u,v,w;
		u=read(),v=read(),w=read();
		d[u][v]=min(d[u][v],w);
		d[v][u]=min(d[v][u],w);
	}
	for(register int k=1;k<=n;k++){
		for(register int i=1;i<=n;i++){
			for(register int j=1;j<=n;j++) d[i][j]=min(d[i][j],d[i][k]+d[k][j]);
		}
	}
	ll l=0,r=2e11,ans=-1;
	while(l<=r){
		ll mid=(l+r)>>1;
		if(check(mid)) ans=mid,r=mid-1;
		else l=mid+1;
	}
	printf("%lld\n",ans);
}
```
