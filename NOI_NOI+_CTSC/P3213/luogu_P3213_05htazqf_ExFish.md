我又翻到了一道好题！这题一看似乎不太可做，所以我们考虑简化一下这个互质勾股对的定义。首先我们知道一个小学奥数的式子构造这种神秘数对的方式。

根据完全平方公式：

$$
(a+b)^2=a^2+2ab+b^2\\
(a-b)^2=a^2-2ab+b^2
$$

我们可以知道 $(a^2-b^2)^2+(2ab)^2=(a^2+b^2)^2$。那么这样就可以构造合法的对了。之后我们考虑对合法勾股对建边，显然这样是可以构成一个图，对于这些图我们又要数数了。

我们考虑一个简单动态规划，也就是 $f_{i,0/1}$ 表示 $i$ 点选与不选。当一个点不选，所有儿子都可以合法，也就是 $f_{i,0}=\prod_{v\in son_i}(f_{v,0}+f_{v,1})$。否则 $f_{i,1}=2^{sz_i}\prod_{v\in son_i}f_{v,0}$，也就是儿子不能选并且有很多种不同不能选择的方案数，一共有 $2^{sz_i}$ 种选择儿子的方案。但是我们发现这个问题是一个图，直接这种树形动态规划是不对的。~~那就是 NP 问题别做了。~~

注意到 $n\le 10^6$，所以可以建出的边其实很少，可以构成一颗**仙人掌**。之后我们考虑进行一个仙人掌树上动态规划。对于这种特殊的图，我们考虑找换并把环断开进行动态规划，即可得出答案。

```cpp
#include<bits/stdc++.h>
using namespace std;
#define ll long long
const int N=1e6+10;
const ll P=1e9+7;
int n,h[N],cnt[N],id[N],cac,c[N];
vector<int>e[N];
ll f[N][2];
bool vis[N];
ll ans=1;
vector<int>dfn;
bool inq[N];
void getdfn(int p,int fa){
	vis[p]=1;
	for(auto v:e[p])if(v^fa){
		if(!vis[v])
			getdfn(v,p);
		else{
			if(!inq[p])
				dfn.push_back(p),inq[p]=1;
			if(!inq[v])
				dfn.push_back(v),inq[v]=1;
		}
	}
	return;
}
ll qp(ll a,ll b){
	ll res=1;
	for(;b;b>>=1,a=(a*a)%P)
		if(b&1) res=(res*a)%P;
	return res;
}
ll dp(int p){
	f[p][0]=1;
	f[p][1]=qp(2,cnt[p])-1;	
	id[p]=cac;
	for(auto v:e[p])if(id[v]^cac){
		f[p][0]=f[p][0]*dp(v)%P;
		f[p][1]=f[p][1]*f[v][0]%P;
	}
	if(c[p])f[p][(c[p]==1?0:1)]=0;
	return(f[p][0]+f[p][1])%P;
}
void solve(int p){
	dfn.clear();
	getdfn(p,0);
//	for(auto v:dfn) cout<<v<<" ";
//	cout<<"\n";
//	cout<<dfn.size()<<"!";
	ll su=0;
	for(int i=0;i<(1<<dfn.size());i++){
//		cout<<su<<"?\n";
		for(int j=0;j<dfn.size();j++)
			c[dfn[j]]=((i>>j)&1)?+1:-1;
		bool res=1;
		for(auto p:dfn)for(auto v:e[p])
			if(c[p]==1&&c[v]==1)res=0;
		if(res)
			++cac, su=(su+dp(p))%P;
	}
//	cout<<su<<"\n";
	ans=ans*su%P;
	return;
}
int main(){
	ios::sync_with_stdio(0);
	cin.tie(0);
	cout.tie(0);
	cin>>n;
	for(int i=1;i<=n;i++)
		cin>>h[i],
		cnt[h[i]]++;
	for(int i=1;i*i<=1e6;i++){
		for(int j=i+1;2*i*j<=1e6;j++){
			if(j*j>2e6) break;
			int a=j*j-i*i,b=2*i*j;
			if(a>1e6||b>1e6||!cnt[a]||!cnt[b]||(__gcd(a,b)^1))
				continue;
//			cout<<a<<" "<<b<<"\n";
			e[a].push_back(b);
			e[b].push_back(a);
		}
	}
	for(int i=1;i<=1e6;i++)
		if(cnt[i]&&!vis[i])
			solve(i);
	cout<<(ans-1+P)%P;
	return 0;
}
```
