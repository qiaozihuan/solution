看到场上只过了不到 $20$ 个还以为是大难题。

考虑一个类似换根 dp 的东西，看看从 $fa_u$ 到 $u$ 的过程中 $s_u$ 怎么变。

画图容易发现，当 $v\notin Subtree(u)$ 时，$\operatorname{lca}(u,v)=\operatorname{lca}(fa_u,v)$，当 $v\in Subtree$，$\operatorname{lca}(u,v)$ 从 $fa_u$ 变成 $u$。

所以我们只需要对每个点统计出这个变化的量即可，即 $\sum\limits_{v\in Subtree(u)}f(v+d_u)$ 以及 $\sum\limits_{v\in Subtree(u)}f(v+d_{fa_u})=\sum\limits_{v\in Subtree(u)}f(v+d_u-1)$。

这样就变成数据结构题了，简单梳理一下我们的数据结构需要支持什么，维护一个可重集 $S$，支持插入一个数，查询 $\sum\limits_{x\in S}f(x)$，对所有 $x\in S$ 做 $x\gets x-1$，最好还能支持合并。这样我们对每个询问从下往上扫一遍，每次合并所有子树的集合，然后插入 $u+d_u$，查询出 $\sum\limits_{v\in Subtree(u)}f(v+d_u)$，然后 $x\gets x-1$，查询出 $\sum\limits_{v\in Subtree(u)}f(v+d_u-1)$，最后再从上往下扫一遍求出所有 $s_u$ 即可。

因为 $f(x)$ 与二进制关联比较大，考虑 Trie。每个节点维护其子树中的数以它为根的子 Trie 中所有节点的和，有转移 $tr_x=a_0tr_{ch_{x,0}}+a_1tr_{ch_{x,1}}$。这样除了 $x\gets x-1$ 都很容易维护。考虑 $x\gets x-1$ 怎么做，发现每次 $-1$ 都是把一个形如 $10000$ 的后缀变为 $01111$，本质不同的需要变的后缀不超过 $O(\log n)$ 种，于是把二进制前后反转一下，低位存在前面高位存在后面，直接模拟即可。

时空复杂度都是 $O(Tn\log n)$。

```cpp
#include<bits/stdc++.h>
#define ll long long
#define N 200009
using namespace std;
struct FastMod{
	ll m;int ppp;
	void init(int pp){
    	m=((__int128)1<<63)/pp;ppp=pp;
	}
	auto operator()(ll x)->ll{return x-((__int128(x)*m)>>63)*ppp;}
} md;
ll p=1;
inline ll M(ll x){
	x=md(x);
	if(x>=p)x-=p;
	return x;
};
basic_string<int> g[N];
ll a[21][2];int dep[N];
int ch[N*22][2],pos[N*22],fa[N*22],tot;ll tr[N*22];
inline int nnode(){
	++tot;fa[tot]=tr[tot]=ch[tot][0]=ch[tot][1]=0;
	return tot;
}
void up(int rt){
	tr[rt]=M(tr[ch[rt][0]]*a[pos[rt]][0]+tr[ch[rt][1]]*a[pos[rt]][1]);
}
void insert(int &rt,int x){
	if(!rt)rt=nnode();
	for(int i=0;i<=20;i++){
		int y=(x>>i)&1;pos[rt]=i;
		if(!ch[rt][y])ch[rt][y]=nnode();
		fa[ch[rt][y]]=rt;rt=ch[rt][y];
	}
	tr[rt]=M(tr[rt]+1);
	while(fa[rt])rt=fa[rt],up(rt);
}
int merge(int x,int y){
	if(!x||!y)return x^y;
	tr[x]=M(tr[x]+tr[y]);
	ch[x][0]=merge(ch[x][0],ch[y][0]);
	if(ch[x][0])fa[ch[x][0]]=x;
	ch[x][1]=merge(ch[x][1],ch[y][1]);
	if(ch[x][1])fa[ch[x][1]]=x;
	return x;
}
void mns(int rt){
	while(1){
		swap(ch[rt][0],ch[rt][1]);
		if(ch[rt][1])rt=ch[rt][1];
		else break;
	}
	while(rt)up(rt),rt=fa[rt];
}
int n,rt[N],Rt;
ll f[N];
void dfs1(int u,int fa){
	dep[u]=dep[fa]+1;rt[u]=0;
	for(int v:g[u]){
		if(v==fa)continue;
		dfs1(v,u);rt[u]=merge(rt[u],rt[v]);
	}
	insert(rt[u],u+dep[u]);
	f[u]=tr[rt[u]];
	if(u^Rt){
		mns(rt[u]);f[u]=M(f[u]-tr[rt[u]]);
	}
}
void dfs2(int u,int fa){
	f[u]=M(f[u]+f[fa]);
	for(int v:g[u]){
		if(v==fa)continue;
		dfs2(v,u);
	}
}
void solve(){
	cin>>Rt>>p;md.init(p);tot=0;
	for(int i=0;i<=20;i++)cin>>a[i][0];
	for(int i=0;i<=20;i++)cin>>a[i][1];
	dfs1(Rt,0);dfs2(Rt,0);
	ll ans=0;for(int i=1;i<=n;i++)ans^=f[i]*i;
	cout<<ans<<"\n";
}
int main(){
	ios::sync_with_stdio(false);cin.tie(0);cout.tie(0);
	cin>>n;for(int i=1,x,y;i<n;i++)cin>>x>>y,g[x]+=y,g[y]+=x;
	int T;cin>>T;while(T--)solve();return 0;
}
```
