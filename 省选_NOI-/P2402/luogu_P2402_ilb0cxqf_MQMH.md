首先看得出来这是网络流，但很多人可能会误以为这是费用流题目，很明显这不是，因为**牛可以同时走**。

所以我们便想到一个神奇的东西——**二分答案**。

所以我们可以先 floyd 预处理出所有点之间最短时间，然后二分最短时间 $mid$，把两点之间最短时间小于等于 $mid$ 的点加一条流量为 $inf$ 的边，跑一遍最大流，如果流量等于初始奶牛数量，说明时间可以更短，就往小的缩，反之亦然。

但是，这是**错误的**。

因为我们发现如果之间在两点之间这样建图，比如说这样：

![](https://cdn.luogu.com.cn/upload/image_hosting/b0cv8yzn.png)

点 $1 \to 3$，$1 \to 2$。

但 $3,2$ 之间不可达，如果直接建图会导致本来只能在 $1,2$ 或 $1,3$ 之间的流量在 $2,3$ 之间转移，所以我们可以拆个点，如下。

![](https://cdn.luogu.com.cn/upload/image_hosting/t56v52k8.png)

把一个点拆为入点，出点（对应 $o,i$）。

由出点连向入点，源点连向出点，入点连向汇点（注意，自己的出点也要连向自己的入点）。

这样做保证了流量只会在目标点之间流动，满足了要求。

然后详见代码


```cpp
#include<bits/stdc++.h>
using namespace std;
#define ll long long
inline void write(ll x) {static ll sta[35];ll top = 0;do {sta[top++] = x % 10, x /= 10;} while (x);while (top) putchar(sta[--top] + 48);}
inline ll read() {ll x = 0, w = 1;char ch = 0;while (ch < '0' || ch > '9') {  if (ch == '-') w = -1;ch = getchar();}while (ch >= '0' && ch <= '9') {x = x * 10 + (ch - '0'); ch = getchar(); }return x * w; }
const ll N=1e3+10,M=2e6+10,inf=0x3f3f3f3f3f3f3f3f;
ll to[M<<1],nxt[M<<1],w[M<<1],bh[N],tot=1;
ll head[N],st[N];
bool vis[N];
inline void add(ll u,ll v,ll z){
	to[++tot]=v;
	nxt[tot]=bh[u];
	w[tot]=z;
	bh[u]=tot;

	to[++tot]=u;
	nxt[tot]=bh[v];
	w[tot]=0;
	bh[v]=tot;
}
ll s,t;
inline bool bfs(){
	for(ll i=s;i<=t;i++){
		head[i]=bh[i];
		st[i]=0;
	}
	queue<ll>q;
	q.push(s);
	st[s]=0;vis[s]=1;
	while(q.size()){
		ll u=q.front();q.pop();
		vis[u]=0;
		for(ll i=bh[u];i;i=nxt[i]){
			ll v=to[i];
			if(w[i]&&!st[v]&&v!=s){
				st[v]=st[u]+1;
				if(!vis[v]){
					vis[v]=1;
					q.push(v);
				}
			}
		}
	}
	return st[t];
}
ll mxf=0;
ll dic(ll u,ll flow){
	vis[u]=1;
	if(u==t){
		mxf+=flow;return flow;
	}
	ll zy=0;
	for(ll i=head[u];i&&flow;i=nxt[i]){
		ll v=to[i];head[u]=i;
		if(w[i]&&(!vis[v]||v==t)&&st[v]==st[u]+1){
			ll jb=dic(v,min(w[i],flow));
			w[i]-=jb,w[i^1]+=jb;
			zy+=jb;flow-=jb;
			if(!flow)break;
		}
	}
	vis[u]=0;
	return zy;
}
ll n,m;
ll si[210],pi[210];
ll dis[210][210];
void floyd(){
	for(ll i=1;i<=n;i++)dis[i][i]=0;
	for(ll k=1;k<=n;k++){
		for(ll i=1;i<=n;i++){
			for(ll j=1;j<=n;j++){
				if(dis[i][k]+dis[k][j]<dis[i][j])dis[i][j]=dis[i][k]+dis[k][j];
			}
		}
	}
}//floyd 
int main(){
	n=read();m=read();
	s=0;t=2*n+1;
	ll sums=0,sump=0;
	memset(dis,0x3f3f,sizeof dis);
	for(ll i=1;i<=n;i++){
		si[i]=read();pi[i]=read();
		sums+=si[i];sump+=pi[i];
	} 
	for(ll i=1;i<=m;i++){
		ll u=read(),v=read(),val=read();
		dis[u][v]=dis[v][u]=min(val,dis[u][v]);
	}
	floyd();
	if(sums>sump){
		putchar('-');putchar('1');
		return 0;
	}//记得判无解 
	ll l=0,r=inf;
	ll ans=inf;
	while(l<r){
		ll mid=(l+r)/2;
		if(l>=100000000000000000){
			ans=-1;
			break;
		}//记得判无解 
		memset(bh,0,sizeof bh);
		tot=1;mxf=0;
		for(ll i=1;i<=n;i++){
			add(s,i,si[i]);add(i+n,t,pi[i]);
			add(i,i+n,inf);
		}
		for(ll i=1;i<=n;i++){
			for(ll j=1;j<=n;j++){
				if(i==j||mid<dis[i][j])continue;
				add(i,j+n,inf);
			}
		}
		while(bfs()){
			vis[t]=1;
			while(vis[t]){
				memset(vis,0,sizeof vis);
				dic(s,inf);
			} 
		}
		
		if(sums==mxf)r=mid,ans=mid;
		else l=mid+1;
	}
	if(ans>0)write(ans);
	else cout<<ans;
	//Accept (& v &)
	return 0;
}
```
