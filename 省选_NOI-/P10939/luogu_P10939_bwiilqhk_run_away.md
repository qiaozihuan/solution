## 题意

一张 $n\times m$ 的棋盘，上面有 $k$ 个点禁止放棋子，求至多可以放多少个国际象棋中的马，使得这些马无法互相攻击。

## 分析

考虑先填满棋盘，然后删去最少的点来满足条件。

这是网络流的最小割模型，把每个格点向可以攻击到的点连权值为 $+\infty$ 的边，表示这两个点只能留一个。

接下来把格点黑白染色，让图变成一张二分图，显然可以按照横纵坐标的奇偶性染。

从起点向左部点连权值为 $1$ 的边，从右部点向终点连权值为 $1$ 的边，表示删掉这些点的代价为 $1$。

跑最小割即可。

## Code

```cpp
#include<bits/stdc++.h>
typedef long long ll;
typedef unsigned long long ull;
typedef __int128_t int128;
using namespace std;
// static char buf[100],*p1=buf,*p2=buf,obuf[100],*p3=obuf;
// #define getchar() p1==p2&&(p2=(p1=buf)+fread(buf,1,100,stdin),p1==p2)?EOF:*p1++
// #define putchar(x) (p3-obuf<100)?(*p3++=x):(fwrite(obuf,p3-obuf,1,stdout),p3=obuf,*p3++=x)
mt19937_64 rnd(chrono::system_clock::now().time_since_epoch().count());
#define dbg(x) cout<<#x<<": "<<x<<"\n"
#define usetime() printf("time: %.3lfs\n",clock()*1.0/CLOCKS_PER_SEC)
inline ll read(){ll x=0,f=1;char c=getchar();while(c<48||c>57){if(c==45)f=0;c=getchar();}while(c>47&&c<58)x=(x<<3)+(x<<1)+(c^48),c=getchar();return f?x:-x;}
inline void write(ll x){if(!x){putchar(48);putchar('\n');return;}short top=0,s[40];if(x<0)x=-x,putchar(45);while(x)s[top++]=x%10^48,x/=10;while(top--)putchar(s[top]);putchar('\n');}
namespace tobe{
	const ll maxn=1e2+5,mod=998244353;
	ll n,m,k,dx[9]={-1,1,2,2,1,-1,-2,-2},dy[9]={-2,-2,-1,1,2,2,1,-1};
    bool vis[maxn][maxn],flag[maxn*maxn];
    ll s,t,lvl[maxn*maxn],head[maxn*maxn],tot=1,now[maxn*maxn];
    struct edge{
    	ll to,nxt,val;
    }e[maxn*maxn*16];
    inline void add(ll u,ll v,ll w){
    	e[++tot]={v,head[u],w};
    	head[u]=tot;
    	e[++tot]={u,head[v],0};
    	head[v]=tot;
    }
    inline bool bfs(){
		memset(lvl,0,sizeof(lvl));lvl[s]=1;
		queue<ll>q;q.push(s);now[s]=head[s];
		while(!q.empty()){
			ll u=q.front();q.pop();
			for(ll i=head[u];i;i=e[i].nxt){
				ll v=e[i].to,w=e[i].val;
				if(w>0&&!lvl[v]){
					lvl[v]=lvl[u]+1;
					q.push(v);now[v]=head[v];
					if(v==t)return 1;
				}
			}
		}
		return 0;
	}
	inline ll dfs(ll u,ll f){
		if(u==t)return f;
		ll tmp=f;
		for(ll i=now[u];i&&tmp;i=e[i].nxt){
			now[u]=i;
			ll v=e[i].to,w=e[i].val;
			if(w&&lvl[v]==lvl[u]+1){
				ll k=dfs(v,min(w,tmp));
				if(!k)lvl[v]=0;
				e[i].val-=k,e[i^1].val+=k;
				tmp-=k;
			}
		}	
		return f-tmp;
	}
    inline ll id(ll x,ll y){return (x-1)*m+y;}
    inline void mian(){
    	n=read(),m=read(),k=read();
    	ll ans=n*m;
    	for(ll i=1;i<=k;++i){
    		ll x=read(),y=read();
    		if(!vis[x][y])--ans;
    		vis[x][y]=1;
    	}
    	for(ll i=1;i<=n;++i){
    		for(ll j=1;j<=m;++j){
    			if((i+j&1)==0||vis[i][j])continue;
    			for(ll k=0;k<8;++k){
    				ll x=i+dx[k],y=j+dy[k];
    				if(x<1||y<1||x>n||y>m||vis[x][y])continue;
    				add(id(i,j),id(x,y),INT_MAX);
    			}
    		}
    	}
    	s=0,t=n*m+1;
    	for(ll i=1;i<=n;++i){
    		for(ll j=1;j<=m;++j){
    			if((i+j)&1)add(s,id(i,j),1);
    			else add(id(i,j),t,1);
    		}
    	}
    	while(bfs())ans-=dfs(s,INT_MAX);
    	write(ans);
    }
}
signed main(){
    // freopen(".in","r",stdin);
    // freopen(".out","w",stdout);
    ll t=1;
    while(t--)tobe::mian();
    // fwrite(obuf,p3-obuf,1,stdout);
    return 0;
}
```
