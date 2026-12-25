让我想起区间加区间异或和这道题。

考虑对于二进制数 $x$ 的从低到高第 $i$ 为（从 $0$ 开始编号），这一位为 $1$ 当且仅当 $2^i\le x\bmod 2^{i+1}<2^{i+1}$。

可以认为有两个参数 $l=2^i,s=2^i-1$，对于 $0\le t\le s$，若存在 $t$ 满足 $x$ 和 $l+t$ 在模 $2^{i+1}$ 下同余，那么这一位是 $1$。

考虑 $x+y$，这一位是 $1$ 当且仅当存在对于 $0\le t\le s$，若存在 $t$ 满足 $x+y$ 和 $l+t$ 在模 $2^{i+1}$ 下同余，那么这一位是 $1$，也就是 $x$ 和 $(l-y)+t$ 在模 $2^{i+1}$ 下同余。

我们考虑把操作离线下来，每条路径可以分成两部分，一部分是一段从深度大的某个节点到深度小的某个节点增加的值越来越大，并且每次都增加 $1$，另一部分则是越来越小，每次减少 $1$，进一步拆分就是到根越来越大和越来越小。

我们这里只描述前者，后者差不多，不再赘述。

我们可以用两个参数来表示前者拆成的路径 $t,s$，表示是从 $t$ 到根的路径，$a_t$ 增加的是 $s$，我们要计算每个路径自己的异或和。

拆位，然后就是考虑每段路径上节点这一位 $1$ 个数的奇偶性来确定这一位。

考虑搜索。

考虑每搜索到一个节点 $p$，之后如果搜索到 $t$，那么节点会根据 $a_p+dep_t-dep_p+s$ 来给路径贡献。

产生贡献当且仅当存在 $0\le g<2^i$，$2^i-a_p+dep_p+g$ 在模 $2^{i+1}$ 意义下与 $dep_t+s$ 相等。

我们可以树状数组去维护区间异或 $1$，每次一段路径就是查询 $dep_t+s$ 上的值。

回溯回来的时候干掉贡献就可以了。

```cpp
#include<bits/stdc++.h>
//#define int long long
using namespace std;
int n,q;
int a[200009];
vector<int> s[200009];
int lcc[200009][29];
int dep[200009];
inline void dfs(int t){
	dep[t]=dep[lcc[t][0]]+1;
	for(auto v:s[t]){
		if(v!=lcc[t][0]){
			lcc[v][0]=t;
			dfs(v);
		}
	}
}
inline int lca(int u,int v){
	if(dep[u]<dep[v]){
		swap(u,v);
	}
	for(int i=20;i>=0;i--){
		if(dep[lcc[u][i]]>=dep[v]){
			u=lcc[u][i];
		}
	}
	if(u==v){
		return u;
	}
	for(int i=20;i>=0;i--){
		if(lcc[u][i]!=lcc[v][i]){
			u=lcc[u][i],v=lcc[v][i];
		}
	}
	return lcc[u][0];
}
inline int dis(int u,int v){
	return dep[u]+dep[v]-2*dep[lca(u,v)];
}
int qx[200009];
int qy[200009];
int an[200009];
int mod;
struct szsz{
	int f[2000009];
	inline int lowbit(int t){
		return t&(-t);
	}
	inline void yh(int t){
		t++;
		while(t<=mod+1){
			f[t]^=1;
			t+=lowbit(t);
		}
	}
	inline bool query(int t){
		t++;
		bool ans;
		ans=0;
		while(t){
			ans^=f[t];
			t-=lowbit(t);
		}
		return ans;
	}
	inline void qj(int l,int r){
		l%=mod,r%=mod;
		if(l<=r){
			yh(l),yh(r+1);
		}else{
			yh(0),yh(r+1),yh(l),yh(mod);
		}
	}
}f;
vector<pair<int,int> > qu[200009];
inline void dfs1(int t){
	int l,r;
	l=mod/2,r=mod-1;
	l+=dep[t],r+=dep[t];
	l-=a[t]%mod,r-=a[t]%mod;
	l+=mod,r+=mod;
	l%=mod,r%=mod;
	f.qj(l,r);
	for(auto v:s[t]){
		if(v!=lcc[t][0]){
			dfs1(v);
		}
	}
	int w;
	
	for(auto i:qu[t]){
		w=dep[t]%mod+i.second%mod;
		w%=mod;
		w=f.query(w);
		an[i.first]^=w*mod/2; 
	}
	f.qj(l,r);
}
inline void dfs2(int t){
	int l,r;
	l=mod/2,r=mod-1;
	l-=dep[t]%mod,r-=dep[t]%mod;
	l+=mod,r+=mod;
	l-=a[t]%mod,r-=a[t]%mod;
	l+=mod,r+=mod;
	l%=mod,r%=mod;
	f.qj(l,r);
	for(auto v:s[t]){
		if(v!=lcc[t][0]){
			dfs2(v);
		}
	}
	int w;
	for(auto i:qu[t]){
		w=i.second%mod-dep[t]%mod;
		w+=mod;
		w%=mod;
		w=f.query(w);
		an[i.first]^=w*mod/2; 
	}
	f.qj(l,r);
}
signed main(){
	std::ios::sync_with_stdio(0);
	cin.tie(0),cout.tie(0); 
	cin>>n>>q;
	for(int i=1;i<=n;i++){
		cin>>a[i];
	}
	for(int i=1;i<n;i++){
		int u,v;
		cin>>u>>v;
		s[u].push_back(v),s[v].push_back(u);
	}
	dfs(1);
	for(int j=1;j<=20;j++){
		for(int i=1;i<=n;i++){
			lcc[i][j]=lcc[lcc[i][j-1]][j-1];
		}
	}
	for(int i=1;i<=q;i++){
		cin>>qx[i]>>qy[i];
		int l;
		l=lca(qx[i],qy[i]);
		qu[qx[i]].push_back({i,0});
		qu[l].push_back({i,dep[qx[i]]-dep[l]});
	}
	for(int i=0;i<=19;i++){
		mod=(1ll<<i);
		dfs1(1);
	}
	for(int i=1;i<=n;i++){
		qu[i].clear();
	}
	for(int i=1;i<=q;i++){
		int l;
		l=lca(qx[i],qy[i]);
		qu[qy[i]].push_back({i,dis(qx[i],qy[i])});
		qu[lcc[l][0]].push_back({i,dis(qx[i],qy[i])-dep[qy[i]]+dep[l]-1});
	}
	for(int i=0;i<=19;i++){
		mod=(1ll<<(i+1));
		dfs2(1);
	}
	for(int i=1;i<=q;i++){
		cout<<an[i]<<"\n";
	}
	return 0;
}
```
