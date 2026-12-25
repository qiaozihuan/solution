## 题意

给出大小为 $n$ 的有根树，边有边权 $z_i,b_i$。有向路径 $P$ 的权值为 $f(P)=z_e(z_e+\sum\limits_{i\in P}b_i)+z_s^2$，其中 $s,e$ 分别为路径的始边与终边。求所有经过不超过 $k$ 条边的、其上点的深度递增的路径的最大权值。$1\le k\le n\le3\times10^5$。

## 题解

首先权值在边上不好看，容易转成等价的有点权**森林**。然后就是求所有自上而下的、点个数不超过 $k$ 的最大路径权值。我们想要化简掉 $\sum$，于是我们求出 $S_i$ 表示从根到 $i$ 的所有 $b_i$ 的和，那么 $\sum b_i=S_e-S_{fa(s)}$。接下来先给出一个 $\mathcal O(n\log^3 n)$ 的小常数写法，再给出 $\mathcal O(n\log^2 n)$ 的解法。

首先我们考虑按照路径结束点进行分类，即对于 $f(P)=g(s,e)=-z_e\cdot S_{fa(s)}+z_s^2+(z_e^2+z_eS_e)$，固定 $e$，求所有 $s$ 的答案。考虑重链剖分，我们希望能够求出一个区间内的 $s$ 的答案，实际上就是求 $\max_s\{-S_{fa(s)}\cdot z_e+z_s^2\}$。令 $z_e$ 为变量 $x$，那么就是求若干直线在 $x=z_e$ 时的最大值，故显然难度难于凸包类问题。于是我们用线段树维护区间内凸包，即：线段树上每个节点存储这个区间内所有点表示的直线所组成的凸包，容易证明建树的时空复杂度是 $\mathcal O(n\log n)$。询问时考虑拆分出来的每一个子区间，都可以在 $\mathcal O(\log n)$ 的时间复杂度内二分求出这个凸包的答案。于是总时间复杂度为 $\mathcal O(n\log^3 n)$，由于常数小且很难卡满，所以能过。

另一种做法是，这种带长度限制的树上路径相关问题可以考虑点分治。若我们考虑到某个联通块，此时统计经过重心的路径答案。做有根树问题时，只需要找出重心分出的子树中向原来根方向的那个，从而得到从重心向根的链，那么路径的起点就在这个链上，终点就在其他子树内/重心本身。

依旧固定结束点，那么我们需要的就是链靠近重心的一个前缀所对应的那些直线构成的凸包。于是我们将结束点按照到重心的距离进行分层。从重心向上依次向凸包内加入该点代表的直线，然后询问对应层上所有点的答案。注意有可能某些层没有被询问过，因为这些层比较靠近重心而链的长度较小，需要特殊处理。

接下来考虑如何动态维护凸包。由于加入的直线斜率不一定递增，所以需要用李超线段树维护；由于插入的是直线，所以插入与查询时间复杂度均为 $\mathcal O(\log n)$。由点分治的性质，每次处理的联通块大小总和是 $\mathcal O(n\log n)$ 的，所以总时间复杂度为 $\mathcal O(n\log^2 n)$。

## 代码

给出第二种思路的实现：

