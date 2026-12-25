首先，我们发现 $u$ 度数为 $1$ 是无解，否则有解。

然后我们发现我们经过 $u$ 相当于从把 $u$ 割掉后的一个连通块到另一个连通块，我们只关心 $x$ 在哪个连通块。

我们每个 $u$ 连接节点数之和是 $O(n)$，然后我们可以倍增以及 dfn 序之类的办法得到 $x$ 所在连通块对应的是 $u$ 连接的哪个节点，以及其大小。

于是考虑枚举 $u$，每次枚举 $u$ 连接的所有节点，拿出来它们的大小，然后用这些大小形成的数组计算。

这个也太难了吧。

考虑列方程， $u$ 连接了 $k$ 个点，第 $i$ 个连通块大小为 $g_i$，设第 $i$ 个连通块为初始，则答案为 $w_i$，我们有 $w_i=\sum_{j=1}^k (1-p)\frac{g_j}{n-1}w_j+1+p\frac{g_i}{n-1}w_i$，似乎并不好转移。

于是我们设一个中间变量 $x=\sum_{j=1}^k\frac{g_j}{n-1}w_j$。

我们有 $w_i=(1-p)x+1+p\frac{g_i}{n-1}w_i$，发现清晰多了，直接把所有 $w_i$ 移到左边，然后除过去，得到形如 $w_i=k_ix+b_i$ 的形式。

我们根据这个，加和得到 $x=kx+b$ 的形式，解出 $x$，进一步解出来 $w_i$。

```cpp
#include<bits/stdc++.h> 
using namespace std;
#define int long long
const int mod=998244353;
int n,p,q;
int ksm(int a,int b){
	int ans;
	ans=1;
	while(b){
		if(b&1){
			ans*=a;
			ans%=mod;
		}
		a*=a;
		a%=mod;
		b>>=1;
	}
	return ans;
}
vector<int> s[100009];
int sz[100009];
map<int,int> an[100009];
int dfn[100009];
int rr[100009];
int inn;
int fa[29][100009];
void dfs(int t){
	dfn[t]=++inn;
	sz[t]=1;
	for(auto v:s[t]){
		if(v!=fa[0][t]){
			fa[0][v]=t;
			dfs(v);
			sz[t]+=sz[v];
		}
	}
	rr[t]=inn;
}
int g[100009];
pair<int,int> f[100009];//x=\sum_{i=1}^inn w_i*(g[i]/(n-1))
//w_i=px+1+(1-p)(g[i]/(n-1))w_i
//(1-(1-p)g[i]/(n-1))w_i=px+1
//w_i=(n-1)/g[i]*x+(n-1)/(pg[i])
//x=inn(x+1/p)
void solve(int t){
	inn=0;
	if(s[t].size()==1){
		an[t][n-1]=-1;
		return;
	}
	for(auto v:s[t]){
		if(v==fa[0][t]){
			g[++inn]=n-sz[t];
		}else{
			g[++inn]=sz[v];
		}
	}
	int nn;
	nn=ksm(n-1,mod-2);
	for(int i=1;i<=inn;i++){
		f[i].first=p,f[i].second=1;
		int ww;
		ww=(1-(1-p+mod)%mod*g[i]%mod*nn%mod+mod)%mod;
		ww=ksm(ww,mod-2);
		f[i].first*=ww,f[i].second*=ww;
		f[i].first%=mod,f[i].second%=mod;
	}
	int k,b;
	k=b=0;
	for(int i=1;i<=inn;i++){
		int ww;
		ww=nn*g[i]%mod;
		k+=ww*f[i].first;
		k%=mod;
		b+=ww*f[i].second;
		b%=mod;
	}
	int x;
	x=b*ksm((1-k+mod)%mod,mod-2)%mod;
	for(int i=1;i<=inn;i++){
		int ans;
		ans=f[i].first*x+f[i].second;
		ans%=mod;
		an[t][g[i]]=ans;
	}
}
signed main(){
	std::ios::sync_with_stdio(0);
	cin.tie(0);
	cout.tie(0);
	cin>>n>>p>>q;
	p*=ksm(100,mod-2);
	p%=mod;
	p=(1-p+mod)%mod;
	for(int i=1;i<n;i++){
		int u,v;
		cin>>u>>v;
		s[u].push_back(v),s[v].push_back(u);
	}
	dfs(1);
	for(int j=1;j<=20;j++){
		for(int i=1;i<=n;i++){
			fa[j][i]=fa[j-1][fa[j-1][i]];
		}
	}
	for(int i=1;i<=n;i++){
		solve(i);
	}
	while(q--){
		int x,t;
		cin>>x>>t;
		if(dfn[x]>dfn[t]&&dfn[x]<=rr[t]){
			for(int j=20;j>=0;j--){
				if(dfn[fa[j][x]]>dfn[t]){
					x=fa[j][x];
				}
			}
			cout<<an[t][sz[x]]<<endl;
		}else{
			cout<<an[t][n-sz[t]]<<endl;
		}
	}
    return 0;
}
```
