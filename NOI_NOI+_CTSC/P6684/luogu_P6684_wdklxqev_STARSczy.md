这道题询问有没有奇环，其实就是询问是否**不是二分图**，而当一张图是二分图，它的子图一定也是二分图，所以其具有单调性。我们可以使用双指针求对于每个左端点可对应的最大右端点。

涉及删边，我们可以使用 lct 维护路径长度（求边的长度以求奇偶性）和路径上加入时间最小的边。即若边的两端不连通，则直接加边即可，否则判断这条边的两端距离的奇偶性，如果这是奇数，代表这是一个奇环，所以本次右端点扩展到此为止，否则将两端路径上加入时间最小的边删去，加入这条边（避免环的情况）。

这道题的做法楼上楼下都说得比较清楚了，所以我再说一下细节问题：
- 由于题目是求 $1$ 到 $l_i-1$ 和 $r_i+1$ 到 $n$，所以我们可以把边数组再复制一遍，求的区间就变成了 $r_i+1$ 到 $l_i-1+m$ 了。
- 发现 lct 不好维护边权问题，所以对于一条边，我们可以新开一个节点，使其连向边的两端，点权即为边权。
- 因为不是每个节点都要有边权，所以不是新开的点加入时间赋为无穷大。删边时注意删的时两条边。$0$ 号节点也要处理一下。
- 路径长度是包含新点的，处理时要记得。

```cpp
#include<bits/stdc++.h>
#include<ext/pb_ds/assoc_container.hpp>
#include<ext/pb_ds/tree_policy.hpp>
#include<ext/rope>
#define rep(i,l,r) for(int i=(l),i##end=(r);i<=i##end;++i)
#define per(i,r,l) for(int i=(r),i##end=(l);i>=i##end;--i)
// #define int long long
#define double long double
#define pii pair<int,int>
#define fi first
#define se second
#define pb push_back
#define rbtree(way) tree<way,null_type,less<way>,rb_tree_tag,tree_order_statistics_node_update>
using namespace std;
using namespace __gnu_cxx;
using namespace __gnu_pbds;
const int maxn=1e6+10,maxm=1e6+10,mod=998244353,inf=1e9;
inline int ksm(int x,int k,int mod=mod){
	int ans=1;
	for(;k;k>>=1,x=x*x%mod) if(k&1) ans=ans*x%mod;
	return ans;
}

int n,m,q,u[maxn],v[maxn],rq[maxn];
int ett,tmp,sz[maxn],fa[maxn],c[maxn][2],st[maxn],tg[maxn],vl[maxn],s[maxn];
#define lc c[x][0]
#define rc c[x][1]
inline int nroot(int x){return c[fa[x]][0]==x||c[fa[x]][1]==x;}
inline void pushr(int x){swap(c[x][0],c[x][1]),tg[x]^=1;}
inline void pushup(int x){s[x]=min(min(s[lc],s[rc]),vl[x]),sz[x]=sz[lc]+sz[rc]+1;}
inline void pushdown(int x){tg[x]?lc?pushr(lc),0:0,rc?pushr(rc),0:0,tg[x]=0:0;}
inline void rotate(int x){
	int y=fa[x],z=fa[y],k=c[y][1]==x,w=c[x][!k];
	nroot(y)?c[z][c[z][1]==y]=x:0,c[x][!k]=y,c[y][k]=w,w?fa[w]=y:0,fa[y]=x,fa[x]=z,pushup(y);
}
inline void splay(int x){
	int y=x,z=0;
	for(st[++z]=y;nroot(y);st[++z]=y=fa[y]);
	for(;z;pushdown(st[z]),z--);
	for(;nroot(x);rotate(x)){
		y=fa[x],z=fa[y];
		if(nroot(y)) rotate((c[y][0]==x)^(c[z][0]==y)?x:y);
	}
	pushup(x);
}
inline void access(int x){for(int y=0;x;splay(x),rc=y,pushup(x),x=fa[y=x]);}
inline int findroot(int x){
	for(access(x),splay(x);lc;pushdown(x),x=lc);
	return splay(x),pushup(x),x;
}
inline void makeroot(int x){access(x),splay(x),pushup(x),pushr(x);}
inline void cut(int x,int y){
	makeroot(x);
	if(findroot(y)==x&&fa[y]==x&&!c[y][0]) fa[y]=c[x][1]=0,pushup(x);
}
inline void query(int x,int y){makeroot(x),access(y),splay(y),pushup(y);}
inline void link(int x,int y){makeroot(x),findroot(y)!=x?fa[x]=y:0;}

signed main(){
	ios::sync_with_stdio(0),cin.tie(0),cout.tie(0);
	cin>>n>>m>>q,ett=n,s[0]=2*m+n+1;
	rep(i,1,m) cin>>u[i]>>v[i],u[m+i]=u[i],v[m+i]=v[i];
	rep(i,1,n+2*m) sz[i]=1,vl[i]=s[i]=2*m+n+1;
	rep(i,1,m<<=1){
		for(rq[i]=rq[i-1];rq[i]<m;++ett,vl[ett]=s[ett]=rq[i],link(u[rq[i]],ett),link(v[rq[i]],ett))
			if(findroot(u[rq[i]+1])!=findroot(v[rq[i]+1])) ++rq[i];
			else if(query(u[rq[i]+1],v[rq[i]+1]),sz[v[rq[i]+1]]&2) ++rq[i],
				tmp=s[v[rq[i]]],cut(u[tmp],n+tmp),cut(n+tmp,v[tmp]);
			else break;
		cut(u[i],n+i),cut(n+i,v[i]);
		// rep(i,1,n) cerr<<fa[i]<<" ";cerr<<"\n";
		// rep(j,1,n) cerr<<findroot(j)<<" ";cerr<<"\n";
	}
	// rep(i,1,m) cerr<<rq[i]<<" ";cerr<<"\n";
	rep(i,1,q){
		int l,r;
		cin>>r>>l,++l,r+=m/2-1,cout<<(r>rq[l]?"YES\n":"NO\n");
	}
	return 0;
}
```
