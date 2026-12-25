瞎写了个爆搜，咋就对了？

本文所称的区域是指相对于起点的移动区域，而不是原图上的区域。

设当前还未被区分的起点集合为 $S$。

将从起点 $i$ 出发能够安全到达的区域称为 $i$ 的安全区。

发现能够区分两个起点 $i,j$，当且仅当只走 $\forall k \in S$ 的安全区的交集，它们看见的信息不同。

于是先预处理出每个起点的安全区。然后对于每个状态 $S$，$O(knm)$ 求出安全区交集，再 $O(knm)$ 哈希一下求出每个起点能够看见的信息，将 $S$ 拆成若干组能够看见的信息相同的分别递归处理。

当某个集合 $S$ 无法再被拆分，统计答案即可。

这样看似是 $O(2^SSnm)$ 的，实则不然。

注意到所有不同的状态构成一棵树。由于叶子数量是 $O(S)$ 的，所以整棵树的大小也是 $O(S)$ 的。

每个状态处理 $O(knm)$，共 $O(S)$ 个状态，$k \le S$，总时间复杂度 $O(S^2nm)$。

:::info[code]

```cpp
#include<bits/stdc++.h>
using namespace std;
using ll=long long;
using sh=short;
ll const maxn=403;
ll const maxs=60;
ll n,m;
sh a[maxn+1][maxn+1];
sh b[maxn+1][maxn+1];
ll tos;
pair<ll,ll>vs[maxs+1];
sh h[maxs+1][maxn*2+1][maxn*2+1];
ll ans=1e9;
void dfs(ll x,ll y,ll sx,ll sy,ll s){
	if(x<1||y<1||x>n||y>m){
		return;
	}
	if(a[x][y]==-1||a[x][y]==1||h[s][x-sx+maxn][y-sy+maxn]){
		return;
	}
	h[s][x-sx+maxn][y-sy+maxn]=1;
	dfs(x-1,y,sx,sy,s);
	dfs(x+1,y,sx,sy,s);
	dfs(x,y-1,sx,sy,s);
	dfs(x,y+1,sx,sy,s);
}
sh p[maxn*2+1][maxn*2+1];
sh d[maxn*2+1][maxn*2+1];
ll ba[maxn*2+1][maxn*2+1];
mt19937 rnd(time(0));
void getgo(ll x,ll y){
	if(!p[x+maxn][y+maxn]||d[x+maxn][y+maxn]){
		return;
	}
	d[x+maxn][y+maxn]=1;
	getgo(x-1,y);
	getgo(x+1,y);
	getgo(x,y-1);
	getgo(x,y+1);
}
ll getsee(ll sx,ll sy){
	ll res=0;
	for(ll i=-n;i<=n;i++){
		for(ll j=-m;j<=m;j++){
			ll x=i+maxn,y=j+maxn;
			if(d[x][y]||(d[x-1][y]||d[x+1][y]||d[x][y-1]||d[x][y+1])||(d[x-1][y-1]||d[x-1][y+1]||d[x+1][y-1]||d[x+1][y+1])){
				res+=ba[x][y]*b[i+sx][j+sy];
			}
		}
	}
	return res;
}
ll getcoin(ll sx,ll sy){
	ll res=0;
	for(ll i=-n;i<=n;i++){
		for(ll j=-m;j<=m;j++){
			ll x=i+maxn,y=j+maxn;
			res+=d[x][y]&&(a[i+sx][j+sy]==2);
		}
	}
	return res;
}
ll cl[maxs+1];
void dfs(ll s){
	for(ll i=-n;i<=n;i++){
		for(ll j=-m;j<=m;j++){
			p[i+maxn][j+maxn]=1;
			d[i+maxn][j+maxn]=0;
		}
	}
	for(ll t=0;t<tos;t++){
		if((s>>t)&1){
			for(ll i=-n;i<=n;i++){
				for(ll j=-m;j<=m;j++){
					p[i+maxn][j+maxn]&=h[t][i+maxn][j+maxn];
				}
			}
		}
	}
	getgo(0,0);
	vector<ll>st;
	for(ll t=0;t<tos;t++){
		if((s>>t)&1){
			cl[t]=getsee(vs[t].first,vs[t].second);
			st.push_back(cl[t]);
		}
	}
	sort(st.begin(),st.end());
	st.erase(unique(st.begin(),st.end()),st.end());
	vector<ll>nx;
	for(auto g:st){
		ll nw=0;
		for(ll t=0;t<tos;t++){
			if((s>>t)&1){
				if(g==cl[t]){
					nw|=1ll<<t;
				}
			}
		}
		nx.push_back(nw);
	}
	if(nx.size()<=1){
		ll res=1e9;
		for(ll t=0;t<tos;t++){
			if((s>>t)&1){
				ll reb=getcoin(vs[t].first,vs[t].second);
				res=min(res,reb);
			}
		}
		ans=min(ans,res);
	}
	else{
		for(auto g:nx){
			if(g!=s){
				dfs(g);
			}
		}
	}
}
signed main(){
	ios::sync_with_stdio(0);
	cin.tie(0);
	cin>>n>>m;
	for(ll i=1;i<=n;i++){
		for(ll j=1;j<=m;j++){
			char ch;
			cin>>ch;
			a[i][j]=ch=='#'?1:ch=='o'?2:ch=='X'?-1:0;
			b[i][j]=ch=='#'?1:ch=='o'?2:0;
			if(ch=='S'){
				vs[tos++]={i,j};
			}
		}
	}
	for(ll i=-n;i<=n;i++){
		for(ll j=-m;j<=m;j++){
			ll x=i+maxn,y=j+maxn;
			ba[x][y]=rnd();
		}
	}
	for(ll s=0;s<tos;s++){
		auto [x,y]=vs[s];
		dfs(x,y,x,y,s);
	}
	dfs((1ll<<tos)-1);
	cout<<ans;
	
	
	
	return 0;
}
```

:::
