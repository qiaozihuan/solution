jsy 老师在 SN 省集 Day 4 讲了这个题，正反两面都很有意思啊。

本文参考了 jsy 老师的讲课内容和题解区的 $3$ 篇题解，好像确实有一点概括？所以写一篇文章。

首先这个每条边都是连续的定义，就是告诉我们距离是连续的，进而有限段距离的加和也必然是连续的，所以我们只需求“从 $m$ 个联通块 $S_i$ 中各选择一个点，顺次连接的距离”的最大值和最小值。

先说最大值，有一个很简单的做法。首先把每个点集看作一层，设 $dp_i(u)$ 为顺次连接前 $i$ 层，停留在 $u$ 的最大距离。显然：
$$
dp_{i+1}(v)=\max_u(dp_i(u)+\text{dis}(u,v))
$$

其实此时已经可以做了，把 $S_{i-1}\cup S_i$ 的点拉出来建一颗虚树，然后跑多源 dijkstra（或换根 dp），就可以得到这一层的 dp 值。

但是还有一个更聪明的办法，考虑为每个点建立一个虚点，令 $w(u,u')=dp_{i}(u)$，则右式可以表示为 $\max_u \text{dis}(u',v)$，又因为 dp 值表示距离必定非负，所以右式就是到 $v$ 最远的点距 $v$ 的距离，由经典结论知 **到某点最远的点必定为直径的两端点之一**。

因此我们求出 $S_i$ 这颗虚树的任意一条直径，然后只用直径的两端点去暴力更新下一层的 dp 值就是对的了，这个做法巨好写。

对于最小值，考虑贪心，考虑能不动就不动，也就是做虚树取交，若前 $l$ 颗虚树有交则停在交点 $x$，然后向后每次迁移到集合中到 $x$ 最近的点。这个贪心正确的原因是调整法，把现在动换成不得不动的时候动必定不劣。

对于虚树取交，可以利用 `dfn` 把虚树表示为若干个链的不交并，维护区间取交即可。两坨一堆区间不交并的交可以双指针写。

若无交则需要求最短距离，累加到答案后留下后树端点，这里因为 **两颗虚树都是联通块**，所以两端点是唯一的，注意若没有此限制则不行，一种简单的反例是无权菊花的两个不交叶子集合。

如果无交，则我们需要求这两颗虚树的最短距离，因为事实上这两颗树都是满的，所以考虑分类讨论。下文两端点指最短路径的两端点。

定义联通块的根为联通块深度最浅的结点。若两个根没有祖孙关系，则两根即为两端点。这是因为其他结点向外连的路径必定经过根。

否则若两个根有祖孙关系，则两端点必定是子虚树的根和父虚树上的某个点（同理），一种好写的方式是我们把子虚树的根和父虚树扔一起建虚树，然后取子虚树的根在新虚树中的父亲作为另一个端点。

