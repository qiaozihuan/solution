嗯，二合一！

给定一个无向连通图，点有点权。维护 $t$ 次操作：

- 单点修改点权；

- 给定 $q$ 个关键点，删掉一个非关键点使得 $q$ 个关键点之间不连通。问可删除的点，其点权的最小值与和是多少。如果不存在这样的点，回答 `-1`。

## 树

考虑图为树的情况。套路地建出虚树，那么可以删除的点就是虚树上的结点围出的**内侧点**（注意不是虚树**上**的点）。具体地，所有在「两个「在虚树上的」结点」之间的路径上的，非关键的结点，都是可选的。

建虚树有一个简易的带 log 的二次排序法。将 $q$ 个关键点按 DFS 序排序，取出两两相邻关键点的 LCA 共 $q-1$ 个。将这些关键点与 LCA 去重后，再次按 DFS 序排序得到点序列 $p_1,p_2,\dots,p_k$。此时，连接所有 $(p_{i+1},\operatorname{LCA}(p_i,p_{i+1}))$（$i=1,2,\dots,k-1$）即可得到虚树。

不用显式建出虚树，虚树上连的边，就相当于将虚树的**内侧点**，拆分成若干条链。因此可以使用重链剖分，将虚树的内部点化为 $O(q\log n)$ 个区间。注意虚树**上**的点要单独处理。于是可以用线段树维护修改和询问，做到 2log 的复杂度。

## 图

我们希望将图的问题化归为树。

考虑到删除的点只能为原图的**割点**，我们考虑求出所有点双连通分量，然后建立一个如下的树形结构：

- 对于每个点双，新建一个点代表它；
- 对于点双内部的割点，将代表此点双的结点与割点连边；
- 非割点不需要在新的树上出现。

容易证明得到的图确实是树（其一，连通；其二，若有环，则环上的点不应是割点，矛盾）。

这棵树其实叫做**圆方树**。所谓的圆点是原图的割点，方点是点双新建的结点。

那么查询时，非割点对应到其所在唯一点双，在圆方树上的对应点；割点在圆方树上已经出现。对这些点建立虚树询问即可。注意此时方点的权值不计入贡献，需要在线段树上处理。一个可行的方案是，将方点在线段树上的叶子结点，和设为 $0$，最小值设为 $+\infty$。

复杂度不变，仍是 2log 的。

::::info[Code]

