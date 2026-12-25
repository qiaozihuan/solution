定义 $f_u$ 表示以 $u$ 为根的子树中以 $u$ 为端点的链的个数。

那么容易得到

$$f_u=\displaystyle{\sum_{v\in son_u}(2\times f_v+1)}$$

设 $ans_u$ 表示整个树的根是 $u$ 的情况下，方案的总数。

则 $ans_u$

$\begin{aligned}
&=f_u+\displaystyle{(\sum_{j\in son_u}\sum_{k\in son_u,k\neq j}(2\times f_j+1)\times(2\times f_k+1))\div 2}\\
&=f_u+\displaystyle{((\sum_{j\in son_u}(2\times f_j+1))^2-\sum_{j\in son_u}(2\times f_j+1)^2)\div 2}
\end{aligned}$

这可以在 $O(n)$ 的复杂度内求出。

那么我们进行一次换根 dp 即可。

```cpp
#include<bits/stdc++.h>
#define mod 1000000007
#define int long long
#define add(a,b) ((a)+(b))%mod
#define sub(a,b) (((a)-(b))%mod+mod)%mod
#define mul(a,b) (a)%mod*(b)%mod
using namespace std;
int n,u,v,ans1,f[500005],sum,ans;
vector<int> ve[500005];
void dfs1(int u,int fa){
	for(int v:ve[u]){
		if(v==fa)continue;
		dfs1(v,u);
		f[u]+=2ll*f[v]+1;
		f[u]%=mod;
	}
}
void dfs2(int u,int fa,int anss){
	int ansu=f[u]+2ll*anss+1,sum=0;
	if(u==1)ansu--;
	for(int v:ve[u]){
		if(v==fa)sum=add(sum,2ll*anss+1);
		else sum=add(sum,2ll*f[v]+1);
	}
	sum=mul(sum,sum);
	for(int v:ve[u]){
		if(v==fa)sum=sub(sum,mul(2ll*anss+1ll,2ll*anss+1ll));
		else sum=sub(sum,mul(2ll*f[v]+1ll,2ll*f[v]+1ll));
	}
	sum=mul(sum,500000004ll);
	ansu=add(ansu,sum);
	ans^=ansu*u;
	//cout<<u<<" "<<ansu<<"\n";
	for(int v:ve[u]){
		if(v==fa)continue;
		if(u==1)dfs2(v,u,add(sub(f[u],2ll*f[v]+1),2ll*anss));
		else dfs2(v,u,add(sub(f[u],2ll*f[v]+1),2ll*anss+1ll));
	}
}
signed main(){
	cin>>n;
	for(int i=1;i<n;i++)cin>>u>>v,ve[u].emplace_back(v),ve[v].emplace_back(u);
	dfs1(1,-1);
	dfs2(1,-1,0);
	cout<<ans;
	return 0;
}
```