不知道为什么我的 $O(n\log n)\sim O(1)$ LCA 跑得没有树剖的 $O(n)\sim O(\log n)$ LCA 快，甚至 [没有过这个题](https://www.luogu.com.cn/record/284061814)，可能树剖常数真确实小吧，所以下面的代码是树剖实现 LCA 的。

因为我的写法比较笨蛋，所以即使换用 $O(1)$ LCA 复杂度可能也是 $O(n\log^2n)$ 的，原因把虚树拆成区间后排了个序，而且 `reserve()` 中可能使用 $O(n\log n)$ 个点建了一颗虚树。好在可读性还可以，所以挂下面了。
:::info[Code]
```cpp
#include<bits/stdc++.h>
using namespace std;
#define debug(...) fprintf(stderr,__VA_ARGS__)
struct FSI{
	template<typename T>
	FSI& operator >> (T&res){
		res=0;T f=1;char ch=getchar();
		while(!isdigit(ch)){if(ch=='-') f=-1;ch=getchar();}
		while(isdigit(ch)){res=(res*10)+(ch-48);ch=getchar();}
		res*=f;
		return *this;
	}
} scan;
typedef __int128 ll;
const int N=5e5+5;
int n,m;
struct node{
	int to,nxt;
	ll w;
} edge[N<<1];
int head[N],tot;
inline void add(int u,int v,ll w){
	edge[++tot]={v,head[u],w};
	head[u]=tot;
}
vector<int> S[N];
int fa[N],dep[N];
int dfn[N],sz[N],son[N],top[N],rnk[N],timestamp;
ll dis[N];
void dfs(int u,int fa){
	::fa[u]=fa,dep[u]=dep[fa]+1;
	sz[u]=1,son[u]=0;
	for(int i=head[u];i;i=edge[i].nxt){
		int v=edge[i].to;
		if(v==fa) continue;
		dis[v]=dis[u]+edge[i].w;
		dfs(v,u),sz[u]+=sz[v];
		if(sz[v]>sz[son[u]]) son[u]=v;
	}
}
int lca(int u,int v){
	while(top[u]!=top[v]){
		if(dep[top[u]]>dep[top[v]]) u=fa[top[u]];
		else v=fa[top[v]];
	}
	return dep[u]<dep[v]?u:v;
}
void xfs(int u,int tt){
	top[u]=tt;
	dfn[u]=++timestamp,rnk[timestamp]=u;
	if(son[u]) xfs(son[u],tt);
	for(int i=head[u];i;i=edge[i].nxt){
		int v=edge[i].to;
		if(v==fa[u]||v==son[u]) continue;
		xfs(v,v);
	}
}
const ll inf=0x3f3f3f3f3f3f3f3f;
ll getdis(int u,int v){
	if(u==-1||v==-1) return -inf;
	int p=lca(u,v);
	return dis[u]+dis[v]-2*dis[p];
}
namespace solve_mx{
	typedef pair<int,int> pii;
	ll dp[N];
	vector<int> G[N];
	ll mxd[N];
	int far[N];
	ll dis(int u,int v){
		if(dep[u]>dep[v]) swap(u,v);
		return ::dis[v]-::dis[u];
	}
	int dfs(int u,int fa){
		mxd[u]=dp[u],far[u]=u;
		for(int v:G[u]){
			if(v==fa) continue;
			dfs(v,u);
			if(mxd[v]+dis(u,v)>mxd[u]){
				mxd[u]=mxd[v]+dis(u,v);
				far[u]=far[v];
			}
		}
		return far[u];
	}
	ll ans,x,y;
	pii upd(int i,int a,int b){
		vector<int> vec;
//		构建虚树
		for(int t:S[i]) vec.emplace_back(dfn[t]);
		sort(vec.begin(),vec.end());
		vec.erase(unique(vec.begin(),vec.end()),vec.end());
		vector<int> tmp;
		for(int j=0;j+1<vec.size();j++){
			tmp.emplace_back(dfn[lca(rnk[vec[j]],rnk[vec[j+1]])]);
		}
		for(int t:tmp) vec.emplace_back(t);
		sort(vec.begin(),vec.end());
		vec.erase(unique(vec.begin(),vec.end()),vec.end());
		int rt=rnk[vec[0]];
		for(int i=1;i<vec.size();i++){
			int u=rnk[vec[i]],v=lca(rnk[vec[i-1]],rnk[vec[i]]);
			G[u].emplace_back(v),G[v].emplace_back(u);
		}
//		更新 dp 值
		if(a) for(int i:vec){
			int u=rnk[i];
			dp[u]=max(dp[u],max(x+getdis(a,u),y+getdis(b,u)));
		}
//		求新的直径
		int A=dfs(rt,0);
		int B=dfs(A,0);
		pii res={A,B};
		x=dp[A],y=dp[B],ans=0;
		for(int u:vec){
			G[rnk[u]].clear(),ans=max(ans,dp[rnk[u]]);
			dp[rnk[u]]=0;
		}
		return res;
	}
	ll solve(){
		pii lst={0,0};
		for(int i=1;i<=m;i++){
			lst=upd(i,lst.first,lst.second);
		}
		return ans;
	}
}
typedef pair<int,int> pii;
vector<pii> T[N];
namespace solve_mn{
	vector<pii> cur,tmp;
	ll res=0;
	vector<int> G[N];
	int fa[N];
	void dfs(int u,int fa){
		solve_mn::fa[u]=fa;
		for(int v:G[u]) dfs(v,u);
	}
	void reserve(){
//		找到 cur 和 T[1] 的最短距离, 并把 T[1] 的对应端点保留在 cur 中.
//		先找到 cur 和 T[1] 的根，也就是其中深度最小的点(必然也是 dfn 最小的点)
		int u=rnk[cur[0].first];
		int v=rnk[T[1][0].first];
		int p=lca(u,v);
		if(p!=u&&p!=v){
			res+=getdis(u,v);
			cur.clear(),cur.emplace_back(dfn[v],dfn[v]);
			return;
		}
		bool rev=p==u;
		if(rev) swap(cur,T[1]),swap(u,v);
		vector<int> vec,f;
		for(pii t:T[1]){
			vec.emplace_back(t.first),vec.emplace_back(t.second);
			f.emplace_back(t.first),f.emplace_back(t.second);
		}
		f.emplace_back(dfn[u]);
		vec.emplace_back(dfn[u]);
		sort(f.begin(),f.end());
		for(int i=0;i+1<f.size();i++) vec.emplace_back(dfn[lca(rnk[f[i]],rnk[f[i+1]])]);
		sort(vec.begin(),vec.end());
		vec.erase(unique(vec.begin(),vec.end()),vec.end());
		for(int i=1;i<vec.size();i++){
			int u=rnk[vec[i]],v=lca(rnk[vec[i-1]],rnk[vec[i]]);
			G[v].emplace_back(u);
		}
		dfs(v,0);
		res+=getdis(u,fa[u]),cur.clear();
		if(rev) cur.emplace_back(dfn[u],dfn[u]);
		else cur.emplace_back(dfn[fa[u]],dfn[fa[u]]);
		for(int t:vec){
			G[rnk[t]].clear();
		}
	}
	ll solve(){
		res=0,cur.swap(T[1]);
		for(int i=2;i<=m;i++){
			int p=0,q=0;
			while(p<cur.size()&&q<T[i].size()){
				int L=max(cur[p].first,T[i][q].first);
    			int R=min(cur[p].second,T[i][q].second);
				if(L<=R) tmp.emplace_back(L,R);
				if(cur[p].second<T[i][q].second) p++;
				else q++;
			}
			if(!tmp.empty()) cur.swap(tmp),tmp.clear();
			else {
				T[i].swap(T[1]);
				reserve();
			}
		}
		return res;
	}
}
void addseg(vector<pii> &vec,int u,int v){
	while(top[u]!=top[v]){
		if(dep[top[u]]>dep[top[v]]) vec.emplace_back(dfn[top[u]],dfn[u]),u=fa[top[u]];
		else vec.emplace_back(dfn[top[v]],dfn[v]),v=fa[top[v]];
	}
	vec.emplace_back(min(dfn[u],dfn[v]),max(dfn[u],dfn[v]));
}
void write(ll x){
	if(x<0) putchar('-'),x=-x;
	if(x>=10) write(x/10);
	putchar(x%10+'0');
}
int main(){
	scan>>n;
	for(int i=1;i<n;i++){
		int u,v,w;
		scan>>u>>v>>w;
		add(u,v,w),add(v,u,w);
	}
	dfs(1,0),xfs(1,1);
	debug("SUCCESS\n");
	scan>>m;
	for(int i=1,x;i<=m;i++){
		int k;
		scan>>k;
		for(int j=1;j<=k;j++){
			scan>>x;
			S[i].emplace_back(x);
		}
		sort(S[i].begin(),S[i].end(),[](const int &x,const int &y){
			return dfn[x]<dfn[y];
		});
	}
	ll mx=solve_mx::solve();
	debug("mx = %lld\n",mx);
	for(int i=1;i<=m;i++){
		for(int j=0;j+1<S[i].size();j++){
			addseg(T[i],S[i][j],S[i][j+1]);
		}
		if(S[i].size()==1) addseg(T[i],S[i].back(),S[i].back());
		sort(T[i].begin(),T[i].end());
		T[i].erase(unique(T[i].begin(),T[i].end()),T[i].end());
	}
	ll mn=solve_mn::solve();
	debug("mn = %lld\n",mn);
	write(mx-mn+1),putchar('\n');
	return 0;
}
:::
