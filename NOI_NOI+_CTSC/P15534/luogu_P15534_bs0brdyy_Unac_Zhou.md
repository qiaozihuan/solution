性质：若按顺序交换 $u→v$ 可以货物 $a→b$，则 $v→u$ 会 $b→a$。推论：$u→v,v→u$ 货物不变。（$v$ 交易两次）

考虑将 $u→v$ 拆成全和 $1$ 相关，具体地，$x→1,1→lca,fa_{lca}→1,1→y$。

先考虑 $1→x$。考虑离线，维护答案 $s_i$ 表示 $1$ 节点时货物 $i$ 在当前离线的 $u$ 节点时变为 $s_i$。

发现交换需要维护 $t_i$ 表示 $s_{t_i}=i$，显然 $s,t$ 均为排列。

再考虑 $x→1$。若 $x$ 时为货物 $a$，$1$ 时为 $g_a$，考虑反推，根据性质对于 $1→x$ 是 $g_a→a$，则 $s_{g_a}=a$，则 $g_a=t_a$。

:::info[拓展结论（选读）]
最初排列 $p_i=i$，多个操作，每次给定 $x,y$。

正序交换元素值 $x,y$ $=$ 倒序交换下标 $x,y$。

如果都是正序，那么两个排列将会成为对方的反函数。

原因：上述 $s$ 反向操作 $=$ $t$ 的操作；$s$ 和 $t$ 是反函数。（你会发现 $t$ 就是单纯交换下标）

好高深，想不动了。甚至还没往置换环方向去向。感觉还有好多性质。
:::
:::success[code]
绝世【】题，场上时间根本不够想啊，神秘卡双 $\log$ 放过 $O(nq)$ 还把我卡到 3.87s 的数据。能过就行（

好在码量不算大。这里 dfn 求 lca。

我连边 $0→1$ 处理的，没啥意义。

~~本场比赛唯一不涉及某两人名字首字母都带 l 和 y 的组合（？）的题~~

---

以下为精简版：
```cpp
//省去快读 rd() 和求 fa,lca 部分（一大坨） 
#include<bits/stdc++.h>
using namespace std;
typedef long long ll;
const ll N=1e6+10,M=20;
struct D{ll a; bool f;};
vector<ll> e[N],w[N]; ll u,v,n,j,q,c;
//e:邻接表；w:离线挂节点 
ll l[N],a[N],b[N],r[N][4];
//l:当前货物；r:拆成的四段 
ll s[N],t[N],d[N];//d:fa
void cal(ll u){//交换 
	ll &x=t[a[u]],&y=t[b[u]];
	swap(s[x],s[y]),swap(x,y);
}
void dfs(ll u){//离线处理 
	cal(u);
	for(auto v:w[u])//j&1?0->x:x->0
	l[v]=j&1?s[l[v]]:t[l[v]];
	w[u].clear();
	for(auto v:e[u])
	if(v!=d[u]) dfs(v);
	cal(u);
}
int main(){
	for(ll i=1;i<=n;i++) s[i]=t[i]=i;//初始化 s_i=i
	//省略读入建图 
	e[0].push_back(1);//建 0 点 
	for(ll i=1;i<=q;i++){
		rd(u),rd(v),rd(l[i]);//拆分四段 
		r[i][0]=u,r[i][3]=v;
		r[i][1]=/*lca*/;
		r[i][2]=d[r[i][1]];
	}
	for(j=0;j<4;j++){//这四段求解是依赖前一段的
		for(ll i=1;i<=q;i++)
		w[r[i][j]].push_back(i); dfs(0);//离线挂节点 
	}
	for(ll i=1;i<=q;i++)
	printf("%lld\n",l[i]);
	return 0;
}
```
以下为原版：
```cpp
#include<bits/stdc++.h>
using namespace std;
typedef long long ll;
const ll N=1e6+10,M=20;
struct D{ll a; bool f;};
vector<ll> e[N],w[N]; ll u,v,n,j,q,c;
ll lg[N],l[N],a[N],b[N],h[N],r[N][4];
ll f[M][N],d[N],s[N],t[N],p[N];
void rd(ll &x){
	x=0; char c=' ';
	while((c=getchar())<48);
	do x=x*10+c-48;
	while((c=getchar())>47);
}
ll g(ll x,ll y){return p[x]<p[y]?x:y;}
void init(ll u,ll fa){
	d[u]=fa,f[0][++c]=u;
	h[u]=c,p[u]=p[fa]+1;
	for(auto v:e[u])
	if(v!=fa) init(v,u);
}
void cal(ll u){
	ll &x=t[a[u]],&y=t[b[u]];
	swap(s[x],s[y]),swap(x,y);
}
void dfs(ll u){
	cal(u);
	for(auto v:w[u])
	l[v]=j&1?s[l[v]]:t[l[v]];
	w[u].clear();
	for(auto v:e[u])
	if(v!=d[u]) dfs(v);
	cal(u);
}
int main(){
	rd(n),rd(q),lg[0]=-1;
	for(ll i=1;i<=n;i++)
	rd(a[i]),s[i]=t[i]=i;
	for(ll i=1;i<=n;i++)
	rd(b[i]),lg[i]=lg[i>>1]+1;
	for(ll i=1;i<n;i++){
		rd(u),rd(v);
		e[u].push_back(v);
		e[v].push_back(u);
	}
	e[0].push_back(1),init(1,0);
	for(ll i=0;i<M-1;i++)
	for(ll j=1;j+(1<<i+1)-1<=n;j++)
	f[i+1][j]=g(f[i][j],f[i][j+(1<<i)]);
	for(ll i=1;i<=q;i++){
		rd(u),rd(v),rd(l[i]);
		r[i][0]=u,r[i][3]=v;
		if(h[u]>h[v]) swap(u,v);
		ll F=lg[h[v]-h[u]+1];
		ll H=f[F][h[v]-(1<<F)+1];
		ll G=g(f[F][h[u]],H);
		r[i][1]=G==u?u:d[G];
		r[i][2]=d[r[i][1]];
	}
	dfs(0);
	for(j=0;j<4;j++){
		for(ll i=1;i<=q;i++)
		w[r[i][j]].push_back(i); dfs(0);
	}
	for(ll i=1;i<=q;i++)
	printf("%lld\n",l[i]);
	return 0;
}
