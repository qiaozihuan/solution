### 思路：

注意到有**对距离不超过 $d$ 的点**修改，考虑点分树。

修改操作：

- 类似标记永久化，令 $rt_{u,0/1,i}$ 表示将点分树上 $u$ 子树内与 $u$ 或 $fa_u$ 原树距离为 $i$ 增加的值。

- 注意到 $rt$ 是区间修改，单点查询，可以直接使用树状数组维护差分数组（毕竟线段树常数较大），然后用 `vector` 动态开空间。

- 假设对距离 $x$ 不超过 $k$ 的点的权值加上 $w$：

  - 初始肯定要将 $u$ 子树内距离为 $[0,k]$ 的点的权值加上。
  
  - 然后暴力跳父亲，令 $d$ 为 $dis(x,fa_i)$。
  
  - 先将 $fa_i$ 子树内距离为 $[0,k-d]$ 的点的权值加上。
  
  - 注意到会将 $u$ 子树内到 $fa_i$ 距离为 $[0,k-d]$ 的点算重，将贡献减去即可。
  
查询操作：

- 暴力跳父亲，加上路径上的操作权值即可。

时间复杂度为 $O(N \log^2 N)$，空间复杂度为 $O(N \log N)$。

### 完整代码：

```cpp
#include<bits/stdc++.h>
#define Add(x,y) (x+y>=mod)?(x+y-mod):(x+y)
#define lowbit(x) x&(-x)
#define full(l,r,x) for(auto it=l;it!=r;it++) (*it)=x
#define Full(a) memset(a,0,sizeof(a))
#define open(s1,s2) freopen(s1,"r",stdin),freopen(s2,"w",stdout);
using namespace std;
typedef double db;
typedef long long ll;
const ll N=100100,M=17;
inline ll read(){
    ll x=0,f=1;
    char c=getchar();
    while(c<'0'||c>'9'){
        if(c=='-')
          f=-1;
        c=getchar();
    }
    while(c>='0'&&c<='9'){
        x=(x<<1)+(x<<3)+(c^48);
        c=getchar();
    }
    return x*f;
}
inline void write(ll x){
	if(x<0){
		putchar('-');
		x=-x;
	}
	if(x>9)
	  write(x/10);
	putchar(x%10+'0');
}
inline char get(){
	char c;
	while(1){
		c=getchar();
		if(c=='Q'||c=='M')
		  break;
	}
	return c;
}
class Seg_Tree{
public:
	vector<ll> a[N][2];
	void init(ll x,ll y,bool f){
		a[x][f].resize(y);
	}
	void add(ll x,bool f,ll i,ll w){
		if(i>=a[x][f].size())
		  return ;
		for(int j=i;j<a[x][f].size();j+=lowbit(j))
		  a[x][f][j]+=w;
	}
	void update(ll x,bool f,ll l,ll r,ll w){
		add(x,f,l+1,w);
		add(x,f,r+2,-w);
	}
	ll query(ll x,bool f,ll i){
		i++;
		if(i>=a[x][f].size())
		  return 0;
		ll ans=0;
		for(int j=i;j;j-=lowbit(j))
		  ans+=a[x][f][j];
		return ans;
	}
}T;
char op;
ll n,m,x,y,z;
vector<ll> E[N];
void add(ll u,ll v){
	E[u].push_back(v);
	E[v].push_back(u);
}
namespace LCA{
	ll siz[N],z[N],t[N],d[N],fa[N];
	void dfs1(ll u,ll f){
		siz[u]=1;
		for(auto v:E[u]){
			if(v==f)
			  continue;
			d[v]=d[u]+1;
			fa[v]=u;
			dfs1(v,u);
			siz[u]+=siz[v];
			if(siz[v]>siz[z[u]])
			  z[u]=v;
		}
	}
	void dfs2(ll u,ll k){
		t[u]=k;
		if(!z[u])
		  return ;
		dfs2(z[u],k);
		for(auto v:E[u]){
			if(v==fa[u]||v==z[u])
			  continue;
			dfs2(v,v);
		}
	}
	ll Lca(ll u,ll v){
		while(t[u]!=t[v]){
			if(d[t[u]]<d[t[v]])
			  swap(u,v);
			u=fa[t[u]];
		}
		return d[u]<d[v]?u:v;
	}
	ll dis(ll u,ll v){
		return d[u]+d[v]-2ll*d[Lca(u,v)];
	}
	void init(){
		dfs1(1,1);
		dfs2(1,1);
	}
};
namespace Tree{
	ll sum,Max,root;
	ll siz[N],dep[N],fa[N];
	ll dis[N][M];
	bool del[N];
	void getroot(ll u,ll fa){
		ll s=0;
		siz[u]=1;
		for(auto v:E[u]){
			if(del[v]||v==fa)
			  continue;
			getroot(v,u);
			siz[u]+=siz[v];
			s=max(s,siz[v]);
		}
		s=max(s,sum-siz[u]);
		if(s<Max){
			Max=s;
			root=u;
		}
	}
	void Get(ll u,ll s){
		root=u;
		sum=Max=s;
		getroot(u,0);
		getroot(root,0);
	}
	void solve(ll u){
		T.init(u,siz[u]+3,0);
		del[u]=1;
		for(auto v:E[u]){
			if(del[v])
			  continue;
			Get(v,siz[v]);
			fa[root]=u;
			dep[root]=dep[u]+1;
			T.init(root,siz[root]+3,1);
			solve(root);
		}
	}
	void init(){
		LCA::init();
		Get(1,n);
		solve(root);
		for(int i=1;i<=n;i++)
		  for(int j=i;j;j=fa[j])
		    dis[i][dep[i]-dep[j]]=LCA::dis(i,j);
	}
	ll query(ll x){
		ll ans=T.query(x,0,0);
		for(ll i=x;fa[i];i=fa[i]){
			ll d=dis[x][dep[x]-dep[fa[i]]];
			ans+=T.query(fa[i],0,d);
			ans+=T.query(i,1,d);
		}
		return ans;
	}
	void update(ll x,ll k,ll w){
		T.update(x,0,0,k,w);
		for(ll i=x;fa[i];i=fa[i]){
			ll d=dis[x][dep[x]-dep[fa[i]]];
			if(k<d)
			  continue;
			T.update(fa[i],0,0,k-d,w);
			T.update(i,1,0,k-d,-w);
		}
	}
};
int main(){
	n=read(),m=read();
	for(int u,v,i=1;i<n;i++){
		u=read(),v=read();
		add(u,v);
	}
	Tree::init();
	while(m--){
		op=get(),x=read();
		if(op=='Q'){
			write(Tree::query(x));
			putchar('\n');
		}
		else{
			y=read(),z=read();
			Tree::update(x,y,z);
		}
	}
	return 0;
}
```
