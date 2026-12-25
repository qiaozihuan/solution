# 前言
第 $500$ 道紫题，当然是要记录一下的。

这里讲两种做法，一种是比较好写的一种就是史（当然其他题解都没有提及）。
# 思路一
首先我们不难想到这是一个 2-SAT 问题，然后我们又发现对于这一棵树如果对于两个点存在祖先关系那么就很好连边了，如果儿子要选那么父亲一定要选，如果父亲不选那么儿子一定不选，所以我们目前的问题就是需要确定一个根使得其必选然后连边即可，这里因为颜色为 $1$ 的两个点中必定有一个要选入答案所以跑两遍 2-SAT 即可。
# 代码一
这种做法很好写。
```cpp
#include <bits/stdc++.h>
#include<ext/pb_ds/assoc_container.hpp>
#include<ext/pb_ds/tree_policy.hpp>
#include <ext/rope>
using namespace __gnu_pbds;
using namespace std;
#define pb push_back
#define rep(i,x,y) for(register int i=x;i<=y;i++)
#define rep1(i,x,y) for(register int i=x;i>=y;--i)
#define int long long
#define fire signed
#define il inline
template<class T> il void print(T x) {
	if(x<0) printf("-"),x=-x;
	if (x > 9) print(x / 10);
	putchar(x % 10 + '0');
}
template<class T> il void in(T &x) {
    x = 0; char ch = getchar();
    int f = 1;
    while (ch < '0' || ch > '9') {if(ch=='-') f = -1; ch = getchar(); }
    while (ch >= '0' && ch <= '9') { x = (x << 3) + (x << 1) + (ch ^ 48); ch = getchar(); }
    x *= f;
}
int T=1;
const int N=8e5+10;
vector<int>v[N],vv[N];
int mp[N],nxt[N],n,idx;
int get(int x) {
	return x+2*n;
}
int son[N],dfn[N],low[N],val[N],is[N],tot;
stack<int>s;
int cnt;
void tarjan(int x) {
	is[x]=1;
	s.push(x);
	dfn[x]=low[x]=++cnt;
	for(auto to:v[x]) {
		if(!dfn[to]) tarjan(to),low[x]=min(low[x],low[to]);
		else if(is[to]) low[x]=min(low[x],dfn[to]);
	}
	if(dfn[x]==low[x]) {
		tot++;
		int p;
		do{
			p=s.top();
			s.pop();
			val[p]=tot;
			is[p]=false;
		}while(p!=x);
	}
}
int dep[N],f[N][20];
void dfs(int x,int fa) {
	son[x]=++idx;
	v[son[x]].pb({get(x)});
	f[x][0]=fa;
	dep[x]=dep[fa]+1;
	for(auto to:vv[x]) {
		if(to==fa) continue;
		dfs(to,x);
		v[son[x]].pb(son[to]);
	}
}
void init() {
	rep(j,1,19) rep(i,1,2*n) f[i][j]=f[f[i][j-1]][j-1];
}
int lca(int x,int y) {
	if(dep[x]>dep[y]) swap(x,y);
	rep1(i,19,0) {
		if(dep[f[y][i]]>=dep[x]) y=f[y][i];
	}
	if(x==y) return x;
	rep1(i,19,0) {
		if(f[x][i]!=f[y][i]) {
			x=f[x][i];
			y=f[y][i];
		}
	}
	return f[x][0];
}
int dis(int x,int y) {
	int ff=lca(x,y);
	return dep[x]+dep[y]-2*dep[ff];
}
void dd(int x,int fa) {
	if(fa) v[x].pb(fa),v[get(fa)].pb(get(x));
	for(auto to:vv[x]) {
		if(to==fa) continue;
		dd(to,x);
	}
}
void solve() {
	in(n);
	tot=cnt=false;
	rep(i,1,8*n) v[i].clear(),dfn[i]=low[i]=false,mp[i]=false;
	rep(i,1,2*n) vv[i].clear();
	rep(i,1,2*n) rep(j,0,19) f[i][j]=false;
	idx=4*n;
	rep(i,1,2*n) {
		int x;
		in(x);
		if(mp[x]) nxt[i]=mp[x],nxt[mp[x]]=i;
		else mp[x]=i;
	}
	rep(i,1,2*n-1) {
		int x,y;
		in(x),in(y);
		vv[x].pb(y);
		vv[y].pb(x);
	}
	rep(i,1,2*n) {
		v[i].pb(get(nxt[i]));
		v[get(nxt[i])].pb(i);
		v[get(i)].pb(nxt[i]);
		v[nxt[i]].pb(get(i));
	}
	dfs(1,0);
	init();
	v[get(1)].pb(1);
	dd(1,0);
	int fl=0;
	rep(i,1,idx) if(!dfn[i]) tarjan(i);
	rep(i,1,2*n) if(val[i]==val[get(i)]) {
		fl=1;
		break;
	}
	if(fl) {
		tot=cnt=false;
		rep(i,1,8*n) v[i].clear(),dfn[i]=low[i]=false,mp[i]=false;
		rep(i,1,2*n) {
			v[i].pb(get(nxt[i]));
			v[get(nxt[i])].pb(i);
			v[get(i)].pb(nxt[i]);
			v[nxt[i]].pb(get(i));
		}
		dfs(1,0);
		init();
		v[get(nxt[1])].pb(nxt[1]);
		dd(nxt[1],0);
		rep(i,1,idx) if(!dfn[i]) tarjan(i);
		rep(i,1,2*n) {
			if(val[i]==val[get(i)]) {
				cout<<"-1\n";
				return;
			}
		}
		rep(i,1,2*n) {
			if(val[i]<val[get(i)]) cout<<i<<' ';
		}
		cout<<endl;
		return;
	}
	rep(i,1,2*n) {
		if(val[i]<val[get(i)]) cout<<i<<' ';
	}
	cout<<endl;
}
fire main() {
	in(T);
	while(T--) {
		solve();
	}
	return false;
}
```
# 思路二
这种思路是我一眼就想出来的，但是调了很久并且好像时间和空间都不如做法一，各位读者可以当作看个乐子。

