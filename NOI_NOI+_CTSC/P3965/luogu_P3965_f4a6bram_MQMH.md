# 省流：弱化版[p4003](https://www.luogu.com.cn/problem/P4003)
# 思路
首先看到满足要求，费用最小，想到费用流（别问我为什么不是状压，因为我不会。

有看到四个方向网格图，想到 p4003（没错，那是我切的第一道黑题。

没想到（做过）也没关系，我们来看题

首先能发现规律：

1. 在一个符合标准的图中，所有格子出度入度都为 $1$。

出度为 $1$ 显然，入度我们来理解下。先假设有一条路径可以满足要求，那么如果这条路径的格子被这条路径外的格子指定时，在路径外的格子则永远无法在回到原位，因为它会在这条满足要求的路径上一直打转。当一个格子没有入度时，它则无法被其他格子到达，显然也不能绕一圈回到原位。所以在一个满足要求的图中每个格子入度都为 $1$。

2. 在一个符合标准的图中，所有路径不相交。

很明显不用细说了，性质一已经说明了。

所以说会有一个思路：把每个格子当做点，然后向四联通（注意，这题超界是从另一端出来）的格子匹配，用费用流，这样既保证了满足条件（最大流实用点），也满足了最优（最小费用。

# 具体做法
把每个格子拆成两个点，$u$ 和 $u1$。

以 $u$ 为出点，源点 $s$ 向它连容量 $1$，费用 $0$ 的边，接着它向四联通格子的出点 $v1$ 连容量为 $1$ 的边，费用则是看格子 $u$ 原本的方向，朝向原方向的格子连费用为 $0$ 的边，其他的连费用为 $1$ 的边，用来匹配。

以 $u1$ 为入点，向汇点 $t$ 连容量为 $1$，费用为 $0$ 的边。

这样建图相当于建了个带权的二分图，用最小费用最大流跑最大匹配，因为本题图的性质，会是一个完美匹配，满足题意，同时费用最小。

看看洒家的代码：

