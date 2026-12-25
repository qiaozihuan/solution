看到题目中的 $n\le 200$，就知道可以考虑某些图论算法。

但不是费用流，别像我一样想歪了。

又看到题目隐含着需要一个最短路，那直接写一手 Floyd，然后看到题目要求最小值，想到二分答案应该比较好解决，然后发现 $check()$ 函数不太好写，题目里要维护的东西比较杂，但再回望一下 $n\le 200$，于是掏出 Dinic 写最大流。

具体上，每次 $check()$ 需要重新建图。

设当前二分到的时间为 $mid$，就将每对距离小于 $mid$ 的田地与雨棚连边，容量为 $inf$。从源点向每个田地建一条容量为牛的数量的边。然后从每个雨棚向汇点连一条容量为雨棚容量的边即可。

建完图跑一边最大流，如果最大流大于等于总流量返回真，否则返回假。

代码略长。
```
#include<cstdio>
#include<queue>
#include<cstring>
using namespace std;
typedef long long LL;
const int N=405,M=N*N*4+N*4+5;
const LL inf=0x3f3f3f3f3f3f3f3f;
struct edge{int y;LL f;int pre;}e[M];int elen=1,last[N];
void ins(int x,int y,LL f){
	e[++elen]={y,f,last[x]};last[x]=elen;
	e[++elen]={x,0,last[y]};last[y]=elen;
}
int n,m;
LL sum=0;
int h[N],cur[N],st,ed;
bool v[N];
bool bh(){
	memset(h,0,sizeof(h));h[st]=1;
	memset(v,0,sizeof(v));v[st]=1;
	queue<int>q;q.push(st);
	while(!q.empty()){
		int x=q.front();q.pop();
		v[x]=0;
		for(int k=last[x];k;k=e[k].pre){
			int y=e[k].y;
			if(e[k].f&&!h[y]){
				h[y]=h[x]+1;
				if(!v[y]){
					v[y]=1;
					q.push(y);
				}
			}
		}
	}
	return h[ed];
}
LL dfs(int x,LL f){
	if(x==ed)return f;
	LL sx=0;
	for(int k=cur[x];k;k=e[k].pre){
		cur[x]=k;
		int y=e[k].y;
		if(e[k].f&&h[y]==h[x]+1&&sx<f){
			LL sy=dfs(y,min(e[k].f,f-sx));
			e[k].f-=sy;e[k^1].f+=sy;sx+=sy;
			if(sx==f)return f;
		}
	}
	return sx;
}
LL g[N][N];
int a[N],b[N];
bool check(LL mid){
	elen=1;
	memset(last,0,sizeof(last));
	for(int i=1;i<=n;++i){
		ins(st,i,a[i]);
		ins(i+n,ed,b[i]);
		for(int j=1;j<=n;++j)
			if(i==j||g[i][j]<=mid)
				ins(i,j+n,inf);
	}
	LL mxf=0;
	while(bh()){
		memcpy(cur,last,sizeof(cur));
		mxf+=dfs(st,inf);
	}
	return mxf>=sum;
}
int main(){
	scanf("%d%d",&n,&m);
	st=0;ed=n*2+1;
	for(int i=1;i<=n;++i){
		scanf("%d%d",&a[i],&b[i]);
		sum+=a[i];
	}
	memset(g,0x3f,sizeof(g));
	for(int i=1,x,y;i<=m;++i){
		LL c;
		scanf("%d%d%lld",&x,&y,&c);
		g[x][y]=g[y][x]=min(g[x][y],c);
	}
	for(int k=1;k<=n;++k)
		for(int i=1;i<=n;++i)
			for(int j=1;j<=n;++j)
				g[i][j]=min(g[i][j],g[i][k]+g[k][j]);
	LL l=0,r=inf-1,ans=0;
	while(l<=r){
		LL mid=(l+r)>>1;
		if(check(mid))r=mid-1,ans=mid;
		else l=mid+1;
	}
	printf("%lld\n",ans?ans:-1);
	return 0;
}
```
