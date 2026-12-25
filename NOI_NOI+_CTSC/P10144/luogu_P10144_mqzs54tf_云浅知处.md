注意到我们只关心 $h_i,2L-h_i$ 和 $h_{i+1},2L-h_{i+1}$ 之间两两的大小关系。当两个数的选择分别为 $(h_i,h_{i+1})$ 或者 $(2L-h_i,2L-h_{i+1})$ 时，这两个数的大小关系都和 $L$ 无关；否则这只和 $2L$ 与 $h_i+h_{i+1}$ 的大小关系有关。

由于一共只有不超过 $n-1$ 种不同的 $h_i+h_{i+1}$，因此本质不同的 $L$ 至多只有 $n$ 种。枚举 $L$ 的取值，考虑一个区间在确定了 $L$ 的取值之后该如何判定是否合法。

仍然是考虑 $h_i,2L-h_i,h_{i+1},2L-h_{i+1}$ 这四个数之间的大小关系。不妨先来考虑 $h_i\neq h_{i+1}$ 的情形，记这四个数分别为 $a_1,a_2,b_1,b_2$，由于我们一定可以调整 $L$ 使得 $2L\neq h_i+h_{i+1}$，这样，这四个数的大小关系就要么是 $\min(b_1,b_2)<\min(a_1,a_2)<\max(a_1,a_2)<\max(b_1,b_2)$，也就是 $b$ 的取值把 $a$ 夹在中间；要么是 $a$ 的取值把 $b$ 夹在中间。

我们把这两种分别记为 $\{2,3\}\to \{1,4\}$ 和 $\{1,4\}\to \{2,3\}$。如果是前者，不管前面取 $2$ 还是 $3$ 后面都只能取 $4$；如果是后者，前一个必须取 $1$ 否则直接无解，然后后一个一定会取 $2$。发现这要求区间必须形如先一段 $\{1,4\}\to \{2,3\}$，然后是 $\{2,3\}\to \{1,4\}$。需要特殊考虑一下 $h_i=h_{i+1}$ 的情况，这时一定前一个取较小值，后一个取较大值，那么要求 $h_{i-1},h_i$ 形如 $14/23$，$h_{i+1},h_{i+2}$ 形如 $23/14$。

- 其实这就是官方题解得到的结论：$p_i=\max(h_i,2L-h_i)$ 单谷。

考虑从小到大枚举 $L$ 的取值，每个 $(i,i+1)$ 至多从 $23/14$ 变成 $14/23$ 一次，或者是反过来变一次。维护合法的极长连续段即可算出每个 $i$ 向右最多延伸多少。一个更好写的写法是：套路地换个维度，倒着扫序列维，数据结构维护 $L$ 那一维就只需要做区间覆盖和全局求 max 了。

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

template<typename T>
void cmax(T &x,T v){x=max(x,v);}
template<typename T>
void cmin(T &x,T v){x=min(x,v);}

const int N=5e5+5;
int n;
ll h[N];
const ll INF=1e15;
int t[N],R[N];

struct sgt{
	int lz[N<<2],d[N<<2];
	#define ls(p) (p<<1)
	#define rs(p) (p<<1|1)
	void app(int f,int p){d[p]=f,lz[p]=f;}
	void pushup(int p){d[p]=max(d[ls(p)],d[rs(p)]);}
	void pushdown(int p){
		if(lz[p]==-1)return ;
		app(lz[p],ls(p)),app(lz[p],rs(p)),lz[p]=-1;
	}
	void build(int l,int r,int p){
		lz[p]=-1,d[p]=n;
		if(l==r)return ;
		int mid=(l+r)>>1;build(l,mid,ls(p)),build(mid+1,r,rs(p));
	}
	void cov(int l,int r,int v,int ql,int qr,int p){
		if(l<=ql&&qr<=r)return app(v,p),void();
		int mid=(ql+qr)>>1;pushdown(p);
		if(l<=mid)cov(l,r,v,ql,mid,ls(p));
		if(r>mid)cov(l,r,v,mid+1,qr,rs(p));
		pushup(p);
	}
	int qmax(){return d[1];}
}T;

signed main(){
	
	// freopen("mirror.in","r",stdin);
	// freopen("mirror.out","w",stdout);

	n=read();
	for(int i=1;i<=n;i++)h[i]=read();
	
	vector<ll>lsh;
	for(int i=1;i<n;i++)lsh.emplace_back(h[i]+h[i+1]);
	sort(lsh.begin(),lsh.end());
	lsh.resize(unique(lsh.begin(),lsh.end())-lsh.begin());

	int V=lsh.size()+1;
	vector<vector<int> >pos(V);
	for(int i=1;i<n;i++){
		int p=lower_bound(lsh.begin(),lsh.end(),h[i]+h[i+1])-lsh.begin()+1;
		if(h[i]!=h[i+1])pos[p].emplace_back(i);
	}

	for(int i=1;i<n;i++){
		if(h[i]<h[i+1])t[i]=3;
		else if(h[i]==h[i+1])t[i]=2;
		else if(h[i]>h[i+1])t[i]=1;
	}

	for(int i=1;i<=n;i++)R[i]=i+1;
	T.build(1,V,1);
	vector<vector<pair<int,int> > >vals(n+1);

	auto calc=[&](int p,int tim){
		if(t[p-1]>t[p]||(t[p-1]==2&&t[p]==2))vals[p].emplace_back(mk(1,tim));
		else vals[p].emplace_back(0,tim);
	};
	vals[1].emplace_back(mk(0,1)),vals[n].emplace_back(mk(1,1));
	for(int i=2;i<=n-1;i++)calc(i,1);

	for(int w=1;w<=V;w++){
		int p=1;
		if(w<=lsh.size()){
			vector<int>ps;
			for(int p:pos[w]){
				if(h[p]<h[p+1])t[p]=1;
				else if(h[p]>h[p+1])t[p]=3;
				if(p>=2&&p<=n-1)ps.emplace_back(p);
				if(p+1>=2&&p+1<=n-1)ps.emplace_back(p+1);
			}
			sort(ps.begin(),ps.end()),ps.erase(unique(ps.begin(),ps.end()),ps.end());
			for(int p:ps)calc(p,w+1);
		}
	}
	for(int i=1;i<=n;i++)vals[i].emplace_back(mk(-1,V+1));

	for(int i=n;i>=1;i--){
		R[i]=T.qmax();
		for(int j=0;j+1<vals[i].size();j++){
			int v=vals[i][j].fi,st=vals[i][j].se,ed=vals[i][j+1].se;
			if(v==1)T.cov(st,ed-1,i,1,V,1);
		}
	}

	ll ans=0;
	for(int i=1;i<=n;i++)ans+=R[i]-i;
	cout<<ans<<endl;

	return 0;
}
```
