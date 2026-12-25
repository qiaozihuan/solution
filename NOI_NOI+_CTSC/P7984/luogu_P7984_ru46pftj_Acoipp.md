首先考虑终点只有 $1$ 的情况，那么我们使用线段树优化建图即可完成。

具体来说，我们把每一张票看作一个节点，票向其能够到达的点连边，然后能够买到票的点向票连边。

注意：只有**向票连的边**有边权，边权就是买票的花费，剩下的边边权为 $0$，最后相当于要对每个节点 $i$ 找到到 $1$ 节点的最短路，于是建反图直接 Dijkstra 即可。

这么做肯定是对的，因为我们一旦买了一张票之后，在最优解中一定不会重复买这一张票，如果重复买了一张票，那么一定可以舍弃其中的一张。

接下来考虑终点有 $1$ 和 $n$ 的情况，直观的想法就是找到一个点到 $1$ 和 $n$ 节点各自的最短路加起来即可，但是这样做显然是错的，因为重复经过一条边会被计算多次。

考虑避免这种情况，我们发现，对于任意一个点 $i$ 的到 $1$ 和 $n$ 的最优路径上一定存在一个点 $p$，满足 $p \to 1$ 和 $p \to n$ 的最短路不交，然后剩下 $i \to p$ 这一条路径。

于是从 $p$ 开始扩展即可。做法即把所有点的 $dis1_i+dis2_i$ 放到堆里面重新跑一遍 Dijkstra 即可，边权不变。

代码如下，仅供参考：

```cpp
#include<bits/stdc++.h>
#define ll long long
#define N 2000005
using namespace std;
inline char nc(){
	static char buf[1000000],*p=buf,*q=buf;
	return p==q&&(q=(p=buf)+fread(buf,1,1000000,stdin),p==q)?EOF:*p++;
}
inline ll read(){
	ll res = 0,w = 1;
	char c = nc();
	while(c<'0'||c>'9')w=(c=='-'?-1:w),c=nc();
	while(c<='9'&&c>='0')res=res*10+c-'0',c=nc();
	return res*w;
}
char obuf[1<<21],*p3=obuf; 
inline void pc(char c){ 
	p3-obuf<=(1<<20)?(*p3++=c):(fwrite(obuf,p3-obuf,1,stdout),p3=obuf,*p3++=c); 
} 
inline void write(ll x){ 
	if(x<0) pc('-'),x=-x; 
	if(x>9) write(x/10); 
	pc(x%10+'0'); 
}
struct node{
	ll id,x;
	bool operator<(const node& a)const{
		return a.x<x;
	}
};
priority_queue<node> que;
ll n,k,c,p,a,b,dis[N],tr_tot,tr[N],ne[N],la[N],to[N],val[N],i,et,dis1[N],dis2[N];
inline void merge(ll x,ll y,ll z){et++,ne[et]=la[x],la[x]=et,to[et]=y,val[et]=z;}
inline void build(ll s,ll t,ll p){
	if(s==t){
		tr[p] = s;
		return ;
	}
	tr[p] = ++tr_tot;
	build(s,(s+t)/2,2*p),build((s+t)/2+1,t,2*p+1);
	merge(tr[2*p],tr[p],0),merge(tr[2*p+1],tr[p],0);
}
inline void modify(ll l,ll r,ll c,ll s,ll t,ll p){
	if(l<=s&&t<=r) return merge(tr[p],c,0);
	if(l<=(s+t)/2) modify(l,r,c,s,(s+t)/2,2*p);
	if(r>(s+t)/2) modify(l,r,c,(s+t)/2+1,t,2*p+1);
}
inline void dijkstra(ll *dis,ll s,ll vals){
	if(s==-1) for(ll i=1;i<=tr_tot;i++) que.push((node){i,dis[i]});
	else dis[s] = vals,que.push((node){s,vals});
	while(que.size()){
		node tmp = que.top();
		que.pop();
		if(dis[tmp.id]!=tmp.x) continue;
		for(ll i=la[tmp.id];i;i=ne[i]){
			if(dis[to[i]]>tmp.x+val[i]){
				dis[to[i]]=tmp.x+val[i];
				que.push((node){to[i],dis[to[i]]});
			}
		}
	}
}
int main(){
	memset(dis1,0x3f,sizeof(dis1));
	memset(dis2,0x3f,sizeof(dis2));
	memset(dis,0x3f,sizeof(dis));
	n=read(),k=read(),tr_tot=n+k;
	build(1,n,1);
	for(i=1;i<=k;i++){
		c=read(),p=read(),a=read(),b=read();
		merge(i+n,c,p),modify(a,b,i+n,1,n,1);
	}
	dijkstra(dis1,1,0),dijkstra(dis2,n,0);
	for(i=1;i<=tr_tot;i++) dis[i]=min(dis[i],dis1[i]+dis2[i]);
	dijkstra(dis,-1,-1);
	for(i=1;i<=n;i++){
		if(dis[i]<=1e18) write(dis[i]),pc('\n');
		else write(-1),pc('\n');
	}
	return fwrite(obuf,p3-obuf,1,stdout),0;
} 
```