```cpp
#include<bits/stdc++.h>
#define eps 1e-6
#define inf 0x3f3f3f3f
#define INF 0x3f3f3f3f3f3f3f3f
using namespace std;
mt19937_64 rng(chrono::steady_clock::now().time_since_epoch().count());
typedef long long LL;
typedef long double LD;
typedef unsigned long long ULL;
typedef pair<int,int> pii;
#define fi first
#define se second
#define MOD 998244353
#define MAXN 300005
struct LiChao{
	int ls[MAXN],rs[MAXN];
	struct segment{
		LL K,B;
		int p;
		segment(){}
		segment(LL _K,LL _B,int _p){K=_K,B=_B,p=_p;}
		LL operator ()(LL x){return K*x+B;}
	}tr[MAXN*2];
	int idx,rt;
	void clear(){idx=0,rt=0;}
	void Ins(int &k,int l,int r,segment L){
		if(!k){
			k=++idx,tr[k]=L;
			ls[k]=rs[k]=0;
			return;
		}
		int mid=(l+r)>>1;
		if(L(mid)>tr[k](mid))swap(L,tr[k]);
		if(L(l)>tr[k](l))Ins(ls[k],l,mid,L);
		if(L(r)>tr[k](r))Ins(rs[k],mid+1,r,L);
	}
	pair<LL,int> ask(int k,int l,int r,int x){
		if(!k)return make_pair(-INF,0);
		pair<LL,int> res=make_pair(tr[k](x),tr[k].p);
		int mid=(l+r)>>1;
		if(x<=mid)res=max(res,ask(ls[k],l,mid,x));
		else res=max(res,ask(rs[k],mid+1,r,x));
		return res;
	}
}T;
using seg=LiChao::segment;
int n,k,z[MAXN],b[MAXN],fa[MAXN];
LL S[MAXN],ans;
vector<int>G[MAXN],v[MAXN];
void dfs1(int x){
	for(int i:G[x]){
		v[x-1].push_back(i-1),fa[i-1]=x-1;
		if(x-1)v[i-1].push_back(x-1);
		dfs1(i);
	}
}
void dfs2(int x,int fa){
	S[x]=S[fa]+b[x];
	for(int i:v[x])if(i!=fa)dfs2(i,x);
}
int mnmx,cent,siz[MAXN],Siz;
bool bl[MAXN],fl[MAXN];
void getsiz(int x,int fa){
	siz[x]=1,fl[x]=0;
	for(int i:v[x])if(i!=fa&&!bl[i])
		getsiz(i,x),siz[x]+=siz[i];
}
void getcenter(int x,int fa){
	int mx=Siz-siz[x];
	for(int i:v[x])if(i!=fa&&!bl[i])
		mx=max(mx,siz[i]);
	if(mx<mnmx)mnmx=mx,cent=x;
	for(int i:v[x])if(i!=fa&&!bl[i])
		getcenter(i,x);
}
void solve(int x,int blo){
	// Get Center
	mnmx=inf,cent=0;
	getsiz(x,blo),Siz=siz[x];
	getcenter(x,blo);
	// Get Upward-Chain (Down to Up)
	vector<int>chain(1);
	int now=cent;
	while(1){
		chain.push_back(now),fl[now]=1;
		now=fa[now];
		if(!now||bl[now])break;
	}
	// Get BFS layers
	vector<vector<int> >layer(1);
	layer[0].push_back(cent);
	int t;
	for(t=0;t<k;t++){// t->t+1
		if(layer[t].size()==0)break;
		layer.push_back(vector<int>());
		for(int x:layer[t]){
			for(int i:v[x])if(!fl[i]&&!bl[i])
				layer[t+1].push_back(i),fl[i]=1;
		}
	}
	T.clear();
	for(int i=1;i<=k;i++){
		if(i<(int)chain.size()){
			int now=chain[i];
			T.Ins(T.rt,1,100000,seg{-S[fa[now]],1ll*z[now]*z[now],now});
		}else if(layer.size()<=k-i){i=k-layer.size();continue;}
		if(layer.size()<=k-i)continue;
		for(int x:layer[k-i]){
			LL mx=T.ask(T.rt,1,100000,z[x]).fi;
			ans=max(ans,mx+z[x]*(z[x]+S[x]));
		}
	}
	{vector<vector<int> >tem;swap(layer,tem);}
	{vector<int>tem;swap(chain,tem);}
	bl[cent]=1;
	for(int t:v[cent])if(!bl[t])solve(t,cent);
}
signed main(){
	cin>>n>>k;
	vector<int>p_(n+1),z_(n+1),b_(n+1);
	for(int i=2;i<=n;i++)cin>>p_[i],G[p_[i]].push_back(i);
	for(int i=2;i<=n;i++)cin>>z_[i],z[i-1]=z_[i];
	for(int i=2;i<=n;i++)cin>>b_[i],b[i-1]=b_[i];
	dfs1(1),n--,dfs2(0,0);
	for(int i:v[0])solve(i,0);
	cout<<ans;
	
	return 0;
}
```
