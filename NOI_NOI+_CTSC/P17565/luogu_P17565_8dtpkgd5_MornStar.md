> 乞求着建立起的联系，为何却加速了你的疏离。

## sol

二进制警报器普及题说是。

以下记 $d_i$ 为点 $i$ 的度数。

一个点的权值只被其自身或其邻域影响，发现这个修改的形式很像警报器一类的题目，但是一般的折半警报器是 $O(1)-O(k^2\log q\log V)$ 的，在这道题中有 $k_i=d_i$ ，所以总的时间复杂度可以达到 $O(\sum\limits_{i=1}^{n} d_i^2 \log q\log V)=O(n^2\log q\log V)$，显然是不行的。同时折半警报器也无法解决加边的操作。

二进制警报器可以很好地解决以上问题，因为其时间复杂度为 $O(1)-O(k\log V)$，于是可以均摊做到 $O((m+q)\log V)$ 的复杂度。

接着考虑加边，记 $c_x$ 为点 $x$ 之前被操作二所加上的值的和，$h$ 为该警报器的报警指标，警报器内任意一点的权值 $x$ 经过 $2^h$ 倍数时报警（认为 $x\gets x+k$ 时它经过了 $(x,x+k]$），$lst$ 为能使该警报器不报警的点权和最大值，$lim$ 为该报警器的阈值。

我们可以直接将该警报器的阈值加上 $c_x$，然后更新 $lst$，然后考虑是否需要减小指标即可。

这样为什么是对的？因为 $\Delta lst=p2^h\ge c_x$，其中 $p$ 为常数。所以 $lim-lst$ 一定不会增大,则 $h$ 不会增大，所以报警次数仍能得到保障。

```cpp
inline ll get(ll v,int shd){return v+(1<<shd)-(((1<<shd)-1)&v)-1;}
inline ll calc(int x,int shd){
	ll sum=0;
	for (auto it:pos[x])	sum+=get(c[it],shd);
	return sum;
}
inline void connect(int x,int y){
	if(vis[x])	return;
	lim[x]+=c[y];pos[x].push_back(y);
	int tmp=lv[x];lst[x]+=get(c[y],tmp);
	if(lst[x]>=lim[x]){
		lv[x]--;
		while(~lv[x]&&(lst[x]=calc(x,lv[x]))>=lim[x])	lv[x]--;
	}
	if(tmp!=lv[x]){
		for(auto to:pos[x])	add(to,lv[x],x);
	}else	add(y,lv[x],x);
}
```

剩下的即为正常二进制警报器的操作。

至于维护最大连通块，一个并查集就可以解决。

本题可能略微卡常，所以需要使用手写链表替代 vector 维护警报器。

同时注意 62 行处以及类似的地方更新 $lst$ 一定要做到 $O(1)$，否则单个警报器的时间复杂度可能会退化到 $O(k^2\log V)$。

## code

