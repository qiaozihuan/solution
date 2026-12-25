# Solution

根据最优结构调整，可以改写为：从 $e$ 点出发，到每个点去收集能量。每个点初始有能量 $s \times m_i$，每秒会损失 $m_i$ 个能量。

因此你访问的点集一定时，初始能量和为定值，我们需要损失的能量尽量少。

显然损失的能量可以用状压 DP 实现，这个好像比较简单，先预处理两两最短路，再暴力转移即可。

这样每个集合 $S$ 都有最优的损失能量 $f_S$。相当于我们需要计算 $sw_S -f_S$ 的最大值（其中 $w_S$ 表示集合 $S$ 的 $m_i$ 之和）。

注意到如果 $f_S$ 用的时间超过了 $s$，那么必定有一个点带来了负的代价，错解不优直接忽略。

而这个一次函数的形式用动态开点李超线段树直接维护即可。

众所周知，我的素质比较低下，直接使用 `__int128` 而避开了对值域的估计。反正也就常数大一点。

```cpp
#include<bits/stdc++.h>
#define int long long
#define ffor(i,a,b) for(int i=(a);i<=(b);i++)
#define roff(i,a,b) for(int i=(a);i>=(b);i--)
using namespace std;
const int MAXN=20,MAXM=(1<<18)+10;
int n,m,q,c[MAXN];
__int128 dis[MAXN][MAXN],dp[MAXN][MAXM],sum[MAXM];
namespace DS {
	#define mid (l+r>>1)
	struct SEG {__int128 k,b;__int128 f(__int128 x) {return k*x+b;}}t[MAXM];
	int rt,tot,ls[MAXM],rs[MAXM];
	void update(int &u,int l,int r,SEG sg) {
		if(!u) return u=++tot,t[u]=sg,void();
		if(l==r) return ;
		if(t[u].f(mid)<sg.f(mid)) swap(t[u],sg);
		if(t[u].k>=sg.k) update(ls[u],l,mid,sg);
		else update(rs[u],mid+1,r,sg);
		return ;
	}
	__int128 query(int u,int l,int r,int pos) {
		if(!u) return 0;
		__int128 ans=t[u].f(pos);
		if(l!=r) ans=max(ans,(pos<=mid)?query(ls[u],l,mid,pos):query(rs[u],mid+1,r,pos));
		return ans;
	}
	void init(void) {return memset(ls,0,sizeof(ls)),memset(rs,0,sizeof(rs)),tot=0,rt=0,void();}
};
int ans[MAXM];
vector<pair<int,int>> qr[MAXN];
signed main() {
	ios::sync_with_stdio(false),cin.tie(0),cout.tie(0);
	cin>>n>>m; memset(dis,0x3f,sizeof(dis));
	ffor(i,1,n) cin>>c[i];
	ffor(i,1,m) {int u,v,w;cin>>u>>v>>w,dis[u][v]=min(dis[u][v],(__int128)w);}
	ffor(k,1,n) ffor(i,1,n) ffor(j,1,n) dis[i][j]=min(dis[i][j],dis[i][k]+dis[k][j]);
	ffor(i,1,(1<<n)-1) ffor(j,1,n) if(i&(1<<j-1)) sum[i]+=c[j];
	memset(dp,0x3f,sizeof(dp));
	ffor(i,1,n) dp[i][(1<<i-1)]=0;
	ffor(s,1,(1<<n)-1) ffor(t,1,n) if(s&(1<<t-1)) ffor(l,1,n) if(dis[l][t]<=LONG_LONG_MAX) if((s&(1<<l-1))&&l!=t) dp[t][s]=min(dp[t][s],dp[l][s-(1<<t-1)]+dis[l][t]*sum[s-(1<<t-1)]);
	cin>>q;
	ffor(i,1,q) {
		int s,e;
		cin>>s>>e;
		qr[e].push_back({s,i});	
	}
	ffor(i,1,n) {
		DS::init();
		ffor(s,1,(1<<n)-1) if(s&(1<<i-1)) DS::update(DS::rt,1,1000000000,{sum[s],-dp[i][s]});
		for(auto pr:qr[i]) ans[pr.second]=DS::query(1,1,1000000000,pr.first);	
	}
	ffor(i,1,q) cout<<ans[i]<<'\n';
	return 0;
}
```
