我们列出转移式：$dp_u=\sum\limits_{v \in son(u)} \max(dp_v,0)$。

而和 $0$ 取 $\max$ 就等价于要不要加上这个信息。

所以我们可以把原问题转化为 $dp_u=\sum\limits_{v \in son(u)} dp_v$ 的问题，但是需要动态的连边断边。

当前点的贡献是 $sum+sz \times x$，如果其大于 $0$，我们就要往上连边，否则，我们就要断边。

则 $x$ 的阈值为 $\left \lceil \frac{-sum}{sz}  \right \rceil$。

---

动态地处理连边和断边吗？好麻烦。我们真的需要断边吗？

我们发现问题是可以离线的，我们如果将 $x$ 排序，那么 $sum+sz \times x$ 一定是单调递增的，就不需要断边了。

因此，我们只需要考虑去维护树上的 $sum$ 和 $sz$。

当前已经打通的一条链都需要记录这个信息的更改，所以我们需要一个支持链上信息修改和单点查询的算法。

我这里使用了差分配合树状数组来统计信息，并使用一个并查集来实现连边。

但是，连边之后，当前点的祖先可能也需要往上打通，怎么办呢？

在我们排序之后，我们没有断边操作！

这样的话，我们直接逐个检查，也可以通过均摊保证复杂度了！

因为每条边只会被打通一次，我们直接连的复杂度最多也就改变 $O(n)$ 个边。

算上树状数组，我们可以把时间复杂度保证在 $O(m \log n)$。

不是很理解为什么很多题解说这题卡常，我[跑的挺快](https://www.luogu.com.cn/record/282057348)的啊。

:::success[代码]
```cpp
#include<bits/stdc++.h>
#define ll long long
using namespace std;

const int N=1e6+5;
int head[N],ver[N],ne[N],tot;
int a[N],fa[N],dfn[N],sz[N],idx,n,m;
struct edge{int x,k,id;}b[N];ll ans[N];
struct node{ll limit;int x;};priority_queue<node> q;
struct BIT{
	#define lowbit(x) (x&(-x))
	ll c[N];
	inline void add(int x,ll k){for(int i=x;i<=n;i+=lowbit(i)) c[i]+=k;}
	inline ll ask(int x){ll ans=0;for(int i=x;i;i-=lowbit(i)) ans+=c[i];return ans;}
	inline ll query(int x,int y){return ask(y)-ask(x-1);}
}tr1,tr2;//tr1 维护子树大小，tr2 维护子树信息和
struct DSU{
	int fa[N],sz[N];
	inline void init(int n){for(int i=1;i<=n;i++) fa[i]=i,sz[i]=1;}

	inline int ask(int x){
		if(x==fa[x]) return x;
		return fa[x]=ask(fa[x]);
	}
}it;//使用并查集维护当前每个点打通到的祖先
/*
b 和 ans 是离线处理的
dfn 和 sz 用来支持查询子树
node 记录每一个节点向上打通需要增加的值，使用优先队列存储
*/

inline int read(){
	int s=0,f=1;char ch=getchar();
	while(!isdigit(ch)){if(ch=='-') f=-1;ch=getchar();}
	while(isdigit(ch)) s=(s<<3)+(s<<1)+(ch^48),ch=getchar();
	return s*f;
}

inline bool operator < (node x,node y){return x.limit>y.limit;}

inline bool operator < (edge x,edge y){return x.k<y.k;}

inline void add(int x,int y){
	ver[++tot]=y;
	ne[tot]=head[x],head[x]=tot;
}

inline void dfs(int x){
	dfn[x]=++idx;sz[x]=1;
	for(int i=head[x];i;i=ne[i]) dfs(ver[i]),sz[x]+=sz[ver[i]];
}

inline ll calc(ll sum,ll sz){//x/y 向上取整
    if (sum>=0) return -(sum/sz);
    else return (-sum+sz-1)/sz;
}

inline void del(int x,ll k){
	while(x!=1){
		//将当前点 x 打通
		int now=it.ask(fa[x]);//fa[x] 当前被打通的祖先
		if(now==0) break;
		ll szx=tr1.query(dfn[x],dfn[x]+sz[x]-1);//子树大小
		ll sumx=tr2.query(dfn[x],dfn[x]+sz[x]-1);//子树信息和
		tr1.add(dfn[fa[x]],szx),tr2.add(dfn[fa[x]],sumx);//记录当前点信息
		if(fa[now]!=0) tr1.add(dfn[fa[now]],-szx),tr2.add(dfn[fa[now]],-sumx);//差分处理信息
		it.fa[x]=now;//记录新的父亲
		szx=tr1.query(dfn[now],dfn[now]+sz[now]-1);//父亲的子树大小
		sumx=tr2.query(dfn[now],dfn[now]+sz[now]-1);//父亲的子树信息和
		if(sumx+szx*k<0){//父亲还不能处理，重新放入队列
            ll tmp=calc(sumx,szx);
            q.push({tmp,now});
            break;
		}else x=now;//否则继续往前
	}
}

signed main(){
	cin>>n>>m;it.init(n);
	for(int i=2;i<=n;i++){fa[i]=read();add(fa[i],i);}
	dfs(1);//求出 dfn
	//预处理树上每一个点的 sz 和 sum 的信息
	for(int i=1;i<=n;i++){
		a[i]=read();
		tr1.add(dfn[i],1),tr2.add(dfn[i],a[i]);//记录当前点初始的 sz 和 sum
		if(i!=1) tr1.add(dfn[fa[i]],-1),tr2.add(dfn[fa[i]],-a[i]);//差分处理信息
	}
	for(int i=2;i<=n;i++) q.push({calc(a[i],1),i});//预处理每一个数往上打通的阈值，1 号点没有父亲，不对其进行打通
	//离线处理查询
	for(int i=1;i<=m;i++) b[i]={read(),read(),i};
	sort(b+1,b+m+1);
	for(int i=1;i<=m;i++){
		int x=b[i].x,k=b[i].k;
		while(!q.empty() && q.top().limit<=k){//需要保证当前可以删
			node t=q.top();q.pop();
			if(it.ask(t.x)!=t.x) continue;//当前点已经被打通了
			del(t.x,k);
 		}
		ll szx=tr1.query(dfn[x],dfn[x]+sz[x]-1);//子树大小
		ll sumx=tr2.query(dfn[x],dfn[x]+sz[x]-1);//子树信息和
		ans[b[i].id]=sumx+szx*k;
	}
	for(int i=1;i<=m;i++) cout<<ans[i]<<"\n";
	return 0;  
}
```
:::

---

讲个笑话，我给询问排序后去定义了左右指针并写了一个莫队的模板后才意识到我写的不是莫队题。