我们考虑随机钦定一个根节点（我设的 $1$），然后能构建出一棵树，这里我们不需要钦定根节点必选，考虑如何连边我们假设同种颜色的两个点为 $x,y$ 然后我们发现如果选了 $x$ 那么 $y$ 的出边中除了走向 $x$ 的点都不能选了，而如果选了 $y$ 的出边中除了走向 $x$ 的点那么 $x$ 一定不能选，这里考虑分类讨论。

这里只考虑 $x$ 向 $y$ 的出边连边。

- 如果在这棵树上 $y$ 是 $x$ 的祖先，那么我们发现我们 $x$ 需要连向的点就是 $y$ 的祖先中除了父亲和走向 $y$ 的出边的所有子树以及 $y$ 的子树中除了走向 $x$ 和父亲的。
- 如果不成祖先关系直接让 $x$ 连向 $y$ 的出边中除了 $y$ 的父亲的子树，反过来也一样。

考虑如何维护一个点向一棵子树连边，直接定义建立一个虚拟节点 $son_i$ 表示一个连向所有 $i$ 的子节点的点，这个合并不难，那么唯一的难点就是如何维护第一种情况的那一条父亲及父亲的子树组成的链，依旧考虑建立虚拟节点 $g_x$ 表示 $rt\to x$ 那条链的点除了 $x$ 的那个以及路径上所有点的子树（除了包含 $x$ 的那棵），这个怎么维护呢。