```
#include<bits/stdc++.h>
using namespace std;
#define N 400004
#define M 800004
#define ll long long
int n,m,q,k,a,b;
int head[N],to[M],nxt[M],ecnt;
inline void addedge(int a,int b){++ecnt,to[ecnt]=b,nxt[ecnt]=head[a],head[a]=ecnt;}
int dfn[N],low[N],num,iscut[N],rt;
int cnt,stk[N],top;
vector<int> dcc[N];
void tarjan(int p){
	if(p==rt&&!head[p]){dcc[++cnt].push_back(p);return;}
	dfn[p]=low[p]=++num;stk[++top]=p;
	int x=0,y;
	for(int i=head[p];i;i=nxt[i]){
		if(dfn[to[i]])low[p]=min(low[p],dfn[to[i]]);
		else{
			tarjan(to[i]);++x;
			low[p]=min(low[p],low[to[i]]);
			if(low[to[i]]>=dfn[p]&&p!=rt)iscut[p]=1;
			if(low[to[i]]>=dfn[p]){
				++cnt;dcc[cnt].clear();
				do y=stk[top--],dcc[cnt].push_back(y);while(y!=to[i]);
				dcc[cnt].push_back(p);
			}
		}
	}
	if(x>1&&p==rt)iscut[p]=1;
}
vector<int> bel[N];
ll be_a[N];int L;
vector<int> tr[N];
void addtr(int a,int b){tr[a].push_back(b);tr[b].push_back(a);}
int id[N];
struct info{ll sum,mx;};
info merge(const info&a,const info&b){return {a.sum+b.sum,min(a.mx,b.mx)};}
struct seg{
    info t[N<<2];
    void upd(int tg,int pl,int pr,int p,ll d){
        if(pl==pr){
            if(d)t[p]={d,d};
            else t[p]={0,0xee0000000000ll};
            return;
        }
        int mid=(pl+pr)>>1;
        if(tg<=mid)upd(tg,pl,mid,p<<1,d);
        else upd(tg,mid+1,pr,p<<1|1,d);
        t[p]=merge(t[p<<1],t[p<<1|1]);
    }
    info qr(int l,int r,int pl,int pr,int p){
        if(l<=pl&&pr<=r)return t[p];
        int mid=(pl+pr)>>1;
        if(l>mid)return qr(l,r,mid+1,pr,p<<1|1);
        if(r<=mid)return qr(l,r,pl,mid,p<<1);
        return merge(qr(l,r,pl,mid,p<<1),qr(l,r,mid+1,pr,p<<1|1));
    }
};
namespace TreeChain{
    int fa[N],dep[N],son[N],siz[N],top[N],dfn[N],id[N];
    void dfs1(int p,int f){
        fa[p]=f,dep[p]=dep[f]+1,siz[p]=1;
        for(int i:tr[p])if(i!=f){
            dfs1(i,p),siz[p]+=siz[i];
            if(!son[p]||siz[son[p]]<siz[i])son[p]=i;
        }
    }
    int num;
    void dfs2(int p,int t){
        dfn[p]=++num,id[num]=p,top[p]=t;
        if(!son[p])return;
        dfs2(son[p],t);
        for(int i:tr[p])if(i!=fa[p]&&i!=son[p])dfs2(i,i);
    }
    int lca(int a,int b){
        while(top[a]!=top[b]){
            if(dep[top[a]]<dep[top[b]])swap(a,b);
            a=fa[top[a]];
        }
        if(dep[a]>dep[b])swap(a,b);
        return a;
    }
    seg sg;
    void upd(int p,ll d){sg.upd(dfn[p],1,num,1,d);}
    int lst[N],len;
    inline bool cmp(int a,int b){return dfn[a]<dfn[b];}
    info res;
    unordered_map<int,int> mk;
    void work(int p,int anc){
        p=fa[p];
        while(top[p]!=top[anc]){
            res=merge(res,sg.qr(dfn[top[p]],dfn[p],1,num,1));
            p=fa[top[p]];
        }
        if(p==anc)return;
        res=merge(res,sg.qr(dfn[anc]+1,dfn[p],1,num,1));
    }
    info qr(vector<int> v){
        mk.clear();
        len=v.size();
        for(int i=0;i<len;++i)lst[i+1]=v[i],mk[v[i]]=1;
        sort(lst+1,lst+len+1,cmp),len=unique(lst+1,lst+len+1)-lst-1;
        for(int i=1;i<len;++i)lst[len+i]=lca(lst[i],lst[i+1]);
        len+=len-1;
        sort(lst+1,lst+len+1,cmp),len=unique(lst+1,lst+len+1)-lst-1;
        res={0,0xee0000000000ll};
        for(int i=1;i<len;++i)work(lst[i+1],lca(lst[i],lst[i+1]));
        for(int i=1;i<=len;++i)if(!mk.count(lst[i]))
            res=merge(res,sg.qr(dfn[lst[i]],dfn[lst[i]],1,num,1));
        return res;
    }
}using TreeChain::dfs1;using TreeChain::dfs2;
vector<int> Q;
int main(){
	ecnt=1;scanf("%d%d",&n,&m);
    for(int i=1;i<=n;++i)scanf("%lld",&be_a[i]);
    for(int i=1;i<=m;++i){
		scanf("%d%d",&a,&b);
		if(a!=b)addedge(a,b),addedge(b,a);
	}
	for(int i=1;i<=n;++i)if(!dfn[i])rt=i,top=0,tarjan(i);
	for(int i=1,siz;i<=cnt;++i){
		siz=dcc[i].size();
		for(int j=0;j<siz;++j)bel[dcc[i][j]].push_back(i);
	}
    for(int i=1;i<=n;++i)if(iscut[i])id[i]=i;
    for(int i=1;i<=cnt;++i){
        for(int j:dcc[i]){
            if(!iscut[j])id[j]=n+i;
            else addtr(j,n+i);
        }
    }
    L=n+cnt;
    int rt=0;
    for(int i=1;i<=n;++i)if(iscut[i])rt=i;
    if(!rt){
        scanf("%d",&q);
        int op;
        while(q--){
            scanf("%d",&op);
            if(op==3)scanf("%*d%*lld");
            else{
                scanf("%d",&k);
                while(k--)scanf("%*d");
                puts("-1");
            }
        }
        return 0;
    }
    dfs1(rt,0),dfs2(rt,rt);
    for(int i=1;i<=n;++i)if(iscut[i])TreeChain::upd(i,be_a[i]);
    for(int i=n+1;i<=L;++i)TreeChain::upd(i,0);
    scanf("%d",&q);
    int op;
    while(q--){
        scanf("%d",&op);
        if(op==3){
            int u;ll a;
            scanf("%d%lld",&u,&a);
            if(iscut[u])TreeChain::upd(u,a);
        }
        else{
            scanf("%d",&k);Q.clear();
            int x;
            while(k--)scanf("%d",&x),Q.push_back(id[x]);
            info res=TreeChain::qr(Q);
            if(res.sum==0)puts("-1");
            else if(op==2)printf("%lld\n",res.sum);
            else printf("%lld\n",res.mx);
        }
    }
	return 0;
}
```

::::
