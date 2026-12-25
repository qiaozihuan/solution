退役前最后一发题解。

操作一是一个区间推平，顺便把每个颜色段都加上一个值，使用 ODT 简单维护。

操作二是每个颜色加，显然无法直接枚举颜色段加，考虑将这个操作延迟生效，在查询的时候再生效。

具体的，每个颜色维护一个 $tag$，询问的时候加上该位置颜色的 $tag$ 即可。

问题在于，直接这样维护可能会让区间推平的时候，某些位置的 $tag$ 还没有生效就被转移走了，我们要使其生效，故维护每个点 $i$ 的 $val_i-tag_{col_i}$，在改变颜色的时候区间加 $tag_{col_i}$，区间减 $tag_{newcol}$，使用树状数组维护即可。

```cpp
#include<bits/stdc++.h>
#define ll long long
#define ull unsigned long long
#define R register
#define F(i,a,b) for(int i = (a);i<=(b);i++)
using namespace std;
inline int read(){R int x=0,t=1;R char ch=getchar();while(ch<'0'||ch>'9'){if(ch=='-') t=-1;ch=getchar();}while(ch>='0'&&ch<='9'){x=(x<<1)+(x<<3)+(ch^48);ch=getchar();}return x*t;}
const int N=4e5+10;
int n,m,q,col[N];
ll tag[N];
struct node
{
	int l,r;
	mutable int col;
};
bool operator <(const node &x,const node &y)
{
	return x.l<y.l;
}
set<node>odt;
vector<int>g[N];
inline void add(int ui,int vi)
{
	g[ui].push_back(vi);
	return;
}
int tot,dep[N],id[N],f[N][22];
void dfs(int u,int fa)
{
	f[++tot][0]=u;
	id[u]=tot;
	dep[u]=dep[fa]+1;
	for(int v:g[u]){
		if(v==fa) continue;
		dfs(v,u);
		f[++tot][0]=u;
	}
	return;
}
int cmp(int x,int y)
{
	return (dep[x]<dep[y]?x:y);
}
int get_lca(int x,int y)
{
	x=id[x],y=id[y];
	if(x>y) swap(x,y);
	int k=log2(y-x+1);
	return cmp(f[x][k],f[y-(1<<k)+1][k]);
}
int dis(int x,int y)
{
	int lca=get_lca(x,y);
	return dep[x]+dep[y]-2*dep[lca];
}
inline int lowbit(int x)
{
	return x&(-x);
}
namespace BIT
{
	ll c[N];
	void add(int l,int r,ll k)
	{
		r++;
		for(;r<=m;r+=lowbit(r)){
			c[r]-=k;
		}
		for(;l<=m;l+=lowbit(l)){
			c[l]+=k;
		}
		return;
	}
	ll query(int x)
	{
		ll ans=0;
		for(;x;x-=lowbit(x)){
			ans+=c[x];
		}
		return ans;
	}
}
auto split(int x)
{
	auto it=odt.lower_bound({x,0,0});
	if(it!=odt.end() && it->l==x) return it;
	it--;
	int l=it->l,r=it->r,col=it->col;
	odt.erase(it);
	odt.insert({l,x-1,col});
	return odt.insert({x,r,col}).first;
}
void modify(int l,int r,int c)
{
	auto itr=split(r+1),itl=split(l);
	for(auto it=itl;it!=itr;it++){
	//	cout << it->l << " " << it->r << '\n';
		BIT::add(it->l,it->r,tag[it->col]);
		BIT::add(it->l,it->r,-dis(c,it->col));
	}
	odt.erase(itl,itr);
	odt.insert({l,r,c});
	BIT::add(l,r,-tag[c]);
	return;
}
ll get_tag(int x)
{
	auto it=odt.lower_bound({x,0,0});
	if(it!=odt.end() && it->l==x)  return tag[it->col];
	it--;
	return tag[it->col];
}
signed main()
{
	n=read(),m=read(),q=read();
	F(i,1,m){
		col[i]=read();
	}
	F(i,2,n){
		int ui=read(),vi=read();
		add(ui,vi);
		add(vi,ui);
	}
	F(i,1,m) odt.insert({i,i,col[i]});
	dfs(1,0);
	for(int j = 1;(1<<j)<=tot;j++){
		for(int i = 1;i+(1<<j-1)<=tot;i++){
			f[i][j]=cmp(f[i][j-1],f[i+(1<<j-1)][j-1]);
		}
	}
	while(q--){
		char op;
		cin >> op;
		if(op=='t'){
			int l=read(),r=read(),c=read();
			modify(l,r,c);
		}
		else if(op=='e'){
			int c=read(),d=read();
			tag[c]+=d;
		}
		else{
			int x=read();
			cout << BIT::query(x)+get_tag(x) << '\n';
		}
	}
	return 0;
}

```
