题意即需要我们在多次修改边权的情况下动态维护树的直径。

和 [P2056 捉迷藏](https://www.luogu.com.cn/problem/P2056) 类似。我们考虑利用直径的性质通过线段树来维护直径的变化。区别在于边权不是 $1/0$。套路地，计算两点间的权值我们可以用 $d_u+d_v-2 \times d_{lca(u,v)}$ 得到。当某个边的权值改变时，他所在子树的所有节点的 $d$ 都会改变。对于修改子树，我们可以通过 $dfn$ 序变化为区间修改。笔者使用的是树状数组来差分改变区间，因为会便于查询。接下来考虑变化影起的直径变化。首先子树中的直径端点不会改变，只有子树与其他区间合并的直径会有变化。所以使子树与其他区间修改后向上合并即可。递归一遍即可实现。

复杂度略微偏大，可以考虑用 **欧拉序 + RMQ** 求 LCA 优化效率。

```cpp
#include<bits/stdc++.h>
using namespace std;
using ll=long long;
const int N=1e5+10,M=N<<1;
int n,Q;
int e[M],ne[M],h[N],dep[N],sz[N],idx;
ll w[M],d[N],W,last;
int f[M][20],p[N],c[N],q[N],cnt,ts;
int calc(int x,int y){return dep[x]<dep[y]?x:y;}
void add(int a,int b,ll c) {
	e[++idx]=b,ne[idx]=h[a],w[idx]=c,h[a]=idx;
}
void dfs(int u,int fa) {
	q[++ts]=u;c[u]=ts;sz[u]=1;
	f[++cnt][0]=u,p[u]=cnt,dep[u]=dep[fa]+1;
	for(int i=h[u];i;i=ne[i]) {
		int j=e[i];
		if(j==fa)  continue;
		d[j]=d[u]+w[i];dfs(j,u);
		f[++cnt][0]=u;sz[u]+=sz[j];
	}
}
void RMQ() {
	for(int k=1;k<=20;k++)
		for(int i=1;i+(1<<k)-1<=cnt;i++)
			f[i][k]=calc(f[i][k-1],f[i+(1<<(k-1))][k-1]);
}
ll dist(int a,int b){
	int l=p[a],r=p[b];
	if(l>r)  swap(l,r);
	int k=log2(r-l+1);
	int anc=calc(f[l][k],f[r-(1<<k)+1][k]);
	return T.query(c[a])+T.query(c[b])-2*T.query(c[anc]);
}
struct BIT {
	ll tr[N];
	void update(int x,ll w) {
		for(;x<=n+1;x+=x&-x)  tr[x]+=w;
	}
	ll query(int x) {
		ll res=0;
		for(;x;x-=x&-x)  res+=tr[x];
		return res;
	}
}T;
struct SGT{
	#define ls u<<1
	#define rs u<<1|1
	struct sgt{
		int a,b;ll w,maxw;
	}tr[N<<2];
	void pushup(int u) {
		if(tr[rs].maxw<tr[ls].maxw)  tr[u].maxw=tr[ls].maxw,tr[u].a=tr[ls].a,tr[u].b=tr[ls].b;
		else  tr[u].maxw=tr[rs].maxw,tr[u].a=tr[rs].a,tr[u].b=tr[rs].b;
		int x1=tr[ls].a,x2=tr[ls].b,x3=tr[rs].a,x4=tr[rs].b;
		if(tr[u].maxw<dist(x1,x3))  tr[u].maxw=dist(x1,x3),tr[u].a=x1,tr[u].b=x3;
		if(tr[u].maxw<dist(x1,x4))  tr[u].maxw=dist(x1,x4),tr[u].a=x1,tr[u].b=x4;
		if(tr[u].maxw<dist(x2,x3))  tr[u].maxw=dist(x2,x3),tr[u].a=x2,tr[u].b=x3;
		if(tr[u].maxw<dist(x2,x4))  tr[u].maxw=dist(x2,x4),tr[u].a=x2,tr[u].b=x4;
	}
	void build(int u,int l,int r) {
		if(l==r)  tr[u].a=tr[u].b=q[l],tr[u].w=T.query(c[q[l]]),tr[u].maxw=0;	
		else {
			int mid=l+r>>1;
			build(ls,l,mid);build(rs,mid+1,r);
			pushup(u);
		}	
	}
	void modify(int u,int l,int r,int ql,int qr) {
		if(l>=ql&&r<=qr)  return;
		int mid=l+r>>1;
		if(ql<=mid)  modify(ls,l,mid,ql,qr);
		if(qr>mid) modify(rs,mid+1,r,ql,qr);
		pushup(u);
	}
}S;

int main() {
	scanf("%d%d%lld",&n,&Q,&W);
	for(int i=1;i<n;i++) {
		int a,b;ll c;
		scanf("%d%d%lld",&a,&b,&c);
		add(a,b,c),add(b,a,c);
	}
	dfs(1,0);RMQ();
	for(int i=1;i<=n;i++)  T.update(i,d[q[i]]-d[q[i-1]]);
	S.build(1,1,n);
	while(Q--) {
		int d;ll x;scanf("%d%lld",&d,&x);
		d=(d+last)%(n-1)+1;x=(x+last)%W;
		int num=d*2-1,pp=dep[e[num]]>dep[e[num+1]]?e[num]:e[num+1];
		ll dt=x-w[num];
		T.update(c[pp],dt);
		T.update(c[pp]+sz[pp],-dt);
		w[num]=w[num+1]=x;
		S.modify(1,1,n,c[pp],c[pp]+sz[pp]-1);
		printf("%lld\n",last=S.tr[1].maxw);
	}
	return 0;
}
```
