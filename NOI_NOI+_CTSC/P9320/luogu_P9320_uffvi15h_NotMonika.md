csp-s 赛后复健第一道紫题。  
研究一下操作：  
1. 区间推平。注意到对于“游客所在城市”只有这一个修改操作，odt 均摊是 $\mathcal{O}(n\log n)$ 的。
2. 同颜色颜色段加（距离可以直接树剖 lca 求）。很明显，不能枚举颜色段，这种做法最好也会 [T 两个点](https://www.luogu.com.cn/record/256768223)。考虑延迟贡献，只在离开和询问时加上贡献。在到达下一个城市时，需要避免加上累加过的贡献，所以我们在到达时要减去这一点的贡献。
3. 单点求和。结合操作 2 可以用差分树状数组。

然后就可以做了。  
[AC Code](https://www.luogu.com.cn/record/256769869): 
```
#include<bits/stdc++.h>
#include<bits/extc++.h>
using namespace std;
using namespace __gnu_cxx;
using namespace __gnu_pbds;
#define lowbit(x) ((x)&(-x))
#define int long long
const int N=2e5+5;
map<int,int> odt;
int n,m,q,x,y,z,tag[N];
char op;
//bit
int a[N];
void add(int x,int v){while(x<=m)a[x]+=v,x+=lowbit(x);}
void add(int l,int r,int v){add(l,v),add(r,-v);}
int query(int x){int ans=0;while(x)ans+=a[x],x-=lowbit(x);return ans;}
//hld
vector<int> e[N];
int siz[N],top[N],fa[N],dep[N],hson[N];
void dfs1(int u){
	siz[u]=1;
	for(int v:e[u]){
		if(v==fa[u])continue;
		fa[v]=u,dep[v]=dep[u]+1,dfs1(v),siz[u]+=siz[v];
		if(siz[v]>siz[hson[u]])hson[u]=v;
	}
}
void dfs2(int u,int t){
	top[u]=t;
	if(hson[u]){
		dfs2(hson[u],t);
		for(int v:e[u]){
			if(v==fa[u]||v==hson[u])continue;
			dfs2(v,v);
		}
	}
}
int lca(int u,int v){
	while(top[u]!=top[v]){
		if(dep[top[u]]<dep[top[v]])swap(u,v);
		u=fa[top[u]];
	}
	return dep[u]>dep[v]?v:u;
}
int pl(int u,int v){
	int l=lca(u,v);
	return abs(dep[u]-dep[l])+abs(dep[v]-dep[l]);
}
//odt
void split(int x){odt[x]=prev(odt.upper_bound(x))->second;}
void assign(int l,int r,int x){split(l),split(r+1),odt.erase(odt.find(l),odt.find(r+1)),odt[l]=x;}
void pf1(int l,int r,int x){
	split(l),split(r+1);
	for(auto it=odt.find(l),ed=odt.find(r+1);it!=ed;it++)add(it->first,next(it)->first,-pl(it->second,x)+tag[it->second]-tag[x]);
	assign(l,r,x);
}
void pf2(int x,int y){tag[x]+=y;}
int32_t main(){
	ios::sync_with_stdio(0);cin.tie(0);cout.tie(0);
	cin >> n >> m >> q;
	odt[1]=odt[m+1]=0;
	for(int i=1;i<=m;i++)cin >> x,assign(i,i,x);
	for(int i=1;i<n;i++)cin >> x >> y,e[x].push_back(y),e[y].push_back(x);
	dfs1(1),dfs2(1,1);
	while(q--){
		cin >> op;
		if(op=='t'){
			cin >> x >> y >> z;
			pf1(x,y,z);
		}else if(op=='e'){
			cin >> x >> y;
			pf2(x,y);
		}else{
			cin >> x;
			cout << query(x)+tag[prev(odt.upper_bound(x))->second] << '\n';
		}
	}
}
```
