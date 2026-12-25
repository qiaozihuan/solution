# P1600

[原题戳这里](https://www.luogu.com.cn/problem/P1600)

## 题目背景

NOIP2016 提高组 D1T2

# 思路

我们很明显可以将一个人的跑步路线分为 $s_i\Rightarrow\operatorname{lca}(s_i,t_i)$ 以及 $\operatorname{lca}(s_i,t_i)\Rightarrow\ t_i$ 两部分。

设 $dep_x$ 为节点 $x$ 的深度，$fa_x$ 表示节点 $x$ 的父节点。

我们考虑这两种情况所对应的可行情况。

考虑下图：（$fi$ 是第一个观察员，$se$ 是第二个观察员，$x$ 是起始点，$y$ 是终点）

![113](https://cdn.luogu.com.cn/upload/image_hosting/rwogm909.png?x-oss-process=image/resize,m_lfit,h_170,w_225)

那么很明显，当 $fi$ 可以被贡献当且仅当 $dep_x-dep_{fi}=w_{fi}$，而 $se$ 能被贡献当且仅当 $dep_x+dep_{se}-2\times dep_{lca}=w_{se}$。

我们考虑把这两种情况分开讨论。

首先是第一种，通过移项可以把上面那个式子转换成 $dep_x=dep_{fi}+w_{fi}$，而 $x$ 能做出贡献只能在路径 $x\Rightarrow\operatorname{lca}(x,y)$，那么我们可以认为其实是在上面那条路径上增加了一个来自于 $x$ 的价值为一的贡献。那么我们就不难想到使用树上差分了。即我们认为 $x$ 的贡献在 $x$ 出现，在 $\operatorname{lca}(x,y)$ 处消失。而我们把 $dep_x$ 的贡献加上一，其实对于在这条路径上的每一个满足条件点 $fi$ 的 $dep_{fi}+w_{fi}$ 加上一。

然后我们来考虑第二种。其实和第一种差不多，通过移项得到 $dep_{x}-dep_{lca}\times 2=w_{se}-dep_{se}$，那么和第一种同样的，把 $dep_{x}-dep_{lca}\times 2$ 的贡献加一，其实就是把 $w_{se}-dep_{se}$ 的贡献加一。而该贡献能够实行显然是在路径 $y\Rightarrow\operatorname{lca}(x,y)$ 上。

所以我们存下每个物品出现和消失的时间，提前存下在考虑节点 $x$ 之前的贡献，在考虑加上节点 $x$ 的，显然，节点 $x$ 的贡献就是两者相减的结果。

# Ac code

```cpp
#include<bits/stdc++.h>
#include<vector>
#define ll long long
#define ma make_pair
#define fi first
#define se second
using namespace std;
const ll N=3e5+5;
ll n,m,ans[N],dep[N]={0ll,1ll},f[N],fa[N],w[N],sum[N],Ans[N],in[N*2][5];
bool bo[N],vis[N];
vector<ll>v[N];
vector<pair<ll,ll> >q[N],zh[N],fu[N];
pair<ll,ll> p[N];
ll find(ll x) {return fa[x]=(fa[x]==x)?x:find(fa[x]);}
void dfs(ll x){
	vis[x]=true;
	for(ll i=0;i<v[x].size();i++){
		ll y=v[x][i];
		if(vis[y]==false){
			f[y]=x,dep[y]=dep[x]+1;//父节点 + 深度 
			dfs(y);
			ll fx=find(x),fy=find(y);
			if(fx==fy) continue;
			fa[fy]=fx;
		}
	}
	for(ll i=0;i<q[x].size();i++){
		ll y=q[x][i].fi;
		if(vis[y]==true && bo[q[x][i].se]==false){
			ll fy=find(y);
			bo[q[x][i].se]=true;
			ans[q[x][i].se]=fy;
		}
	}
}
void Dfs(ll x){
	vis[x]=true;
	ll s1=dep[x]+w[x],s2=w[x]-dep[x]+N;
	ll now0=in[s1][0ll],now1=in[s2][1ll];//记录之前的 
	for(ll i=0;i<zh[x].size();i++){
		ll y=zh[x][i].se,z=zh[x][i].fi;
		in[y][z]++;
	}
	for(ll i=0;i<fu[x].size();i++){
		ll y=fu[x][i].se,z=fu[x][i].fi;
		in[y][z]--;
	}
	for(ll i=v[x].size()-1ll;i>=0ll;i--){
		ll y=v[x][i];
		if(vis[y]==true) continue;
		Dfs(y);
	}
	ans[x]=in[s1][0ll]-now0+in[s2][1ll]-now1;//做差 
}
int main(){
	cin.tie(0);
	cout.tie(0);
	ios::sync_with_stdio(false);
	cin>>n>>m;
	for(ll i=1;i<=n;i++) fa[i]=i;
	for(ll i=1,x,y;i<n;i++){
		cin>>x>>y;
		v[x].push_back(y);
		v[y].push_back(x);
	}
	for(ll i=1;i<=n;i++) cin>>w[i];
	for(ll i=1,x,y;i<=m;i++){
		cin>>x>>y;
		q[x].push_back(ma(y,i));
		q[y].push_back(ma(x,i));
		p[i]=ma(x,y);
	}
	dfs(1ll);//tarjan 求 lca 
	for(ll i=1;i<=m;i++){
		ll x=p[i].fi,y=p[i].se;
		//差分 
		zh[x].push_back(ma(0ll,dep[x]));
		fu[f[ans[i]]].push_back(ma(0ll,dep[x]));
		zh[y].push_back(ma(1ll,dep[x]-2*dep[ans[i]]+N));
		fu[ans[i]].push_back(ma(1ll,dep[x]-2*dep[ans[i]]+N));
	}
	for(ll i=1;i<=n;i++) vis[i]=false;
	Dfs(1ll);//跑差分 
	for(ll i=1;i<=n;i++) cout<<ans[i]<<" ";
	return 0;
}
```

番外：~~题解里好像只有我一个人用 tarjan 求 lca~~？
