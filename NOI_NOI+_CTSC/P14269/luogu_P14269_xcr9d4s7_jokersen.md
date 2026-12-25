不好贪心或 DP 做，考虑图论建模。

对于点 $i$，若它可以激活点 $j$，则连边 $i\to j$。

显然一个 SCC 内只需要激活一个点，因此可以缩点。

放到 DAG 上考虑，显然最优方案是激活所有入度为 $0$ 的点。

直接建图边数是 $\mathcal O(n^2)$ 的，考虑优化建图。

树上邻域的常见刻画方式是 Top Tree，但是我不会。

看眼题解，大家用的是点分治。

考虑下点分治，发现按和分治中心的距离将要处理的所有点排序，这样每次可以连边的一定是一个前缀。

看起来很有道理的样子，上个前缀优化建图，边数是 $\mathcal O(n\log n)$ 的。

但是分治中心的同一子树内的点之间的距离会算错，会少连一些点。

又但是同一子树到后面会分治下去计算，一定会连出正确的边，而少连一些点不会影响答案。

于是做完了，感觉很难写。

翻到了大半年前没调出来的代码，用最近了解的 `basic_string` 科技换掉 `vector` 存图就过了。

好像比现在码风可读的说。

```cpp
#include<bits/stdc++.h>
#define N 300005
#define LOG 20
using ll=long long;
using namespace std;
bitset<N>vis;
int n,m,rt,Min=INT_MAX,a[N],siz[N];
struct xs{int x,w;};vector<xs>s[N];
struct node{
	int x;ll w;
	bool operator<(const node t)const{
		return w<t.w;
	}
};vector<node>tmp;
namespace SCC{
	queue<int>q;
	int n,tot,tmp[N*LOG];
	bitset<N*LOG>vis,del;
	vector<pair<int,int>>ed;
	basic_string<int>s[N*LOG],dfn;
	void add(int u,int v){
		ed.push_back({u,v}),s[u]+=v;
		n=max({n,u,v}),tmp[v]++;
	}
	void dfs(int x){
		if(del[x]) return;
		vis[x]=true;
		for(auto p:s[x])
			if(!vis[p]) dfs(p);
		dfn+=x;
	}
	void dfs(int x,int id){
		if(del[x]) return;
		tmp[x]=id;for(auto p:s[x])
			if(!tmp[p]) dfs(p,id);
	}
	int solve(){
		int res=0;for(int i=::n+1;i<=n;i++)
			if(!tmp[i]) q.push(i),del[i]=true;
		while(!q.empty()){
			int x=q.front();q.pop();
			for(auto p:s[x]) if(!--tmp[p])
				q.push(p),del[p]=true;
		}memset(tmp,0,sizeof tmp);
		for(int i=1;i<=n;i++) if(!vis[i]) dfs(i);
		for(int i=1;i<=n;i++) s[i].clear(),basic_string<int>().swap(s[i]);
		for(auto [u,v]:ed) if(!del[u]&&!del[v]) s[v]+=u;
		for(int i=dfn.size()-1;~i;i--) if(!tmp[dfn[i]]) dfs(dfn[i],++tot);
		vis.reset();for(auto [u,v]:ed)
			if(!del[u]&&!del[v]&&tmp[u]^tmp[v]) vis[tmp[v]]=true;
		for(int i=1;i<=tot;i++) res+=!vis[i];
		return res;
	}
}
using SCC::add;
void Find(int x,int fa,int tot){
	int mx=0;siz[x]=1;
	for(auto p:s[x])
		if(p.x^fa&&!vis[p.x])
			Find(p.x,x,tot),
			siz[x]+=siz[p.x],
			mx=max(mx,siz[p.x]);
	mx=max(mx,tot-siz[x]);
	if(mx<Min) Min=mx,rt=x;
}
void dfs(int x,int fa,ll d){tmp.push_back({x,d});
	for(auto p:s[x]) if(p.x^fa&&!vis[p.x]) dfs(p.x,x,d+p.w);}
void addedge(int x,int fa,ll d){
	auto p=upper_bound(tmp.begin(),tmp.end(),node{0,a[x]-d});
	if(p!=tmp.begin()) add(x,m+p-tmp.begin());
	for(auto p:s[x]) if(p.x^fa&&!vis[p.x]) addedge(p.x,x,d+p.w);
}
void solve(int x){
	vis[x]=true,tmp.clear();
	for(auto p:s[x]) if(!vis[p.x]) 
		dfs(p.x,x,p.w);
	tmp.push_back({x,0});
	sort(tmp.begin(),tmp.end());
	auto p=upper_bound(tmp.begin(),tmp.end(),node{0,a[x]});
	if(p!=tmp.begin()) add(x,m+p-tmp.begin());
	for(int i=0;i<tmp.size();i++) add(m+i+1,tmp[i].x);
	for(int i=1;i<tmp.size();i++) add(m+i+1,m+i);
	for(auto p:s[x]) if(!vis[p.x])
		addedge(p.x,x,p.w);m+=tmp.size();
	for(auto p:s[x])
		if(!vis[p.x]){
			Min=INT_MAX;
			Find(p.x,x,siz[p.x]);
			Find(rt,0,siz[p.x]);
			solve(rt);
		}
}
int main(){
	scanf("%d",&n),m=n;
	for(int i=1;i<=n;i++) scanf("%d",a+i);
	for(int i=1,u,v,w;i<n;i++)
		scanf("%d%d%d",&u,&v,&w),
		s[u].push_back({v,w}),
		s[v].push_back({u,w});
	Find(1,0,n),Find(rt,0,n),solve(rt);
	printf("%d",SCC::solve());
	return 0;
}
```
