## 题目大意

有一棵 $n$ 个结点的树，和一个 $1\sim n$ 的排列 $a$。定义当钦定 $r$ 为树的根时，

$$
f_r(a)=\sum_{1\le l<r\le n}g(a_l,a_r)
$$

其中 $g_r(x,y)\in\{0,1\}$，当且仅当 **$y$ 为 $x$ 的祖先**时有 $g_r(x,y)=1$。

有 $q$ 次修改，每次交换**相邻**两项 $a_i$，动态维护

$$
\min_{r=1}^n f_r(a)
$$

## 解法

注意到修改是交换相邻的 $a_i$，这将导致 $f_r(a)$ 变化恰好一项：$g_r(a_x,a_{x+1})$ 变为 $g_r(a_{x+1},a_x)$。

考虑满足 $g_r(x,y)=1$ 的根 $r$，在树上就是整棵树以 $x$ 为根时，以 $y$ 为根的子树。通过动态维护子树点权加，全局最小值，就可以回答询问了。

随意钦定一个根 $r$，求出 DFS 序。那么整棵树以 $r$ 为根时，子树就是 DFS 序上的一个区间。若是换根为 $r'$，那么子树也可能形如“所有结点，除去以 $r$ 为根时的某棵子树”，而这在 DFS 序上也是不超过两个区间。如此，我们只需维护区间加，全局最小值，可以使用线段树。

我们还需要求出所有 $f_r(a)$ 的初始值。

考虑增量法。假设当前处理了 $a_{1\dots k-1}$ 对 $f$ 的贡献，将要加入 $a_k$。记 $S=\{a_1,a_2\dots,a_{k-1}\}$。那么对于一个 $r$，$f_r(a)$ 增加

$$
\sum_{p\in S}g_r(p,a_k)
$$

此时，可以将树以 $a_k$ 为根“提”起来，$a_k$ 有若干个儿子，以这些儿子为根有若干个“子树”。所有结点就依照其位于哪个“子树”中，被分成若干“类”，而每类中的 $r$，$f_r(a)$ 的**增量是相同的**。

具体地，对于一个结点 $r$，$g_r(p,a_k)$ 当且仅当 $p$ 与 $r$ 不在一个“子树”内时为 $1$。因此，$f_r(a)$ 的增量，就是 $S$ 中不在 $r$ 所在“子树”内的结点个数，也就是 $|S|$ 减去 $S$ 中在 $r$ 所在“子树”内的结点个数。

为此，我们只需动态维护集合 $S$，查询某个子树内在 $S$ 中的结点个数。同样使用 DFS 序，这相当于单点修改，区间求和，树状数组就能解决。

对于“每一类”结点，其 $f_r(a)$ 有一个相同的增量。而一类结点也是（以 $a_k$ 为根的）一棵子树，因此在 DFS 序上仍可视为 $O(1)$ 个区间。由于一个“类”与两个结点 $a_k$、$s$——满足 $a_k$ 与 $s$ 之间有树边——一一对应，因此遍历所有 $a_k$ 后，总类数是 $O(n)$ 的。

于是，求所有 $f_r(a)$ 的初始值，就化为了 $O(n)$ 个区间加。

至此我们解决了问题。视 $n,q$ 同阶，时间复杂度 $O(n\log n)$。

::::info[Code]

```cpp
#include<bits/stdc++.h>
using namespace std;
#define N 800004
#define ll long long
int n,q,c[N],x;
vector<int> v[N];
int fa[N],dep[N],siz[N],son[N],top[N],dfn[N],l[N],r[N],cnt;
struct Seg{
	ll x[N],t[N];
	void bd(int pl,int pr,int p){
		x[p]=t[p]=0;
		if(pl==pr)return;
		int mid=(pl+pr)>>1;
		bd(pl,mid,p<<1),bd(mid+1,pr,p<<1|1);
	}
	inline void tag(int p,ll d){x[p]+=d,t[p]+=d;}
	inline void pd(int p){
		if(t[p])tag(p<<1,t[p]),tag(p<<1|1,t[p]),t[p]=0;
	}
	void upd(int l,int r,int pl,int pr,int p,ll d){
		if(l<=pl&&pr<=r){tag(p,d);return;}
		pd(p);int mid=(pl+pr)>>1;
		if(l<=mid)upd(l,r,pl,mid,p<<1,d);
		if(r>mid)upd(l,r,mid+1,pr,p<<1|1,d);
		x[p]=min(x[p<<1],x[p<<1|1]);
	}
}sg;
struct BIT{
	ll x[N];
	void upd(int p,ll d){for(;p<=n;p+=p&-p)x[p]+=d;}
	ll qr(int p){int r=0;for(;p;p-=p&-p)r+=x[p];return r;}
}y;
void dfs1(int p,int f){
	fa[p]=f,dep[p]=dep[f]+1,siz[p]=1;
	for(int i:v[p])if(i!=f){
		dfs1(i,p),siz[p]+=siz[i];
		if(!son[p]||siz[i]>siz[son[p]])son[p]=i;
	}
}
void dfs2(int p,int t){
	top[p]=t,l[p]=dfn[p]=++cnt,r[p]=l[p]+siz[p]-1;
	if(!son[p])return;
	dfs2(son[p],t);
	for(int i:v[p])if(i!=fa[p]&&i!=son[p])dfs2(i,i);
}
void work(int x,int y,int d){
	if(l[y]<=dfn[x]&&dfn[x]<=r[y]){
		int z;
		while(1){
			if(top[x]==top[y]){z=son[y];break;}
			x=top[x];
			if(fa[x]==y){z=x;break;}
			x=fa[x];
		}
		sg.upd(1,n,1,n,1,d);
		sg.upd(l[z],r[z],1,n,1,-d);
	}
	else sg.upd(l[y],r[y],1,n,1,d);
}
int main(){
	scanf("%d%d",&n,&q);
	for(int i=1;i<=n;++i)scanf("%d",&c[i]);
	for(int i=1,a,b;i<n;++i){
		scanf("%d%d",&a,&b);
		v[a].push_back(b);
		v[b].push_back(a);
	}
	dfs1(1,0);
	dfs2(1,1);
	for(int i=1,p;i<=n;++i){
		p=c[i];
		sg.upd(1,n,1,n,1,i-1);
		ll d;
		if(fa[p])d=1-i-y.qr(l[p]-1)+y.qr(r[p]),sg.upd(1,n,1,n,1,d),sg.upd(l[p],r[p],1,n,1,-d);
		for(int i:v[p])if(i!=fa[p])sg.upd(l[i],r[i],1,n,1,y.qr(l[i]-1)-y.qr(r[i]));
		y.upd(dfn[p],1);
	}
	printf("%lld\n",sg.x[1]);
	while(q--){
		scanf("%d",&x);
		work(c[x],c[x+1],-1);
		swap(c[x],c[x+1]);
		work(c[x],c[x+1],1);
		printf("%lld\n",sg.x[1]);
	}
	return 0;
}
```

::::
