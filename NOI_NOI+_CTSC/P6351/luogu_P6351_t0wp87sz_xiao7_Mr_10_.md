考虑转化问题，一个很显然的结论是两个点在同一个点双内是存在两点两条不相交的路径的充要条件。

然后我们倒着做，这样就把删边改为加边。

不难注意到实际上难以动态维护 dfs 树，不妨为每一条边设一个边权 $t_{i}$，表示在 $t_{i}$ 时刻出现。随后我们跑一遍最小生成树，我们就知道哪些边出现的时候产生了新的边双了。

然后使用并查集维护即可，我们规定做边双合并的时候，每个并查集的祖先为深度最小的节点，因为涉及并查集合并，我们可以暴力逐步合并，每次将并查集根节点深度较大的集合与其父亲所在集合合并即可。

实际上你发现不必对边排序，直接扫一遍加入再倒过来即可，时间复杂度可以认为是 $O(n+m)$ 的。

这是考试原题顺口说一句。


```cpp
#include<bits/stdc++.h>
using namespace std;
const int N=1e6+5;
struct tmper{int u,v;}a[N];
struct ques{int op,u,v;}wt[N];
struct Point{int v,val;};vector <Point> e[N];
int n,u,v,m,b[N],q,id,pos[N],cnt,dfn[N],vis[N],f[N],tim,ft[N];
int getf(int u){return f[u]==u?u:f[u]=getf(f[u]);}
void add(int u,int v,int w){
	e[u].push_back((Point){v,w});
	e[v].push_back((Point){u,w});
}
void dfs(int u,int fa){
	pos[u]=++cnt;
	for(int i = 0;i < e[u].size();i++){
		int v=e[u][i].v,val=e[u][i].val;
		if(v==fa)continue;
		b[v]=val,ft[v]=u,dfs(v,u);
	}dfn[u]=cnt;
}int col[N];
void insert(int &tlh){col[b[tlh]]++;if(col[b[tlh]]==2)f[tlh]=getf(ft[tlh]);tlh=getf(ft[tlh]);}
inline void merge(int u,int v){
    int l=min(pos[u],pos[v]),r=max(pos[u],pos[v]);
    int tlh=getf(u);
    while(pos[tlh]>l||dfn[tlh]<r)insert(tlh);tlh=getf(v);
    while(pos[tlh]>l||dfn[tlh]<r)insert(tlh);
    return ;
}int ans[N];
char op;
map <pair<int,int>,int> mp;
int main(){
	ios::sync_with_stdio(0);
	cin.tie(0),cout.tie(0);
	cin >> n >> m >> q;
	for(int i = 1;i <= m;i++){
		cin >> a[i].u >> a[i].v;
		if(a[i].u>a[i].v)swap(a[i].u,a[i].v);
		mp[make_pair(a[i].u,a[i].v)]=i;
	}
	for(int i = 1;i <= q;i++){
		cin >> op >> u >> v;
		if(op=='Z'){
			if(u>v)swap(u,v);
			int id=mp[make_pair(u,v)];vis[id]=1;
			wt[i]=(ques){1,u,v};
		}
		else wt[i]=(ques){2,u,v};
	}
	for(int i = 1;i <= n;i++)f[i]=i;
	for(int i = 1;i <= m;i++){
		if(!vis[i]){
			if(getf(a[i].u)!=getf(a[i].v)){
				f[getf(a[i].u)]=f[getf(a[i].v)];
				add(a[i].u,a[i].v,++tim);
			}
		}
	}
	for(int i = q;i >= 1;i--){
		if(getf(wt[i].u)!=getf(wt[i].v)&&wt[i].op==1){
			f[getf(wt[i].u)]=f[getf(wt[i].v)];
			add(wt[i].u,wt[i].v,++tim);
		}
	}
	for(int i = 1;i <= n;i++){
		if(!pos[i])dfs(i,0);
		f[i]=i;
	}int len=0;
	for(int i = 1;i <= m;i++)if(!vis[i])merge(a[i].u,a[i].v);
	for(int i = q;i >= 1;i--){
		if(wt[i].op==1)merge(wt[i].u,wt[i].v);
		else ans[++len]=(bool){getf(wt[i].u)==getf(wt[i].v)};
	}for(int i = len;i >= 1;i--)cout << (ans[i]?"TAK\n":"NIE\n");
	return 0;
}
```
