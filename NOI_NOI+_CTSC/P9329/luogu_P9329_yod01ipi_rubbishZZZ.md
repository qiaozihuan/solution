## Two Currencies

#### 题意：

- 有一个王国，道路形成了一棵树，这些道路上有一些检查站。第 $i$ 个检查站位于第 $p_i$ 条边，通过它需要花费 $1$ 枚金币或 $c_i$ 枚银币。有 $Q$ 次询问，有个人想从 $u$ 走到 $v$，他有 $x$ 枚金币和 $y$ 枚银币，求这个人走到 $v$ 后最多剩几枚金币或报告不存在。



#### 解法：

- 我们将路径上的所有检查站的 $c$ 拿出来并排序，那么我们一定是优先选 $c$ 最小的并用银币通过，如果银币不够了再使用金币。因此是选出排序后 $c$ 尽可能长的前缀满足前缀和 $\leq y$，那么至少需要花费 $x-后缀长度$ 的金币。

  维护这个东西，可以离散化后使用主席树，那么选前缀这个过程就是一个主席树上二分，时间复杂度 $O(n\log n)$。

  上述做法时空复杂度均为 $O(n\log n)$，事实上我们可以通过整体二分得到时间复杂度 $O(n\log n)$，空间复杂度 $O(n)$ 的做法。具体的，我们在整体二分过程中，只保留需要的节点，通过单调栈线性建立虚树，然后使用前缀和即可完成判断。



#### 代码：

```cpp
#include <bits/stdc++.h>
#define pii pair<int, int>
#define fi first
#define se second
#define MP make_pair
#define ep emplace
#define eb emplace_back
#define int long long
#define rep(i, j, k) for (int i = (j); i <= (k); i++)
#define per(i, j, k) for (int i = (j); i >= (k); i--)
typedef double db;
typedef long double ldb;
typedef long long ll;
//typedef __int128 lll;
typedef unsigned long long ull;
typedef unsigned int ui;
using namespace std;
bool Mbe;

//char buf[1<<20],*p1,*p2;
//#define getchar() (p1 == p2 && (p2 = (p1 = buf) + fread(buf,1,1<<20,stdin), p1 == p2) ? 0 : *p1++)
int read() {
	int s = 0, f = 1;
	char c = getchar();
	while (c < '0' || c > '9') f ^= (c == '-'), c = getchar();
	while (c >= '0' && c <= '9') s = s * 10 + c - '0', c = getchar();
	return f ? s : -s;
}
template<typename T>void chkmax(T&x,const T&y){if(x<y)x=y;}
template<typename T>void chkmin(T&x,const T&y){if(x>y)x=y;}

const int N=100005;
int n,m,Q,dep[N],fa[N][20],lsh[N],top,rt[N];
pii edg[N];
vector<int>add[N],e[N];
void dfs(int u,int fat){
	dep[u]=dep[fat]+1,fa[u][0]=fat;
	rep(i,1,16)fa[u][i]=fa[fa[u][i-1]][i-1];
	for(int v:e[u])if(v^fat)dfs(v,u);
}
struct SGT{
	int sum[N<<6],sz[N<<6],ls[N<<6],rs[N<<6],tot;
	void pushup(int u){sum[u]=sum[ls[u]]+sum[rs[u]],sz[u]=sz[ls[u]]+sz[rs[u]];}
	void upd(int l,int r,int p,int&u,int v){
		u=++tot;ls[u]=ls[v],sz[u]=sz[v],rs[u]=rs[v],sum[u]=sum[v];
		if(l==r)return sum[u]+=lsh[p],sz[u]++,void();
		int mid=(l+r)>>1;
		if(mid>=p)upd(l,mid,p,ls[u],ls[v]);
		else upd(mid+1,r,p,rs[u],rs[v]);
		pushup(u);
	}
	int query(int l,int r,int k,int a,int b,int c,int d){
		if(l==r){
			if(k/lsh[l]>sz[a]+sz[b]-sz[c]-sz[d])return 0;
			return sz[a]+sz[b]-sz[c]-sz[d]-k/lsh[l];
		}
		int mid=(l+r)>>1;
		int tmp=sum[ls[a]]+sum[ls[b]]-sum[ls[c]]-sum[ls[d]];
		if(tmp<=k)return query(mid+1,r,k-tmp,rs[a],rs[b],rs[c],rs[d]);
		return sz[rs[a]]+sz[rs[b]]-sz[rs[c]]-sz[rs[d]]+query(l,mid,k,ls[a],ls[b],ls[c],ls[d]);
	}
}sgt;
void dfs2(int u,int fat){
	rt[u]=rt[fat];
	for(int x:add[u])sgt.upd(1,top,lower_bound(lsh+1,lsh+top+1,x)-lsh,rt[u],rt[u]);
	for(int v:e[u])if(v^fat)dfs2(v,u);
}
int LCA(int u,int v){
	if(dep[u]<dep[v])swap(u,v);
	per(i,16,0)if(dep[fa[u][i]]>=dep[v])u=fa[u][i];
	if(u==v)return u;
	per(i,16,0)if(fa[u][i]^fa[v][i])u=fa[u][i],v=fa[v][i];
	return fa[u][0];
}

bool Med;
signed main() {
//	fprintf(stderr,"%.3LfMb\n",(&Mbe-&Med)/1024./1024.);
	n=read(),m=read(),Q=read();
	rep(i,1,n-1){
		int u=read(),v=read();
		e[u].eb(v),e[v].eb(u);
		edg[i]=MP(u,v);
	}
	dfs(1,0);
	rep(i,1,m){
		int x=read(),u=edg[x].fi,v=edg[x].se,c=read();
		if(dep[u]<dep[v])swap(u,v);
		add[u].eb(c),lsh[++top]=c;
	}
	sort(lsh+1,lsh+top+1);
	top=unique(lsh+1,lsh+top+1)-lsh-1;
	dfs2(1,0);
	rep(i,1,Q){
		int u=read(),v=read(),x=read(),y=read(),lca=LCA(u,v);
		int k=sgt.query(1,top,y,rt[u],rt[v],rt[lca],rt[lca]);
		if(k>x)printf("-1\n");
		else printf("%lld\n",x-k);
	}
	return 0;
}
```