```cpp
#include<bits/stdc++.h>
using namespace std;
#define ll int
#define Gc() (iS==iT?(iT=(iS=ibuf)+fread(ibuf,1,__SIZE,stdin),(iS==iT?EOF:*iS++)):*iS++)
namespace io{const int __SIZE=(1<<21)+1;char ibuf[__SIZE],*iS,*iT,obuf[__SIZE],*oS=obuf,*oT=oS+__SIZE-1,__c,qu[55];int __f,qr,_eof;inline void flush(){fwrite(obuf,1,oS-obuf,stdout),oS=obuf;}inline void gc(char&x){x=Gc();}inline void pc(char x){*oS++=x;if(oS==oT)flush();}inline void pstr(const char*s){int __len=strlen(s);for(__f=0;__f<__len;++__f)pc(s[__f]);}inline void gstr(char *s){for(__c=Gc();__c<32||__c>126||__c==' ';)__c=Gc();for(;__c>31&&__c<127&&__c!=' '&&__c!='\n'&&__c!='\r';++s,__c=Gc())*s=__c;*s=0;}template<class I>inline bool gi(I&x){_eof=0;for(__f=1,__c=Gc();(__c<'0'||__c>'9')&&!_eof;__c=Gc()){if(__c=='-')__f=-1;_eof|=__c==EOF;}for(x=0;__c<='9'&&__c>='0'&&!_eof;__c=Gc())x=x*10+(__c&15),_eof|=__c==EOF;x*=__f;return!_eof;}template<class I>inline void print(I x){if(!x)pc('0');if(x<0)pc('-'),x=-x;while(x)qu[++qr]=x%10+'0',x/=10;while(qr)pc(qu[qr--]);}struct Flusher_{~Flusher_(){flush();}}io_flusher_;}using io::pc;using io::gc;using io::pstr;using io::gstr;using io::gi;using io::print;
ll read() {ll x = 0, w = 1;char ch = 0;while (ch < '0' || ch > '9') {  if (ch == '-') w = -1;ch = getchar();}while (ch >= '0' && ch <= '9') {x = x * 10 + (ch - '0'); ch = getchar(); }return x * w; }
void write(ll x) {static ll sta[35];ll top = 0;do {sta[top++] = x % 10, x /= 10;} while (x);while (top) putchar(sta[--top] + 48);}
const ll N=1e4+10,M=1e5+10,inf=0x3f3f3f3f;
const ll dx[4]={-1,0,1,0},dy[4]={0,1,0,-1};
ll to[M<<1],nxt[M<<1],w[M<<1],c[M<<1],bh[N];
ll head[N];
ll tot=1;
inline void add(ll u,ll v,ll z,ll cost){
	to[++tot]=v;
	nxt[tot]=bh[u];
	w[tot]=z;
	c[tot]=cost;
	bh[u]=tot;
	
    to[++tot]=u;
	nxt[tot]=bh[v];
	w[tot]=0;
	c[tot]=-cost;
	bh[v]=tot;
}
ll s,t;
ll d[N];bool vis[N];
inline bool spaf(){
	for(int i=s;i<=t;i++){
		d[i]=inf;vis[i]=0;head[i]=bh[i];
	}
	queue<ll>jb;
	jb.push(s);vis[s]=1;
	d[s]=0;
	while(!jb.empty()){
		ll u=jb.front();jb.pop();
		vis[u]=0;
		for(ll i=bh[u];i;i=nxt[i]){
			ll v=to[i];
			if(w[i]&&d[v]>d[u]+c[i]){
				d[v]=d[u]+c[i];
				if(!vis[v]){
					vis[v]=1;
					jb.push(v);
				}
			}
		}
	}
	return d[t]!=inf;
}
ll ans=0;
ll dinic(ll u,ll flow){
	ll zy=0;vis[u]=1;
	if(u==t)return flow;
	for(ll i=head[u];i&&zy<=flow;i=nxt[i]){
		ll v=to[i];head[u]=i;
		if(w[i]&&d[v]==d[u]+c[i]&&(!vis[v]||v==t)){
			ll jb=dinic(v,min(w[i],flow-zy));
			zy+=jb;w[i]-=jb;w[i^1]+=jb;
			ans+=jb*c[i];
		}
	}
    vis[u]=0;
	return zy;
}
//前面板子 
ll n,m;
ll id(ll i,ll j){
	return (i-1)*m+j;
}
ll mp[30][30];
void jt(ll i,ll j){//见图 
	ll u=id(i,j),u1=u+n*m;
	add(s,u,1,0);add(u1,t,1,0);
	for(ll k=0;k<4;k++){//0上1右2下3左 
		ll vx=i+dx[k],vy=j+dy[k];
		if(vx<1)vx=n;if(vx>n)vx=1;
		if(vy<1)vy=m;if(vy>m)vy=1;
		//判超界 
		ll v=id(vx,vy),v1=v+n*m;
		if(k==mp[i][j]){
			add(u,v1,1,0);
		}else add(u,v1,1,1);
		//看方向 
	}
}
int main(){
	n=read();m=read();
	s=0,t=n*m*2+1;
	for(ll i=1;i<=n;i++){
		string s;cin>>s;
		for(ll j=1;j<=m;j++){
			if(s[j-1]=='L')mp[i][j]=3;
			else if(s[j-1]=='D')mp[i][j]=2;
			else if(s[j-1]=='R')mp[i][j]=1;
			else mp[i][j]=0;
			//0上1右2下3左 
		}
	}
	for(ll i=1;i<=n;i++){
		for(ll j=1;j<=m;j++){
			jt(i,j);
		}
	}
	while(spaf()){
		vis[t]=1;
		while(vis[t]){
			memset(vis,0,sizeof vis);
			dinic(s,inf);
		}
	}
	cout<<ans;
	return 0;
}
```
感谢观看。

对了建议把 p4003 做了，很有意思的题，当做此题升级版即可。
