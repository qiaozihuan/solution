这也能紫？！

先不考虑什么去掉限制，加儿子。

考虑一个子树内的结点。记单个子树内的答案为 $g_x$。

考虑到如果一个点到根的路径中，没有任何限制，算上根，设有 $c_x$ 个这样的点。

设这些点的颜色为白有 $f_x$ 种方案（只要求这些点满足 $x$ 的后代的限制），显然这时总黑点为定值，假设算出来是 $sz_x$。

那么 $u$ 若要限定有 $y$ 个，$g_x=f_x\times \binom {c_x}{y-sz_x}$。

若无限制就是 $g_x=f_x\times 2^{c_x}$。

这时你发现 `H` 询问只要临时重算一下就做完了。

对于另外一个 `Z` 询问，有个你发现我们大概是在 $\sum_{i=c_x}^{c_x+y}2^i$ 和 $\sum_{i=c_x}^{c_x+y}\binom{f_x}{y-sz_x}$ 的值，前一个是等比数列，后一个是上指标求和，都是典的。

```cpp
#include<bits/stdc++.h>
using namespace std;
//#define int long long
const int mod=998244353,N=6e5+2;
long long fpow(long long a,long long b){
	long long ans=1;
	while(b){
		if(b&1)ans=ans*a%mod;
		b>>=1;
		a=a*a%mod;
	}
	return ans;
}
int c[300005];
int n,q;
long long ans[300005];int sz[300005],fw[600005];
long long fac[600005],inv[600005],f[300005];int fa[300005],cnt[300005];
vector<int>vec[300005];
bool cv[300005];
bool vis[300005];
long long C(int a,int b){
	if(a<0||b<0||a<b)return 0;
	return fac[a]*inv[b]%mod*inv[a-b]%mod;
}
void dfs(int u){
	f[u]=1;
	vis[u]=1;cnt[u]=1;
	sz[u]=0;
	for(auto v:vec[u]){
		if(vis[v])continue;
		fa[v]=u;
		dfs(v);
		if(cv[v]==0){
			cnt[u]+=cnt[v];
			f[u]=f[u]*f[v]%mod;
			sz[u]+=sz[v];
		}else {
			f[u]=f[u]*f[v]%mod*C(cnt[v],c[v]-sz[v])%mod;
			sz[u]+=c[v];
		}
	}
	int ncnt=1,ns=0;
	ans[u]=1;
	for(auto v:vec[u]){
		if(fa[u]==v)continue;
		ncnt+=cnt[v];
		ans[u]=ans[u]*f[v]%mod;
		ns+=sz[v];
	}
	if(cv[u]==0)ans[u]=ans[u]*fw[ncnt]%mod;
	else ans[u]=ans[u]*C(ncnt,c[u]-ns)%mod;

}
long long inc[600005];
int match(int u,int x){
	if(cv[u]==0){
		int now=cnt[u];
		int val=(fw[x+1]-1+mod)%mod;
		return inc[x+1]*val%mod*fw[now]%mod;
	}
	int zs=c[u]-sz[u];//cout<<c[]
	int now=cnt[u];
	if(zs<0)return 0;
	long long val=(C(now+x+1,zs+1)-C(now-1+1,zs+1)+mod)%mod;
//	if(u==7&&x==3){
		//1 1 2 1 3 1 41
		//5 2-0 2
	//	cout<<f[x]<<" "<<now<<" "<<x+1<<" "<<val<<'\n';	
//	}
	return inc[x+1]*val%mod;
}
signed main(){
	// freopen("five.in","r",stdin);freopen("five.out","w",stdout);
	ios::sync_with_stdio(0);cin.tie(0);cout.tie(0);
	int p;
	cin>>n>>p;
	for(int i=1;i<n;i++){
		int u,v;
		cin>>u>>v;
		vec[u].push_back(v);
		vec[v].push_back(u);
		
	}
	fac[0]=1;
	fw[0]=1;
	for(int i=1;i<=N;i++)fw[i]=fw[i-1]*2%mod;
	for(int i=1;i<=N;i++)fac[i]=fac[i-1]*i%mod;
	inv[N]=fpow(fac[N],mod-2);
	for(int i=N-1;i>=0;i--)inv[i]=inv[i+1]*(i+1)%mod;
	for(int i=1;i<=N;i++)inc[i]=inv[i]*fac[i-1]%mod;
//	for(int i=1;i<=10;i++)cout<<inv[i]<<" ";
//	cout<<'\n';
	for(int i=1;i<=p;i++){
		int x,y;cin>>x>>y;
		c[x]=y;cv[x]=1;
	}
	dfs(1);
//	cout<<ans[12]<<" "<<cnt[12]<<" "<<cnt[11]<<" "<<cnt[10]<<'\n';
//	return 0;
	int q;cin>>q;
	long long Ans=0;

	for(int i=1;i<=q;i++){
		char ch;
		int x,c;
		long long sum=0;
		cin>>ch>>x;
		if(ch=='Z'){
			cin>>c;
			sum=f[x]*match(x,c)%mod;
		//	cout<<"Q:Z"<<x<<" "<<c<<" :";
		}else sum=ans[x];//cout<<"Q:H"<<x<<" :";}
//		cout<<sum<<'\n';
		Ans^=sum*i;
	}
	cout<<Ans<<'\n';
	return 0;
}

```
