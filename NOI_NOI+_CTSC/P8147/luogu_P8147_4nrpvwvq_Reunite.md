好题。

## 一
---

多模匹配，套路地考虑 ACAM，建出 fail 树，把每个串的权值挂在结尾处对应的点上。在 ACAM 上跑文本串，记经过的点序列编号为 $c_{i}$，由 ACAM 性质可得，一个模式串被匹配的次数，等于所有 $c_i$ 在 fail 树上到根的链覆盖次数。想必这是大家都知道的。

直接算是有些困难的，正难则反，考虑直接二分答案，接下来考虑如何判断是否合法即可。假如现在只有一次询问。

比较简单的思路是，我们在 fail 树上打标记，然后每次二分后，求一遍子树的标记和，那么若子树标记数乘上结尾处权值大于二分的 $midans$，则计数器加一，二分判断条件是如果计数器大于 $k$，则显然限制还不够紧，可以上调，反之亦然。

接下来考虑如果询问次数很多为什么就寄了，因为每次都得扫一遍整个 fail 树，复杂度上天。但是发现 $\sum|s|$ 是较小的，也就是说，整个 fail 树上会有大块大块的拥有相同子树标记数的点，而变化的点也只有 $\sum|s|$ 这么多，标记为零的点也不可能在对应点的到根的链上。

这不是很虚树么，想到虚树就简单了。具体地，对于每一个文本串在 ACAM 上跑一遍，把所有节点在 fail 树上建立一棵虚树。外层二分答案，先扫一遍虚树，算出虚树上每一条父子边的标记数，然后就可以根据二分出来的答案计算出至少需要的权值 $x$，问题转化为快速求出一条原树上祖孙链中权值大于等于某个值的标记数量（这个标记是指模式串挂在结尾处的权值）。

然后你发现这玩意是静态的，所以直接上可持久化线段树就好了，每个点从父节点继承一下，然后把自己的贡献加上。询问也是非常朴素的。

## 二
---
于是这题就解决了，复杂度主要是 $O(|S|\log_2|V|\log_2|S|)$。稍微注意一下常数吧，不过我最大的点也只跑了 $150$ms，应该不是很卡常。

话说回来这题其实是可以做到动态修改的串的权值的，只需要把静态的可持久化线段树换成 KDT 做动态三维数点即可，不过复杂度会变成 $O(|S|^{\frac{5}{3}}\log_2|S|)$，当然应该有更好的实现，不过我比较容易想出来的就是这个了。

之前觉得直接暴力算每一条父子边的贡献不是很优美，因为我觉得没有用到点被覆盖的次数与深度之间的单调关系，觉得会有更好的复杂度，不过后来我问了 1kri，他说这个性质并不能很好的利用，那看来这题也只能这样了。

代码细节较多，一定要想清楚了再写，一定要注意经常调试，一定要注意一些 $0$ 相关的问题。

