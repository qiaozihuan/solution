感觉还不错的题

首先 $ab$ 这个东西显然不能直接做，考虑转化。对于 $a$，使用经典的处理平方的技巧，就相当于数这样的有序点对 $(u,v)$ 使得 $(u,v)$ 在同一个红色联通块里，$b$ 同理转化。

于是原问题就转化为计算四元有序点对 $(u,v,x,y)$ 使得 $(u,v)$ 在同一个红色连通块中，$(x,y)$ 在同一个蓝色连通块中。枚举每种染色方案去数这个显然不可能，改为对于每个四元组计算有多少染色方案合法。

限制就相当于 $(u,v)$ 路径上的点全部得是红色，$(x,y)$ 上的点全部都是蓝色。记方案数比较麻烦改记概率。因为显然 $(u,v)(x,y)$ 两条路径无交点，二者独立，只需要分别求解概率再相乘即可。我们将所有 $(u,v)$ 的为红色路径概率的和与所有 $(x,y)$ 的为蓝色路径概率的和相乘，这样就得到了所有 $(u,v,x,y)$ 的概率乘积，但是这并不是答案，因为我们还多算了 $(u,v)(x,y)$ 相交的不合法情况，需要统计出来剪掉。

我们熟知 $(u,v)(x,y)$ 相交相当于 $lca(u,v)$ 在 $(x,y)$ 上或 $lca(x,y)$ 在 $(u,v)$ 上，容斥，分别计算出以上两者的概率加起来再减掉两者同时成立即 $lca(u,v)=lca(x,y)$ 的部分，然后这个题就做完了。

接下来具体介绍一下怎么计算，首先有序点对 $(u,v)$ 之间路径全为红色的概率，记 $a_i$ 表示 $i$ 号点为红色的概率，只需要在 $lca(u,v)$ 处统计所有符合条件路径的 $a_i$ 积的和即可，简单 dp，蓝色同理。此时顺便还能将 $lca(u,v)=lca(x,y)$ 的部分统计掉。然后就是统计 $lca(u,v)$ 在 $(x,y)$ 上的路径，依旧枚举 $lca(u,v)$，用前面统计出的 $(u,v)$ 概率和在乘上所有经过 $lca(u,v)$ 的 $(x,y)$ 概率和即可，后者可以简单换根 dp。

然后就做完了，代码，写的比较乱：


```cpp
#include<bits/stdc++.h>
#define ll long long
#define p 998244353ll
#define N 2000009
#define _2 499122177ll
using namespace std;
ll qpow(ll x,ll y){
	if(!y) return 1ll;
	ll tmp=qpow(x,y>>1);
	if(y&1) return tmp*tmp%p*x%p;
	else return tmp*tmp%p;
}
int n;
ll a[N],b[N];
basic_string<int> g[N];
char tmp[N];
ll ans1,ans2,ans3;
ll f1[N],f2[N],h1[N],h2[N],h3[N],h4[N];
void dfs1(int u,int fa){
	ll tmp1=0,tmp2=0;
	for(int v:g[u]){
		if(v==fa) continue;
		dfs1(v,u);
		tmp1+=f1[v]*f1[u]%p;f1[u]=(f1[u]+f1[v]*a[u])%p;
		tmp2+=f2[v]*f2[u]%p;f2[u]=(f2[u]+f2[v]*b[u])%p;
	}
	tmp1+=f1[u];tmp2+=f2[u];tmp1<<=1;tmp2<<=1;f1[u]=(f1[u]+a[u])%p;f2[u]=(f2[u]+b[u])%p;
	tmp1+=a[u];tmp2+=b[u];tmp1%=p;tmp2%=p;
	ans1+=tmp1,ans2+=tmp2;ans3+=tmp1*tmp2%p;h1[u]=tmp1;h2[u]=tmp2;
}
void dfs2(int u,int fa){
	ans3-=(h1[u]*h4[u]+h2[u]*h3[u])%p;
	for(int v:g[u]){
		if(v==fa) continue;
		ll tmp1=2*f1[v]*(f1[u]-a[u]*f1[v]%p+p)%p,tmp2=2*f2[v]*(f2[u]-b[u]*f2[v]%p+p)%p;
		h3[v]=(h3[v]+tmp1)%p;h4[v]=(h4[v]+tmp2)%p;
		f1[v]=(f1[v]+(f1[u]-a[u]*f1[v]%p+p)*a[v])%p;
		f2[v]=(f2[v]+(f2[u]-b[u]*f2[v]%p+p)*b[v])%p;
		dfs2(v,u);
	}
}
int main(){
	ios::sync_with_stdio(false);cin.tie(0);cout.tie(0);
	cin>>n;for(int i=1,x,y;i<n;i++)cin>>x>>y,g[x]+=y,g[y]+=x;
	cin>>tmp;int cnt=0;
	for(int i=1;i<=n;i++){
		if(tmp[i-1]=='r')a[i]=1,b[i]=0;
		if(tmp[i-1]=='b')a[i]=0,b[i]=1;
		if(tmp[i-1]=='w')a[i]=_2,b[i]=_2,++cnt;
	}
	dfs1(1,0);ans1%=p,ans2%=p,ans3+=ans1*ans2%p;
	memcpy(h3,h1,sizeof(h1));memcpy(h4,h2,sizeof(h2));dfs2(1,0);
	ans3=(ans3%p+p)%p;cout<<ans3*qpow(2,cnt)%p<<"\n";
	return 0;
	
}
```
