由于这题是稠密图，所以通过将存在的边删掉，添加不存在的边，可以将 最大团 / 最大独立集 问题互相转化。

### 搜索做法

不妨求的是**最大独立集**。

如果整张图不存在度数 $>2$ 的点，则它是一堆链**或环**，可以 $O(n)$ 或 $O(n^2)$ 求解。

考虑度数最大的点 $u$，考虑 $u$ 是否选：
- 若选 $u$，则不能选它的邻居。而邻居个数 $\ge 3$，所以剩下点数 $\le n-4$；
- 若不选 $u$，则剩下点数为 $n-1$。

复杂度 $T(n)=O(n^2)+T(n-4)+T(n-1)≈O(1.38^n)$。

分析：忽略 $O(n)$ 这一项，考虑 $T(n)=O(x^n)$，则 $x^n=x^{n-1}+x^{n-4}$，于是 $x^4=x^3+1$。取其正根，约为 $1.38028$。

:::success[代码]
```cpp
#include <bits/stdc++.h>
#define ll long long
#define F(i,l,r) for(ll i=l;i<=r;i++)
using namespace std;
ll n,m,cnt,in[55],ok[55];bool e[55][55];
vector<ll> f,g;
void dfs(ll o){
	if(!o){
		if(f.size()==g.size())cnt++;
		else if(f.size()>g.size())g=f,cnt=1;
		return;
	}ll u=0;
	vector<ll> a;
	for(ll i=o;i;i-=(i&-i))a.push_back(__lg(i&-i));
	for(ll x:a){
		ll s=0;
		for(ll y:a)if(e[x][y])s++;
		in[x]=s;
		if(in[x]>=in[u])u=x;
	}
	if(in[u]<=2){
		ll zz=f.size(),c=1;
		for(ll x:a)ok[x]=0;
		for(ll x:a)
			if(!in[x])f.push_back(x),ok[x]=1;
			else if(in[x]==1&&!ok[x]){
				ll u=x,fa=0,s=0;
				ok[u]=2;
				while(u){
					s++;
					if(ok[u]==2)f.push_back(u);
					ll v=0;
					for(ll y:a)if(e[u][y]&&y!=fa)v=y;
					if(v)ok[v]=(ok[u]==1?2:1);
					fa=u,u=v;
				}
				if(s%2==0)c*=s/2+1;//链的种类数 
			}
		for(ll x:a)if(!ok[x]){//环 
			ll k=0;
			for(ll y:a)if(e[x][y]){k=y;e[x][y]=0;break;}
			ll u=x,fa=0,s=1;
			ok[u]=2;
			while(u!=k){
				s++;
				if(ok[u]==2)f.push_back(u);
				ll v=0;
				for(ll y:a)if(e[u][y]&&y!=fa)v=y;
				if(v)ok[v]=(ok[u]==1?2:1);
				fa=u,u=v;
			}
			ok[k]=1;
			if(s%2==0)c*=2;else c*=s;
			e[x][k]=1;
		}
		if(f.size()>g.size())g=f,cnt=c;
		else if(f.size()==g.size())cnt+=c; 
		while(f.size()>zz)f.pop_back();
		return;
	}
	o-=1ll<<u;
	dfs(o);
	f.push_back(u);
	for(ll i=o;i;i-=(i&-i)){
		ll x=__lg(i&-i);
		if(e[u][x])o-=1ll<<x;
	}
	dfs(o);
	f.pop_back();
}
int main(){
	cin>>n>>m;
	F(i,1,n)F(j,1,n)if(i!=j)e[i][j]=1;
	F(i,1,m){ll x,y;cin>>x>>y;e[x][y]=e[y][x]=0;}
	dfs((1ll<<n+1)-2);
	cout<<g.size()<<' '<<cnt<<"\n";
	for(ll x:g)cout<<x<<" ";cout<<"\n";
	F(i,1,n)F(j,1,n)if(i!=j)e[i][j]=!e[i][j];
	cnt=0,g.clear();
	dfs((1ll<<n+1)-2);
	cout<<g.size()<<' '<<cnt<<"\n";
	for(ll x:g)cout<<x<<" ";cout<<"\n";
	return 0;
}
```
:::

### 折半做法

不妨求的是**最大团**。

首先将点集拆成 $A,B$ 两部分，一个团可以对应到团 $(S,T)$。

考虑枚举 $S$，用位运算算出 $S$ 内的点在 $B$ 内邻居的集合的交 $T'$，则有 $T⊆T'$。

对 $B$ 内的团做高维前缀和，记 $|B|=k$，复杂度 $O(2^{n-k}+k2^k)=O(2^{n-k}+n2^k)$。

可以发现只有一边有 $n$，我们平衡一下复杂度，取 $k=\dfrac {n-\log_2n}2$，可得复杂度 $O(2^{\frac {n+\log_2n}2})=O(\sqrt n2^{n/2})$，可以试试可能能过。

继续优化：

可以发现对于高维前缀和，我们是枚举每一个 $u$，然后转移 $f_{S\backslash \{u\}}\to f_S$。

考虑只通过任意一个 $u$ 转移。根据团的性质，若不存在边 $(u,v)$，则 $u,v$ 不能同时选。考虑 $u$ 是否选。
- 选 $u$：则后面只能选 $u$ 的邻居，记 $u$ 的邻居集合为 $U$，则转移：$f_{(S∩U)\backslash\{u\}}+1\to f_{S}$
- 不选 $u$：则 $f_{S\backslash \{u\}}\to f_S$

这样复杂度就是 $O(2^{n/2})$ 了。

:::success[代码]
```cpp
#include <bits/stdc++.h>
#define ll long long
#define F(i,l,r) for(ll i=l;i<=r;i++)
using namespace std;
struct dat{
	ll sz,cnt,ex;
	void operator+=(dat b){
		if(b.sz>sz)sz=b.sz,cnt=b.cnt,ex=b.ex;
		else if(b.sz==sz)cnt+=b.cnt;
	}
}f[34000005],ans;
bool e[55][55];ll ee[55],n,m;
void DFS(ll u,ll o,ll all,ll c){
	if(u>n){
		o&=(1ll<<n/2+1)-2;
		dat g=f[o/2];
		g.sz+=c,g.ex|=all;
		ans+=g;
		return;
	}
	DFS(u+1,o,all,c);
	if(o>>u&1)DFS(u+1,o&ee[u],all|(1ll<<u),c+1);
}
void sov(){
	F(i,0,(1ll<<n/2)-1)f[i]={0,1,0};ans={0,1,0};
	F(i,1,(1ll<<n/2)-1){
		ll x=__lg(i&-i)+1,k=i-(i&-i);
		f[i]+=f[k];
		dat u=f[k&(ee[x]/2)];u.sz++,u.ex|=1ll<<x;
		f[i]+=u; 
	}
	DFS(n/2+1,(1ll<<n+1)-2,0,0);
	cout<<ans.sz<<' '<<ans.cnt<<"\n";
	for(ll i=ans.ex;i;i-=(i&-i))cout<<__lg(i&-i)<<' ';cout<<"\n";
} 
int main(){
	cin>>n>>m;
	F(i,1,m){ll x,y;cin>>x>>y;e[x][y]=e[y][x]=1;}
	F(i,1,n)F(j,1,n)if(e[i][j])ee[i]|=1ll<<j;
	sov();
	F(i,1,n){ee[i]=0;
		F(j,1,n)if(i!=j){
			if(e[i][j])e[i][j]=0;
			else e[i][j]=1,ee[i]|=1ll<<j;
		}
	}sov();
	return 0;
}
```
:::