```cpp
#include <cstdio>
#include <cstring>
#include <algorithm>
#include <vector>
#include <queue>
using namespace std;

int n,q,tot=1,tm,cnt;
vector <int> h[500005];
vector <int> g[500005];

int rt[500005];
int lc[4000005];
int rc[4000005];
int t[4000005];

inline int clone(int u){
	cnt++;
	t[cnt]=t[u];
	lc[cnt]=lc[u];
	rc[cnt]=rc[u];
	return cnt;
}

inline int updata(int u,int l,int r,int k){
	u=clone(u);
	if(l==r){
		t[u]++;
		return u;
	}
	int mid=(l+r)>>1;
	if(k<=mid) lc[u]=updata(lc[u],l,mid,k);
	else rc[u]=updata(rc[u],mid+1,r,k);
	t[u]=t[lc[u]]+t[rc[u]];
	return u;
}

inline int query(int u,int v,int l,int r,int L,int R){
	if(L>R) return 0;
	if(L<=l&&r<=R) return t[u]-t[v];
	int mid=(l+r)>>1,s=0;
	if(L<=mid) s+=query(lc[u],lc[v],l,mid,L,R);
	if(R>mid) s+=query(rc[u],rc[v],mid+1,r,L,R);
	return s;
}

int v[100005];
char c[500005];
int fail[500005];
int son[500005][4];

inline void insert(int x){
	int len=strlen(c+1),u=1;
	for(int i=1;i<=len;i++){
		if(!son[u][c[i]-'a']) son[u][c[i]-'a']=++tot;
		u=son[u][c[i]-'a'];
	}
	h[u].emplace_back(x);
	return ;
}

inline void build(){
	queue <int> q;
	for(int i=0;i<4;i++)
		if(son[1][i]){
			int v=son[1][i];
			fail[v]=1;
			q.push(v);
			rt[v]=rt[1];
			for(int o:h[v]) rt[v]=updata(rt[v],1,1000,o);
		}
		else son[1][i]=1;
	while(!q.empty()){
		int u=q.front();
		q.pop();
		for(int i=0;i<4;i++){
			int v=son[u][i];
			if(!v) son[u][i]=son[fail[u]][i];
			else{
				fail[v]=son[fail[u]][i];
				q.push(v);
				rt[v]=rt[fail[v]];
				for(int o:h[v]) rt[v]=updata(rt[v],1,1000,o);
			}
		}
	}
	for(int i=1;i<=tot;i++) g[fail[i]].emplace_back(i);
	return ;
}

int dep[500005];
int sz[500005];
int mson[500005];
int top[500005];
int dfn[500005];

inline void dfsfind(int u){
	sz[u]=1;
	dep[u]=dep[fail[u]]+1;
	for(int v:g[u]){
		dfsfind(v);
		sz[u]+=sz[v];
		if(sz[mson[u]]<sz[v]) mson[u]=v;
	}
	return ;
}

inline void dfstime(int u,int tp){
	top[u]=tp;
	dfn[u]=++tm;
	if(mson[u]) dfstime(mson[u],tp);
	for(int v:g[u])
		if(v!=mson[u]) dfstime(v,v);
	return ;
}

inline int LCA(int u,int v){
	while(top[u]!=top[v]){
		if(dep[top[u]]<dep[top[v]]) swap(u,v);
		u=fail[top[u]];
	}
	return dep[u]<dep[v]?u:v;
}

int m;
int a[1000005];
int fa[500005];
int ct[500005];

inline void buildtree(){
	a[++m]=1;
	sort(a+1,a+1+m,[](int a,int b){return dfn[a]<dfn[b];});
	int mm=m;
	for(int i=2;i<=mm;i++) a[++m]=LCA(a[i-1],a[i]);
	mm=m;
	sort(a+1,a+1+m,[](int a,int b){return dfn[a]<dfn[b];});
	m=0;
	for(int i=1;i<=mm;i++) if(a[i]!=a[i-1]) a[++m]=a[i];
	for(int i=2;i<=m;i++) fa[a[i]]=LCA(a[i-1],a[i]);
	for(int i=m;i>=1;i--) ct[fa[a[i]]]+=ct[a[i]];

	return ;
}

inline bool check(int x,int k){
	int s=0;
	for(int i=2;i<=m;i++){
		int u=a[i],cnt=ct[u];
		if(!cnt) continue;
		int xx=(x+cnt-1)/cnt;
		s+=query(rt[u],rt[fa[u]],1,1000,xx,1000);
	}
	return s>=k;
}

int main(){
	// freopen("qwq.in","r",stdin);
	scanf("%d%d",&n,&q);
	for(int i=1;i<=n;i++){
		scanf("%s%d",c+1,&v[i]);
		insert(v[i]);
	}
	build();
	dfsfind(1);
	dfstime(1,1);
	while(q--){
		int k,u=1,len;
		scanf("%s%d",c+1,&k);
		m=len=strlen(c+1);
		for(int i=1;i<=len;i++){
			u=son[u][c[i]-'a'];
			a[i]=u,ct[u]++;
		}
		buildtree();
		int l=0,r=5e8,mid,ans=0;
		while(l<=r){
			mid=(l+r)>>1;
			if(check(mid,k)) ans=mid,l=mid+1;
			else r=mid-1;
		}
		printf("%d\n",ans);
		for(int i=1;i<=m;i++) fa[a[i]]=ct[a[i]]=0;
	}

	return 0;
}
```
