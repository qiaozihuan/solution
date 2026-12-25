不能购买的情况显然是一个最大权闭合子图的板子，对所有的依赖关系建反图即可。为了解决这个问题，我们考虑一下最大权闭合子图的工作原理：把新图划分成两个部分，和源点在一个部分的就是要选的点。先假设选上了所有正权点，当我们选上一个负权点的时候，要切断它和汇点的边，损耗增加；当我们放弃一个正权点的时候，要切断它和源点的连边，损耗也增加，因而最终的答案就是所有正权点的权值和减去新图的最小割。

在这个问题中，我们通过直接购买的方式获得一个技术的操作，放在模型中等价于是在图上割去一条边，将这个点划分到源点的方向去，且该点连边向的所有点都不必须要选。

为了达到分离该点和该点连向的所有点的目的，我们不难想到将一个技术点 $i$ 拆成两个（一个入点和一个出点），原图上连进来的边都连向入点，容量仍为 $\infty$；原图上连出去的边和连向汇点的边都从出点出发，原图上的边容量为 $\infty$，连向汇点的边容量为 $h_i$；入点与出点之间连一条权值为 $f_i$ 的边，表示割去这条边后，这个点就被选到“已拥有”的部分去了，其它点不再对它产生影响。对于产品点，仍然是按照原图上的连边方式连容量为 $\infty$ 的边，从源点向它连容量为 $g_i$ 的边即可。最终用总收益减去该图的最小割即得到答案。

不难发现该图可以表示题目中的所有操作：
1. 割去源点与产品之间的连边，表示放弃得到一个产品的收益。

2. 割去技术点出点与汇点之间的连边，表示研发一个技术，花费 $h_i$，且由于出点直接连向其它技术点，代表这个点所依赖的所有技术都必须拥有。

3. 割去技术点入点与出点之间的连边，表示直接购买一个技术，割开后入点不再与汇点存在任何通路，代表其它点是否选择不影响该点的情况。

```cpp
#include<bits/stdc++.h>
#define rep(i,j,k) for(int i=j;i<=k;i++)
#define repp(i,j,k) for(int i=j;i>=k;i--)
#define ls(x) x*2
#define rs(x) x*2+1
#define lowbit(x) x&(-x)
#define pii pair<int,int>
#define mp make_pair
#define fir first
#define sec second 
#define int long long
using namespace std;
typedef long long ll;
const int N=305,M=40005,mo=1e9+7,inf=1e18+7;
inline void read(int &p){
	int x=0,w=1;
	char ch=getchar();
	while(!isdigit(ch)){
		if(ch=='-')w=-1;
		ch=getchar();
	}
	while(isdigit(ch)){
		x=(x<<1)+(x<<3)+ch-'0';
		ch=getchar();
	}
	p=x*w;
}
int n,m,p,q,tot;
struct edge{
	int to,nxt,val;
}e[M*2];
int fir[N],np=1,st[N];
void add(int x,int y,int w){
	e[++np]=(edge){y,fir[x],w};
	fir[x]=np;
}
int ans=0;
int dep[N];
bool bfs(){
	queue<int>q;
	rep(i,0,tot)
	    dep[i]=0;
    dep[0]=1,q.push(0);
    while(!q.empty()){
    	int x=q.front();
    	q.pop();
    	st[x]=fir[x];
    	for(int i=fir[x];i;i=e[i].nxt){
    		if(!e[i].val)continue;
    		int j=e[i].to;
    		if(dep[j])continue;
    		dep[j]=dep[x]+1,q.push(j);
    	}
    }
    return dep[tot];
}
int dinic(int x,int num){
	if(x==tot)return num;
	int res=num;
	for(int i=st[x];i;i=e[i].nxt){
		int j=e[i].to;
		st[x]=i;
		if(dep[j]!=dep[x]+1||!e[i].val)continue;
		int gnum=dinic(j,min(res,e[i].val));
		e[i].val-=gnum,e[i^1].val+=gnum,res-=gnum;
		if(!res)break;
	}
	return num-res;
}
signed main(){
	read(n),read(m),read(p),read(q);
	tot=2*n+m+1;
	rep(i,1,n){
		int x;
		read(x),add(i,i+n,x),add(i+n,i,0); 
	}
	rep(i,1,n){
		int x;
		read(x),add(i+n,tot,x),add(tot,i+n,0);
	}
	rep(i,1,m){
		int x;
		read(x),ans+=x,add(0,2*n+i,x),add(2*n+i,0,0);
	}
	rep(i,1,p){
		int x,y;
		read(x),read(y),add(y+2*n,x,inf),add(x,y+2*n,0);
	}
	rep(i,1,q){
		int x,y;
		read(x),read(y),add(y+n,x,inf),add(x,y+n,0);
	}
	while(bfs())
	    ans-=dinic(0,inf);
	printf("%lld\n",ans);
	return 0;
}
```
