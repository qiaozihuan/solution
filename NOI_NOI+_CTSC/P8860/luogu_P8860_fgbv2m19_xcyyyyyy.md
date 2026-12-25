很多题解都没有提到为什么可以用 `dijkstra`，这个东西其实并不是那么显然，感兴趣的可以看一下后面的分析。

不错的图论思维题。

考虑一条路径只有第一次删边是有用的。这个时间我们把他当作边权。

直接做删边的话就真的是动态图联通性题目了。

考虑依次删边，最后一定会剩下一条路径。

考虑这条路径的性质：在所有 $1$ 到 $n$ 的路径中，该路径的最小值最大。保证最小值最大的前提之下，我们还要保证次小值也是最大，以此类推。

那么两条路径的大小关系一定是将他们的路径上的边权从小到大排序后直接比较出来的大小。

这里有一个新奇的思路：用主席树维护集合大小。

我们考虑 `dijkstra` 的时候迭代，最终出来的一个点的最短路集合一定是在原来某一个集合上面添加了一个字符，我们不妨用值域线段树的持久化来维护这个东西。

因为值域线段树自己就排好了序，所以我们只需要维护左右子树的哈希值来寻找第一个不一样的位置即可。

> 有序集合的大小判断可以利用主席树

**这个东西能否满足 `dijkstra` 的贪心原理？**

首先，经过 $(u,v)$ 的字典序最大串是否就是到达 $u$ 的最大串再加上这个边权？

如果不是因为这个题目的特殊性，我们就不能保证这个东西，为什么呢？

> 若 $a\gt b$，我们不能保证 $a+s \gt b+s$，比如 $aa\gt a$，$aab \lt ab$。

但出现这个情况的时候 $a,b$ 一定是其中一个是另一个的子集，在最短路上很明显不会出现这样的问题，所以可以用 `dijkstra`。

其次，我们每一次贪心的更新最大的是否可以？

因为加入一个数后该集合一定会变得更小，所以可以用 `dijkstra`。

```cpp
#include<bits/stdc++.h>
using namespace std;
#define p 131
#define w(x) t[x].w
#define ls(x) t[x].ls
#define rs(x) t[x].rs
#define sz(x) t[x].sz
#define N 200005
#define ull unsigned long long
int n,m,q;
int qry[N],cut[N];
int head[N],ver[N],wei[N],nxt[N],num=1;
void add(int u,int v){ver[num]=v;wei[num]=N;nxt[num]=head[u];head[u]=num++;}

ull pn[N];int rt[N<<1],id;
struct Node{int ls,rs,sz;ull w;}t[N*40];int tot;
void pull(int k){
	sz(k)=sz(ls(k))+sz(rs(k));
	w(k)=w(ls(k))*pn[sz(ls(k))]+w(rs(k));
}
void upd(int &k,int l,int r,int x){
	t[++tot]=t[k];k=tot;
	if(l==r)return w(k)=l,sz(k)=1,void();
	int m=(l+r)>>1;
	if(m>=x)upd(ls(k),l,m,x);
	else upd(rs(k),m+1,r,x);
	pull(k);
}
bool ask(int j,int k,int l,int r){
	if(l==r)return w(j)?1:0;
	int m=(l+r)>>1;
	if(w(ls(j))==w(ls(k)))return ask(rs(j),rs(k),m+1,r);
	else return ask(ls(j),ls(k),l,m);
}
int pos[N],lst[N],vis[N];
void dijkstra(){
	class cmp{
		public:
		bool operator()(pair<int,int> &a,pair<int,int> &b){return ask(rt[a.second],rt[b.second],1,N);}
	};
	priority_queue<pair<int,int>,vector<pair<int,int> >,cmp> Q;
	Q.push({1,0});
	while(Q.size()){
		int u=Q.top().first;Q.pop();
		if(vis[u])continue;
		vis[u]=1;
		for(int i=head[u];i;i=nxt[i]){
			rt[++id]=rt[pos[u]];
			upd(rt[id],1,N,wei[i]);
			if(!pos[ver[i]]||ask(rt[pos[ver[i]]],rt[id],1,N)){
				pos[ver[i]]=id,lst[ver[i]]=u;
				Q.push({ver[i],id});
			}
		}
	}
}
void find(int x){
	if(x==1)return;
	find(lst[x]);
	//printf("%d %d\n",lst[x],x);
	for(int i=head[lst[x]];i;i=nxt[i])if(ver[i]==x)cut[i]=0;
}
int main(){
	scanf("%d%d%d",&n,&m,&q);
	pn[0]=1;for(int i=1;i<=n;i++)pn[i]=pn[i-1]*p;
	for(int i=1,u,v;i<=m;i++)scanf("%d%d",&u,&v),add(u,v);
	for(int i=1;i<=q;i++)scanf("%d",&qry[i]),wei[qry[i]]=min(wei[qry[i]],i);
	dijkstra();
```