也很简单考虑 $g_x$ 先由 $g_{fa_{x}}$ 来然后在考虑加入 $fa_{x}$ 的子树，注意这里不能暴力枚举因为一个点可能会作为父亲若干次，所以考虑我们每次会在让一个点连上 $1\sim num$ 中除了一个特殊点以外的所有点，那么就可以转化为一个前缀和后缀，直接前后缀优化建图即可，这样就只用跑一次 2-SAT 就行了。
# 代码二
真的就是依托答辩。
```cpp
#include <bits/stdc++.h>
#include<ext/pb_ds/assoc_container.hpp>
#include<ext/pb_ds/tree_policy.hpp>
#include <ext/rope>
using namespace __gnu_pbds;
using namespace std;
#define pb push_back
#define rep(i,x,y) for(register int i=x;i<=y;++i)
#define rep1(i,x,y) for(register int i=x;i>=y;--i)
#define fire signed
#define il inline
template<class T> il void print(T x) {
	if(x<0) printf("-"),x=-x;
	if (x > 9) print(x / 10);
	putchar(x % 10 + '0');
}
template<class T> il void in(T &x) {
    x = 0; char ch = getchar();
    int f = 1;
    while (ch < '0' || ch > '9') {if(ch=='-') f = -1; ch = getchar(); }
    while (ch >= '0' && ch <= '9') { x = (x << 3) + (x << 1) + (ch ^ 48); ch = getchar(); }
    x *= f;
}
int T=1;
const int N=2e6+10,M=2e5+10;
vector<int>v[N],vv[M];
int mp[M],nxt[M],n,idx;
int get(int x) {
	return x+2*n;
}
int son[M],dfn[N],low[N],val[N],is[N],tot;
stack<int>s;
int cnt;
void tarjan(int x) {
	is[x]=1;
	s.push(x);
	dfn[x]=low[x]=++cnt;
	for(auto to:v[x]) {
		if(!dfn[to]) tarjan(to),low[x]=min(low[x],low[to]);
		else if(is[to]) low[x]=min(low[x],dfn[to]);
	}
	if(dfn[x]==low[x]) {
		tot++;
		int p;
		do{
			p=s.top();
			s.pop();
			val[p]=tot;
			is[p]=false;
		}while(p!=x);
	}
}
int dep[M],f[M][18];
int g[M],g1[M],son1[M];
void dfs(int x,int fa) {
	son[x]=++idx;
	v[son[x]].pb({get(x)});
	f[x][0]=fa;
	son1[x]=++idx;
	v[x].pb(son1[x]);
	dep[x]=dep[fa]+1;
	for(auto to:vv[x]) {
		if(to==fa) continue;
		dfs(to,x);
		v[son[x]].pb(son[to]);
		v[son1[to]].pb(son1[x]);
	}
}
void init() {
	rep(j,1,17) rep(i,1,2*n) f[i][j]=f[f[i][j-1]][j-1];
}
int lca(int x,int y) {
	if(dep[x]>dep[y]) swap(x,y);
	rep1(i,17,0) {
		if(dep[f[y][i]]>=dep[x]) y=f[y][i];
	}
	if(x==y) return x;
	rep1(i,17,0) {
		if(f[x][i]!=f[y][i]) {
			x=f[x][i];
			y=f[y][i];
		}
	}
	return f[x][0];
}
int dis(int x,int y) {
	int ff=lca(x,y);
	return dep[x]+dep[y]-2*dep[ff];
}
int now[M];
vector<int>pr[M],pr1[M],lst1[M],lst[M];
void dfs1(int x,int fa) {
	g[x]=++idx;
	g1[x]=++idx;
	if(fa) {
		v[g[x]].pb(get(fa));
		v[g[x]].pb(g[fa]);
		v[fa].pb(g1[x]);
		v[g1[fa]].pb(g1[x]);
		int it=now[x];
		if(pr[fa][it-1]) v[g[x]].pb(pr[fa][it-1]),v[pr1[fa][it-1]].pb(g1[x]);
		if(lst[fa][it+1]) v[g[x]].pb(lst[fa][it+1]),v[lst1[fa][it+1]].pb(g1[x]);
	}
	for(auto to:vv[x]) {
		if(to==fa) continue;
		dfs1(to,x);
	}
}
void solve() {
	in(n);
	tot=cnt=false;
	rep(i,1,n) mp[i]=false;
	rep(i,1,2*n) vv[i].clear();
	rep(i,1,2*n) rep(j,0,17) f[i][j]=false;
	idx=4*n;
	rep(i,1,2*n) {
		int x;
		in(x);
		if(mp[x]) nxt[i]=mp[x],nxt[mp[x]]=i;
		else mp[x]=i;
	}
	rep(i,1,2*n-1) {
		int x,y;
		in(x),in(y);
		vv[x].pb(y);
		#define xwe cute
		vv[y].pb(x);
	}
	rep(i,1,2*n) {
		v[i].pb(get(nxt[i]));
		v[get(nxt[i])].pb(i);
		v[get(i)].pb(nxt[i]);
		v[nxt[i]].pb(get(i));
	}
	dfs(1,0);
	init();
	rep(i,1,2*n) pr[i].clear(),pr1[i].clear(),lst[i].clear(),lst1[i].clear();
	rep(i,1,2*n) {
		int len=vv[i].size();
		int ct=false;
		vector<int>vk;
		pr[i].resize(len+5);
		pr1[i].resize(len+5);
		lst[i].resize(len+5);
		lst1[i].resize(len+5);
		for(auto to:vv[i]) {
			if(to==f[i][0]) continue;
			ct++;
			now[to]=ct;
			pr[i][ct]=++idx;
			if(pr[i][ct-1])v[pr[i][ct]].pb(pr[i][ct-1]);
			v[pr[i][ct]].pb(son[to]);
			pr1[i][ct]=++idx;
			if(pr1[i][ct-1]) v[pr1[i][ct-1]].pb(pr1[i][ct]);
			v[son1[to]].pb(pr1[i][ct]);
			vk.pb(to);
		}
		reverse(vk.begin(),vk.end());
		for(auto to:vk) {
			lst[i][ct]=++idx;
			if(lst[i][ct+1]) v[lst[i][ct]].pb(lst[i][ct+1]);
			v[lst[i][ct]].pb(son[to]);
			lst1[i][ct]=++idx;
			if(lst1[i][ct+1]) v[lst1[i][ct+1]].pb(lst1[i][ct]);
			v[son1[to]].pb(lst1[i][ct]);
			ct--;
		}
	}
	dfs1(1,0);
	rep(i,1,2*n) {
		int j=nxt[i];
		if(lca(i,j)==i) {
			v[j].pb(g[i]);
			v[g1[i]].pb(get(j));
			for(auto to:vv[i]) {
				if(dis(to,j)!=dis(i,j)-1&&to!=f[i][0]) {
					v[j].pb(son[to]);
					v[son1[to]].pb(get(j));
				}
			}
		}else{
			for(auto to:vv[i]) {
				if(to!=f[i][0]) {
					v[j].pb(son[to]);
					v[son1[to]].pb(get(j));
				}
			}
		}
	}
	rep(i,1,idx) if(!dfn[i]) tarjan(i);
	rep(i,1,idx) dfn[i]=false,v[i].clear();
	rep(i,1,2*n) if(val[i]==val[get(i)]) {
		puts("-1");
		return;
	}
	rep(i,1,2*n) {
		if(val[i]<val[get(i)]) printf("%d ",i);
	}
	puts(""); 
}
fire main() {
	in(T);
	while(T--) {
		solve();
	}
	return false;
}
```
行稳致远。
