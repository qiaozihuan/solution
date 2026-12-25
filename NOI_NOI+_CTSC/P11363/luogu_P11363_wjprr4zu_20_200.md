### NOIP2024 T3题解

第一次在正式比赛中场切紫题，写篇题解纪念一下。

这里的原树表示题目给出的树，新树表示通过边 dfs 得到的树。

先看 $k=1$ 的情况，容易发现连接到原树同一个点的边在新树上构成一条链，其中父亲边在第一个，儿子边的顺序任意，每个儿子边下面还挂着自己的子树，于是 $k=1$ 的答案就是原树上以该关键边为根，每个点的儿子个数的阶乘的乘积。

以任意一条关键边为起点遍历，看到这个很容易想到容斥。考虑统计**钦定若干条关键边为根都合法的树**，可以发现一个点上如果连了三条或以上关键边，那么直接不存在合法的树。进一步观察发现如果存在合法的树，那么所有关键边都必须在一条链上。

现在可以开始 dp 了，设为 $y$ 的 $x$ 父节点，**注意这里 $x$ 的子树为传统意义上的子树加上 $(x,y)$ 的边**，设计如下状态：

$d_x$：$x$ 的子树外有被钦定的关键边时，节点 $x$ 的子树内的方案数。

$f_x$：$x$ 的子树外有被钦定的关键边时，子树内已经有**非零条**被钦定的关键边的所有方案的贡献之和，即 $(-1)^{子树内钦定的关键边数量}$ 之和。

$g_x$：$(x,y)$ 为被钦定的关键边时，子树内已经有的被钦定的关键边的所有方案的贡献之和。

$b_x$：$x$ 的子树内有被钦定的关键边时，子树外的方案数。

设 $son_x$ 表示 $x$ 的子节点集合，$deg_x$ 表示 $x$ 的度数。

容易推出以上三个状态的转移：

$d_x=|son_x|!\prod\limits_{i\in son_x}d_i$

$g_x=-[(x,y)为关键边](d_x+\sum\limits_{i\in son_x}\frac{f_id_x}{d_i|son_x|})$

$f_x=g_x+\sum\limits_{i\in son_x}\frac{f_id_x}{d_i|son_x|}$

$b_x=\frac{b_yd_y[(deg_y-1)!]}{d_x|son_y|!}$

初始条件为 $d_x=b_x=1$ 。

最后考虑统计答案。

注意实际的容斥系数是 $(-1)^{子树内钦定的关键边数量-1}$，所以统计答案应将对应贡献乘以 $-1$ 。

链可以分为两类，直链和弯链。

对于直链，在最高的被钦定的关键边处统计答案，所以有：

$ans\gets-g_xb_x$

对于弯链，考虑在 LCA 处统计答案，对于一个点 $x$ 的两个不同的儿子 $i,j$ 组成的**无序对**：

$ans\gets-\frac{f_if_jd_xb_x(deg_x-2)!}{d_id_j|son_x|!}$

因为 $i,j$ 独立，所以这个东西可以直接用前缀和优化。

然后就做完了。

代码不难写，细节有点多但上面基本都说了（等赛场代码发了再放）。

时间复杂度 $O(Tn\log P)$，可以预处理逆元优化到线性，~但是应该避免对程序常系数因子的考察，要是被卡了那素质真差~。

update：在 CCF 机子上过了，但是 T1 挂了 20。赛时代码在 LG 评测机上只有 56pts，以下是卡常后能 AC 的代码。

```cpp
#include<bits/stdc++.h>
#define ll long long
#define ld long double
#define pii pair<ll,ll>
#define ve vector<ll>
#define pb push_back
#define fi first
#define se second
#define mid (l+r>>1)
using namespace std;
const ll N=2e5+2,P=1e9+7;
ll T,n,m,ans,a[N],b[N],c[N],d[N],f[N],g[N],h[N],fc[N],ivf[N],iv[N],D[N];
vector<pii>e[N];
void dfs(ll x,ll y){
	d[x]=D[x]=1;
	for(pii i:e[x])
		if(i.se!=y)
			dfs(i.fi,i.se),h[x]++,
			(d[x]*=d[i.fi])%=P,(D[x]*=D[i.fi])%=P;
	(d[x]*=fc[h[x]])%=P,(D[x]*=ivf[h[x]])%=P;
	for(pii i:e[x])
		if(i.se!=y)
			(f[x]+=f[i.fi]*d[x]%P*D[i.fi]%P*iv[h[x]])%=P;
	if(c[y])a[x]=1,g[x]=(P+P-f[x]-d[x])%P,(f[x]+=g[x])%=P;
}
void Dfs(ll x,ll y){
	if(y){
		b[x]=b[y]*d[y]%P*fc[e[y].size()-1]%P*D[x]%P*ivf[h[y]]%P;
		if(a[x])(ans-=g[x]*b[x])%=P;
	}
	else b[x]=1;
	for(pii i:e[x])
		if(i.fi!=y)Dfs(i.fi,x);
	ll s=0;
	for(pii i:e[x])
		if(i.fi!=y){
			ll z=f[i.fi]*D[i.fi]%P;
			if(e[x].size()>=2)
				(ans-=z*s%P*d[x]%P*b[x]%P*ivf[h[x]]%P*fc[e[x].size()-2])%=P;
			(s+=z)%=P;
		}
}
void slv(){
	cin>>n>>m,fc[0]=ivf[0]=1,ans=0;
	for(ll i=1;i<=n;i++)
		e[i].clear(),a[i]=b[i]=c[i]=d[i]=f[i]=g[i]=h[i]=D[i]=0;
	for(ll i=1,x,y;i<n;i++)
		cin>>x>>y,e[x].pb({y,i}),e[y].pb({x,i});
	for(ll i=1,x;i<=m;i++)cin>>x,c[x]=1;
	dfs(1,0),Dfs(1,0);
	cout<<(ans+P)%P<<'\n';
}
int main(){
	ios::sync_with_stdio(0);
	cin.tie(0),cout.tie(0);
	cin>>T>>T; 
	fc[0]=iv[0]=iv[1]=ivf[0]=1;
	for(int i=2;i<N;i++)
		iv[i]=(P*P-P/i*iv[P%i])%P;
	for(int i=1;i<N;i++)
		fc[i]=fc[i-1]*i%P,
		ivf[i]=ivf[i-1]*iv[i]%P;
	while(T--)slv();
	cerr<<clock();
	return 0;
}
```