```cpp line-numbers
#include<bits/stdc++.h>
using namespace std;
#define PII pair<int,int>
#define PLI pair<ll,int>
#define PIL pair<int,ll>
#define PLL pair<ll,ll>
#define fi first
#define se second
#define YES() cout<<"YES\n",0
#define NO() cout<<"NO\n",0
#define Yes() cout<<"Yes\n",0
#define No() cout<<"No\n",0
using ll=long long;
using uint=unsigned int;
using ull=unsigned long long;
using lb=long double;
const int N=2e5+5,M=5e5+5,LG=20;
template<int siz>struct DSU{
	int fa[siz],sz[siz],mx;
	void clear(int x){for(int i=1;i<=x;i++)	fa[i]=i,sz[i]=1;mx=0;}
	int find(int x){return (fa[x]==x?x:fa[x]=find(fa[x]));}
	void merge(int x,int y){return same(x,y)?void():(sz[find(y)]+=sz[find(x)],mx=max(mx,sz[find(y)]),fa[find(x)]=find(y),void());}
	bool same(int x,int y){return find(x)==find(y);}
};
DSU<N>dsu;
vector<int>pos[N],e[N];
int warn[N][LG];
int nxt[M*LG*4],v[M*LG*4],cnt;
int lv[N],st[N];
ll lim[N],lst[N],rem[N];
bool vis[N];
ll n,m,q,k,a[N],c[N];
inline ll get(ll v,int shd){return v+(1<<shd)-(((1<<shd)-1)&v)-1;}
inline ll calc(int x,int shd){
	ll sum=0;
	for (auto it:pos[x])	sum+=get(c[it],shd);
	return sum;
}
inline void join(int x){
	if(!dsu.mx)	dsu.mx=1;
	for(auto it:e[x]){
		if(vis[it])	dsu.merge(x,it);
	}
}
inline void add(int x,int lv,int num){
	nxt[++cnt]=warn[x][lv];
	v[cnt]=num;
	warn[x][lv]=cnt;
}
inline void add(int x,ll v){
	ll mask=c[x]^(c[x]+v);c[x]+=v;
	vector<int> tmp(0);
	for(int i=0;i<LG&&((1<<i)<=v||(mask&(1<<i)));i++){
//		if(warn[x][i].empty())	continue;
		if(!warn[x][i])	continue;
//		tmp.swap(warn[x][i]);
		int tmp=warn[x][i];warn[x][i]=0;
		for(;tmp;tmp=nxt[tmp]){
			st:;
			int it=::v[tmp];
			if(!vis[it]&&lv[it]==i){
				lst[it]+=get(c[x],lv[it])-get(c[x]-v,lv[it]);
				if(lst[it]>=lim[it]){
					lv[it]--;
					while(~lv[it]&&(lst[it]=calc(it,lv[it]))>=lim[it])	lv[it]--;
					if(lv[it]==-1){
						vis[it]=1,join(it);
						continue;
					}
				}
				if(lv[it]==i){
					int ttmp=nxt[tmp];
					nxt[tmp]=warn[x][i];
					::v[tmp]=it;
					warn[x][i]=tmp;
					if(!ttmp)	break;
					tmp=ttmp;goto st;
				}else{					
					for(auto to:pos[it])	add(to,lv[it],it);//warn[to][lv[it]].push_back(it);
				}
			}
		}
//		tmp.clear();
	}
}
inline void connect(int x,int y){
	if(vis[x])	return;
	lim[x]+=c[y];pos[x].push_back(y);
	int tmp=lv[x];lst[x]+=get(c[y],tmp);
	if(lst[x]>=lim[x]){
		lv[x]--;
		while(~lv[x]&&(lst[x]=calc(x,lv[x]))>=lim[x])	lv[x]--;
	}
	if(tmp!=lv[x]){
		for(auto to:pos[x])	add(to,lv[x],x);//warn[to][lv[x]].push_back(x);
	}else	add(y,lv[x],x);//warn[y][lv[x]].push_back(x);
}
int Lst;
int main(){
	ios::sync_with_stdio(false);
	cin.tie(nullptr);
	cout.tie(nullptr);
	cin>>n>>m>>q;dsu.clear(n);
	for(int i=1;i<=n;i++)	cin>>a[i];
	for(int i=1,u,v;i<=m;i++){
		cin>>u>>v;
		e[u].push_back(v);
		e[v].push_back(u);
	}
	for(int i=1;i<=n;i++){
		lim[i]=a[i];lv[i]=LG-1;
		pos[i].push_back(i);
		for(auto it:e[i])	pos[i].push_back(it);
		if(lim[i]<pos[i].size())	lv[i]=0;
		else lv[i]=ceil(log2(lim[i]/pos[i].size()));
		while(~lv[i]&&(lst[i]=calc(i,lv[i]))>=lim[i])	lv[i]--;
		for(auto to:pos[i])	add(to,lv[i],i);//warn[to][lv[i]].push_back(i);
	}
	for(ll i=1,opt,x,y;i<=q;i++){
		cin>>opt>>x>>y;x^=Lst,y^=Lst;
		if(opt==1){
			if(vis[x]&&vis[y])	dsu.merge(x,y);
			else{
				e[x].push_back(y);e[y].push_back(x);
				connect(x,y),connect(y,x);
			}
		}else{
			add(x,y);
			cout<<(Lst=dsu.mx)<<"\n";
		}
	}
}
```

## 后记

怎么被根号老哥爆了？
