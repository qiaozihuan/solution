一道思维含量比较高的图论题。\
首先，我们要明白一个东西：题目要求最先保证的是**两点之间的最短路径**，然后是最小维护费用。\
所以我们要在**满足最短路不变**的情况下维护一个类似于最小生成树的图。那么可以借助于 Kruskal 的思想来解这道题目。但是，我们需要把最短路作为一个是否建边的条件来进行考虑：\
首先，我们得把所有边按长度进行排序，因为我们需要**满足最短路**。\
然后，判断这两个点是否在一个连通块里面。\
1.如果不在一个连通块里面，那么把这条边连上就是最短路，因为我们把边权按从小到大排过序。\
2.如果已经在一个连通块里面，那么我们要刷这两个点还没加上这条边的最短路径。
 - 如果原来的最短路小，那么肯定不加这条边。
 - 如果原来的最短路没有这条边小，那么这条边必须得加，因为首先**满足最短路**。


---

最后累加答案即可。\
判断图连通最好的办法是什么？当然是**并查集**啊。\
对于这道题目的，我们既可以使用 SPFA，也可以刷 Dijkstra。

1.SPFA
```cpp
bool SPFA(int s,int t,int len){
	memset(dis,63,sizeof dis);
	memset(vis,0,sizeof vis);
	int hed=0,til=1;
	vis[Que[1]=s]=1,dis[s]=0;
	while(hed!=til){
		hed=(hed+1)%maxn;vis[Que[hed]]=0;
		for(int j=lnk[Que[hed]];j;j=e[j].nxt){
			if(dis[Que[hed]]+e[j].w>=dis[e[j].to]) continue;
			dis[e[j].to]=dis[Que[hed]]+e[j].w;
			if (!vis[e[j].to]) vis[e[j].to]=1,til=(til+1)%maxn,Que[til]=e[j].to;
		}
	}return len<dis[t];
}
```
2.Dijkstra(使用堆进行优化)
```cpp
bool DIJ_HEAP(int sx,int sy,int Road){
	memset(dis,127,sizeof dis);memset(vis,0,sizeof vis);
	hep_size=0,put(dis[sx]=0,sx);
	while(hep_size){
		BNS now=get();
		if(vis[now.id]) continue; if(now.id==sy) break;
		vis[now.id]=1;
		for(int j=lnk[now.id];j;j=e[j].nxt)
		  if(dis[now.id]+e[j].w<dis[e[j].to]) put(dis[e[j].to]=dis[now.id]+e[j].w,e[j].to);
	}return Road<dis[sy];
}
```
主要考的就是图论的综合运用，多几个思考总会出结果的。

```cpp
#include<bits/stdc++.h>
#define int long long
using namespace std;
const int maxn=2005,maxe=4005;
int n,m,lnk[maxn],tot,dis[maxn],vis[maxn],hep_size,fa[maxn],ans;
struct edge{
	int to,nxt,w;//邻接表存图
}e[maxe];
struct BNS{
	int x,id;
	bool operator<(const BNS &B)const{return x<B.x;}
}hep[maxn];
struct EDGE{
	int x,y,l,c;
	bool operator<(const EDGE &B)const{return l<B.l||(l==B.l&&c<B.c);}
}a[maxn];
int read(){
	int ret=0,f=1;char ch=getchar();
	while(!isdigit(ch)) f^=!(ch^'-'),ch=getchar();
	while( isdigit(ch)) ret=(ret<<3)+(ret<<1)+(ch&15),ch=getchar();
	if(!f) ret=-ret; return ret;
}
void add_e(int x,int y,int z){e[++tot]=(edge){y,lnk[x],z},lnk[x]=tot;}//建边
int Get(int x){return fa[x]==x?fa[x]:fa[x]=Get(fa[x]);}//并查集找祖先
void put(int x,int id){//把数据推入堆中
	hep[++hep_size]=(BNS){x,id};int son=hep_size;
	while(son>1&&hep[son]<hep[son>>1]) swap(hep[son],hep[son>>1]),son>>=1;
}
BNS get(){//获取堆顶
	BNS now=hep[1];int fa=1,son;hep[1]=hep[hep_size--];
	while((fa<<1)<=hep_size){
		if((fa<<1|1)>hep_size||hep[fa<<1]<hep[fa<<1|1]) son=fa<<1; else son=fa<<1|1;
		if(hep[son]<hep[fa]) swap(hep[son],hep[fa]),fa=son; else break;
	}return now;
}
bool DIJ_HEAP(int sx,int sy,int Road){//刷最短路
	memset(dis,127,sizeof dis);memset(vis,0,sizeof vis);
	hep_size=0,put(dis[sx]=0,sx);
	while(hep_size){
		BNS now=get();
		if(vis[now.id]) continue; if(now.id==sy) break;
		vis[now.id]=1;
		for(int j=lnk[now.id];j;j=e[j].nxt)
		  if(dis[now.id]+e[j].w<dis[e[j].to]) put(dis[e[j].to]=dis[now.id]+e[j].w,e[j].to);
	}return Road<dis[sy];
}
signed main(){
//	freopen("roads.in","r",stdin);
//	freopen("roads.out","w",stdout);
	n=read(),m=read();
	for(int i=1;i<=n;i++) fa[i]=i;
	for(int i=1;i<=m;i++) a[i]=(EDGE){read(),read(),read(),read()};
	sort(a+1,a+1+m);
	for(int i=1;i<=m;i++){
		int fx=Get(a[i].x),fy=Get(a[i].y);
		if(fx!=fy) fa[fx]=fy,ans+=a[i].c,add_e(a[i].x,a[i].y,a[i].l),add_e(a[i].y,a[i].x,a[i].l);else
		if(DIJ_HEAP(a[i].x,a[i].y,a[i].l)) ans+=a[i].c,add_e(a[i].x,a[i].y,a[i].l),add_e(a[i].y,a[i].x,a[i].l);
	}printf("%lld\n",ans);
	return 0;
}
```
