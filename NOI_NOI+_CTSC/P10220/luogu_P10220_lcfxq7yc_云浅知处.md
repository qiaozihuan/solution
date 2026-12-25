先考虑确定 $Q_1$：二分答案 $mid$ 然后做一遍 $O(N)$ 的 DP 即可。这里 $N=2^n$。

具体来说 DP 就是设 $f(u)$ 表示 $u$ 让子树内决策 $>mid$ 的最小代价，那么有
$$
f(u)=\begin{cases}f(ls)&,mn(rs)>mid\\
f(ls)+\min(f(rs),w_u)&,mn(rs)<mid\end{cases}
$$
其中 $mn(u)$ 表示 $u$ 子树内的最小叶子，$ls,rs$ 分别表示 $u$ 的左右儿子。

考虑在确定 $Q_1$ 之后，找到从根到 $Q_1$ 的链，依次剥出路径边上的 $O(\log N)$ 个子树，那么可以直接确定 $Q_2,\{Q_3,Q_4\},\{Q_5,Q_6,Q_7,Q_8\},\cdots$ 等等。这里集合表示内部的顺序尚未确定，但集合之间的顺序是确定的。

我们现在扔掉取到 $Q_1$ 时做的若干决策，来考虑最小化 $Q_2,\{Q_3,Q_4\},\{Q_5,Q_6,Q_7,Q_8\},\cdots$ 自己的字典序。发现这些部分之间几乎是独立的。依次考虑每个部分，我们来列一下优先级：

- 首先，$Q_1$ 需要能取到这个值，因此后面的部分需要预留够足够的 $K$ 使得它们能够修改一些决策，让子树内能走到的 min 能够 $>Q_1$。
- 接下来，这个部分前面的部分由于位置更靠前，优先级理应更高。

设 $\text{solve}(u,K)$ 为：算出 $u$ 子树内用不超过 $K$ 的代价能达到的最优解，以及达到这个最优解所需的最小代价。

我们维护当前剩下的魔力值 $K$，每次减掉前面用过的和为后面预留的，得到这个子树实际能用的魔力值 $K'$，递归进当前子树调用 $\text{solve}(v,K')$ 然后拼接上来即可。有一种情况是，有可能子树内用 $K'$ 的代价无法让这个子树的最优决策 $>Q_1$（也就是说我们在之前 DP 的时候，这里做的决策是直接花费 $w$ 而非 $f(rs)$），我们需要再调用一遍 $\text{solve}(v,K'-w_{fa(v)})$，然后同理拼接上来。

~~哎，我场上觉得这个东西简直太没道理了，但是打开 typora 一写又感觉贼对。wuwu~~

总复杂度大约 $O(N\log^2N)$。

```cpp
#include<bits/stdc++.h>

#define ll long long
#define fi first
#define se second
#define mk make_pair

using namespace std;

ll read(){
	ll x=0,f=1;char c=getchar();
	for(;!isdigit(c);c=getchar())if(c=='-')f=-1;
	for(;isdigit(c);c=getchar())x=x*10+c-'0';
	return f==1?x:-x;
}

mt19937 rnd(time(0));
int randint(int l,int r){return rnd()%(r-l+1)+l;}

template<typename T>void cmax(T &x,T v){x=max(x,v);}
template<typename T>void cmin(T &x,T v){x=min(x,v);}

#define ls(u) (u<<1)
#define rs(u) (u<<1|1)

const ll INF=1e12+1;
const int N=2e5+5;
ll f[N],w[N];
int q[N],n,m,mn[N],pos[N];
vector<int>vals[N];

void clr(){
	for(int i=1;i<=m;i++)q[i]=mn[i]=pos[i]=w[i]=f[i]=0,vals[i].clear();
}

int lim;
void DP(int u){
	if(u>=n)return f[u]=(q[u]<lim?INF:0ll),void();
	DP(ls(u)),DP(rs(u));
	f[u]=f[ls(u)];
	if(mn[rs(u)]<lim)f[u]+=min(w[u],f[rs(u)]);
}

pair<ll,vector<int> >solve(int u,ll K){
	ll tK=K;
	vector<int>ans;
	int L=0,R=vals[u].size()-1,res=0;
	while(L<=R){
		int mid=(L+R)>>1;
		lim=vals[u][mid],DP(u);
		if(f[u]<=K)res=mid,L=mid+1;
		else R=mid-1;
	}
	res=vals[u][res],lim=res,DP(u);
	ans.emplace_back(res);
	int v=pos[res];
	while(v!=u){
		if(v%2==0)K-=min(w[v>>1],f[v^1]);
		else K-=f[v^1];
		v>>=1;
	}
	v=pos[res];
	while(v!=u){
		if(v%2==0)K+=min(w[v>>1],f[v^1]);
		else K+=f[v^1];
		auto R=solve(v^1,K);
		if(R.se[0]<res){
			assert(v%2==0); 
			R=solve(v^1,K-w[v>>1]);
			K-=w[v>>1];
		}
		K-=R.fi,v>>=1;
		for(auto x:R.se)ans.emplace_back(x);	
	}
	return mk(tK-K,ans);
}

void solve(){
	n=read();ll K=read();n=(1<<n),m=2*n-1;

	for(int i=1;i<=n-1;i++)w[i]=read();
	for(int i=n;i<=m;i++)pos[q[i]=read()]=i;

	for(int i=n;i<=m;i++)mn[i]=q[i];
	for(int i=n-1;i>=1;i--)mn[i]=min(mn[ls(i)],mn[rs(i)]);

	for(int i=n;i<=m;i++)vals[i].emplace_back(q[i]);
	for(int i=n-1;i>=1;i--){
		vals[i]=vals[ls(i)];
		for(int x:vals[rs(i)])vals[i].emplace_back(x);
		sort(vals[i].begin(),vals[i].end());
	}

	auto [used,ans]=solve(1,K);
	for(int i=1;i<=n;i++)cout<<ans[i-1]<<" \n"[i==n];
	
	clr();
}

signed main(){

//	freopen("maze.in","r",stdin);
//	freopen("maze.out","w",stdout);

	int tt=read();while(tt--)solve();

	return 0;
}
```
