这个做法目前在洛谷和 UOJ 都是独一档快的最优解，但是复杂度未知也不知道能不能卡掉。

$x$ 到其它点的 dis 总和就是加上 $x\to 1$ 权值为 $-dep_x$ 之后跑从 1 开始的最短路（这里 $dep$ 就是从自己到根的距离）再加上 $dis(x,1)\times cnt$ 其中 $cnt$ 是有多少点能够到达。再把 $x$ 到 $1$ 的链上的点这些算错的部分特殊处理一下。

也可以从类似物理中势能的角度理解，由于每个 $x$ 到 1 的最短路就是 $dep_x$，所以可以固定 $dis_1=0$ 为零势面，由于自己的最短路完全优于父亲的最短路，所以一个点多加的那条边给 $dis$ 带来的修改在完全处理完当前这棵子树之后进行撤销。

因为有负权边所以跑的 spfa。

```cpp
#include<cstdio>
#include<vector>
#include<queue>
#include<cstring>
#include<iostream>
#include<algorithm>
#include<ctime>
#include<random>
#include<assert.h>
#define pb emplace_back
#define mp make_pair
#define fi first
#define se second
#define dbg(x) cerr<<"In Line "<< __LINE__<<" the "<<#x<<" = "<<x<<'\n'
#define dpi(x,y) cerr<<"In Line "<<__LINE__<<" the "<<#x<<" = "<<x<<" ; "<<"the "<<#y<<" = "<<y<<'\n'
#define DE(fmt,...) fprintf(stderr, "Line %d : " fmt "\n",__LINE__,##__VA_ARGS__)
using namespace std;
typedef long long ll;
typedef unsigned long long ull;
typedef pair<int,int>pii;
typedef pair<ll,int>pli;
typedef pair<ll,ll>pll;
typedef pair<int,ll>pil;
typedef vector<int>vi;
typedef vector<ll>vll;
typedef vector<pii>vpii;
typedef vector<pll>vpll;
template<typename T>T cmax(T &x, T y){return x=x>y?x:y;}
template<typename T>T cmin(T &x, T y){return x=x<y?x:y;}
template<typename T>
T &read(T &r){
	r=0;bool w=0;char ch=getchar();
	while(ch<'0'||ch>'9')w=ch=='-'?1:0,ch=getchar();
	while(ch>='0'&&ch<='9')r=r*10+(ch^48),ch=getchar();
	return r=w?-r:r;
}
template<typename T1,typename... T2>
void read(T1 &x,T2& ...y){read(x);read(y...);}
const int mod=998244353;
const int N=280010;
const ll inf=0x3f3f3f3f3f3f3f3f;
inline int all(int x){return (1<<x)-1;}
int n,m;
int a[N],vis[N],ok[N];
ll dep[N],dis[N],ans;
ll sum,cnt;
queue<int>q;
vpii eg[N];
void ins(int x){
	if(dis[x]!=inf)sum+=dis[x],cnt++;
}
void del(int x){
	if(dis[x]!=inf)sum-=dis[x],cnt--;
}
void spfa(vpll &vec){
	while(!q.empty()){
		int x=q.front();q.pop();
		vis[x]=0;
		for(auto i:eg[x]){
			int v=i.fi,w=i.se;
			if(dis[v]>dis[x]+w){
				del(v);
				if(!ok[v]){
					vec.pb(mp(v,dis[v]));
					ok[v]=1;
				}
				dis[v]=dis[x]+w;
				ins(v);
				if(!vis[v]){
					q.push(v);
					vis[v]=1;
				}
			}
		}
	}
}
void dfs(int x){
	if(x>all(n))return ;
	int lac=cnt;
	ll las=sum;
	vpll vec;vec.pb(mp(x,dis[x]));ok[x]=1;
	del(x);dis[x]=-dep[x];q.push(x);ins(x);
	spfa(vec);
	{
		int y=x;
		ll now=0,s=sum,c=cnt;
		ll r=0;
		while(y){
			--c;
			now+=r;
			r+=a[y];
			s-=dis[y];
			y>>=1;
		}
		now+=dep[x]*c+s; 
		ans=(ans+now%mod)%mod;
	}
	dfs(x*2);
	dfs(x*2+1);
	cnt=lac;sum=las;
	for(auto i:vec)ok[i.fi]=0,dis[i.fi]=i.se;
}
signed main(){
	#ifdef do_while_true
		assert(freopen("trade.in","r",stdin));
		assert(freopen("trade.out","w",stdout));
	#endif
	read(n,m);
	for(int i=2;i<=all(n);i++)dep[i]=dep[i/2]+read(a[i]),eg[i].pb(mp(i/2,a[i]));
	for(int i=1,u,v,w;i<=m;i++){
		read(u,v,w);
		eg[u].pb(mp(v,w));
	}
	memset(dis,0x3f,sizeof(dis));
	dis[1]=0;ins(1);
	q.push(1);
	vpll vec;spfa(vec);
	dfs(1);
	cout << ans << '\n';
    #ifdef do_while_true
//		cerr<<'\n'<<"Time:"<<1.0*clock()/CLOCKS_PER_SEC*1000<<" ms"<<'\n';
	#endif
	return 0;
}
```
