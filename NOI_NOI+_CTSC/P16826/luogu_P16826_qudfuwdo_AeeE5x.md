**验题人题解。**

## 前言

超级史诗无敌巨型 Plus Pro Max Ultra 数据结构题。

## Description

> 给定一棵 $n$ 个点的无根树，边有边权。
>
> 有 $q$ 次操作，操作有两种：
>
> - $1\ u\ v$：标记所有 $u$ 到 $x$ 的简单路径上存在 $v$ 的点 $x$，并断开所有两端都存在标记的边。之后对所有标记点 $z$ 且 $z\ne v$，重新建边连接 $z$ 和 $v$，边权为断边前 $z$ 到 $v$ 的简单路径上边权之和。
> - $2\ s$：询问在当前的树上，距离 $s$ 最远的点到 $s$ 的距离。
>
> $1\le n,q\le 5\times 10^5$，$1\le u,v,s\le n$，$u\ne v$，初始树上边权 $[0,10^9)$。

## Solution

分析一下这个操作：

![](https://cdn.luogu.com.cn/upload/image_hosting/maclvyw0.png)

观察上图中的红色点，我们不难发现，若是一个点 $x$ 成为了红色点，则如果后续存在 $v=x$ 的操作时，不管 $u$ 在哪，此次操作都是**无效**操作。

这个东西的本质是将一些点变成叶子，而很显然，当一个点变成叶子之后，也没有机会再变回非叶子节点了。

不难发现，最后这棵树会变成一个菊花，且变成菊花以后，这棵树的形态就固定了。

---

### Part 1

先随便定一个根，使用倍增或树剖预处理。

此时不急着回答询问，先扫一遍操作序列，用数据结构标记，表示该点是否已经**确凿地**变成了叶子。

跳过无效操作，直到树变成菊花为止。

---

变成菊花的条件也比较好想：一个点作为 $v$ 被操作了两次，且这两次操作的 $u$ 分别在 $v$ 的不同子树方向。

记录一下每个点作为 $v$，上一次操作的 $u$ 的方向即可。

我们取这个菊花中心作为新的根，以这个根回答询问。

因为这个点没有被标记过，以它为根，所有操作 $1$ 的 $u$ 都可以看作是这个根，操作就都变成了对某个子树操作，方便了许多。

注意例外 $v=t$，此时是排除特定子树进行操作，特判即可。

如果最后没有变成菊花，则随便取一个没有被标记的点当根即可。

---

为什么不需要对树初始的叶子节点标记？

因为叶子节点作为 $v$ 只有一个方向延伸，所以一定不会有两个不同方向的点作为 $u$。

而原树叶子节点作为新的根事实上也不会带来错误答案，所以在最初将所有点一视同仁即可。

---

### Part 2

根据经典结论，距离一个点最远的点一定是直径的两个端点之一。

预处理出这棵树的直径，对于一次操作 $1$，只会有对应子树里的路径拼成的新路径可能作为新直径，而不影响原本从这个子树出来的路径，这是显然的。

可能的新直径一定出现在子树中，且是子树内到根的距离的最大值和次大值之和，再减去两倍 $v$ 本身到根的距离。

用这个数更新直径，同时维护直径端点。

同 Part 1，维护标记，被标记过的点继续作为 $v$ 的操作同样是**无效**操作。

查询直接计算 $s$ 到直径端点的最大值即可。

---

### Part 3

考虑查询两点间距离。

不难发现，如果有一次操作的 $v$ 同时覆盖了 $x$ 和 $y$，这样计算会出现问题。

因为两点实际上的 $\mathrm{LCA}$ 和两点原树上的 $\mathrm{LCA}$ 是不同的了。因此考虑数据结构维护每个点最后被影响的操作的 $v$。

计算距离前先看当前点与直径端点上一次被影响的点是否相等：

- 若不相等，正常使用原树上查询的 $\mathrm{LCA}$ 和距离。
- 若相等，则说明二者 $\mathrm{LCA}$ 为对应的 $v$，而非原树上的 $\mathrm{LCA}$。

---

精细实现可以做到 $O(n\log n)$。

可能需要特别注意一下常数。

## Code

9.4K 巨型史山。

因为太长了所以我边写边注释，应该还是能读懂的。

动手写之前注意细节。

:::success[参考代码]
```cpp
#include<bits/stdc++.h>
#define inf 0x3f3f3f3f
#define infll 0x3f3f3f3f3f3f3f3f
using namespace std;

#ifdef ONLINE_JUDGE
#define getchar getchar_unlocked
#define putchar putchar_unlocked
#endif

template <typename Tp> static inline void read(Tp&x){
    int f=1;x=0;char c=getchar();
    while(c<'0'||c>'9') f=(c=='-'?-f:f),c=getchar();
    while(c>='0'&&c<='9') x=(x<<1)+(x<<3)+(c^48),c=getchar();
    x*=f;
}
template <typename Tp,typename...Ts> static void read(Tp&x,Ts&...Args){read(x),read(Args...);}

template <typename Tp> static void printsingle(Tp x){(x>9)?(printsingle(x/10),putchar((x%10)^48)):(putchar(x^48));}
template <typename Tp> static inline void print(Tp x){if(x<0) x=-x,putchar('-');printsingle(x);}
template <typename Tp> static inline void println(Tp x){print(x),putchar(0xa);}

// 数据结构模板。

// ODT 维护上一次操作的点 / 点有没有被操作。
template <typename Tp> class ChthollyTree{
    private:
        struct node{
            int l,r;
            mutable Tp v;
            bool operator<(const node&_Q)const{return l<_Q.l;}
        };
        set<node> odt;

        auto merge(typename set<node>::iterator it){
            if(it!=odt.begin()) {
                auto itl=it;itl--;
                if((itl->v)==(it->v)){
                    node nw=(node){itl->l,it->r,it->v};
                    odt.erase(itl);
                    odt.erase(it);
                    it=odt.insert(nw).first;
                }
            }
            if(it!=odt.end()){
                auto itr=it;itr++;
                if(itr!=odt.end()&&(itr->v)==(it->v)) {
                    node nw=(node){it->l,itr->r,it->v};
                    odt.erase(it);
                    odt.erase(itr);
                    it=odt.insert(nw).first;
                }
            }
            return it;
        }

    public:
        ChthollyTree(int _l=0,int _r=0,Tp _v=Tp()){odt.clear(),odt.insert((node){_l,_r,_v});}
        void reset(int _l=0,int _r=0,Tp _v=Tp()){*this=ChthollyTree(_l,_r,_v);}

        auto split(int x){
            if(x>odt.rbegin()->r) return odt.end();
            auto it=odt.upper_bound((node){x,0,0});it--;
            if(it->l==x) return it;
            node nl=(node){it->l,x-1,it->v};
            node nr=(node){x,it->r,it->v};
            odt.erase(it);
            odt.insert(nl);
            return odt.insert(nr).first;
        }

        void assign(int l,int r,Tp v){
            if(l>r) return;
            auto itr=split(r+1),itl=split(l);
            odt.erase(itl,itr);
            merge(odt.insert((node){l,r,v}).first);
        }

        Tp query(int x){
            auto it=odt.upper_bound((node){x,0,0});it--;
            return it->v;
        }
};

// 同时维护最大值和次大值。
struct info{
    pair<long long,int> vmax,vsmax;

    info():vmax({-1,0}),vsmax({-1,0}){}
    info(long long _x1,int _x2):vmax({_x1,_x2}),vsmax({-1,0}){}

    info& operator+=(const info &y){
        if(y.vmax>vmax) vsmax=vmax,vmax=y.vmax;
        else if(y.vmax>vsmax) vsmax=y.vmax;

        if(y.vsmax>vmax) vsmax=vmax,vmax=y.vsmax;
        else if(y.vsmax>vsmax) vsmax=y.vsmax;

        return *this;
    }
    friend info operator+(const info &x,const info &y){info tmp=x;tmp+=y;return tmp;}
};

// 维护所有点到根的距离的最大值和次大值。
class segmenttree{
    private:
        struct node{
            info v;
        }t[2000010];
        int nl,nr;
        
        void pushup(int p){
            t[p].v=t[p<<1].v+t[p<<1|1].v;
        }

        void Build(int l,int r,int *a,long long *b,int p){
            t[p].v=info();
            if(l==r) return t[p].v={b[a[l]],l},void();
            int mid=(l+r)>>1;
            Build(l,mid,a,b,p<<1);
            Build(mid+1,r,a,b,p<<1|1);
            pushup(p);
        }

        info Query(int l,int r,int p,int nowl,int nowr){
            if(l<=nowl&&nowr<=r) return t[p].v;
            int mid=(nowl+nowr)>>1;
            if(l>mid) return Query(l,r,p<<1|1,mid+1,nowr);
            if(r<=mid) return Query(l,r,p<<1,nowl,mid);
            return Query(l,r,p<<1,nowl,mid)+Query(l,r,p<<1|1,mid+1,nowr);
        }

    public:
        void build(int l,int r,int *a,long long *b){nl=l,nr=r,Build(l,r,a,b,1);}
        info query(int l,int r){return l>r?info():Query(l,r,1,nl,nr);}
}segt;

struct Graph{
    struct edge{int to,nxt;long long w;}e[1000010];
    int head[500010],ecnt;

    Graph():ecnt(0){}
    void clear(int l,int r){for(int i=l;i<=r;i++) head[i]=0;ecnt=0;}
    inline void addedge(int x,int y,long long w){e[++ecnt]={y,head[x],w},head[x]=ecnt;}
    vector<pair<int,long long> > operator[](int x){
        vector<pair<int,long long> > ans;
        for(int i=head[x];i;i=e[i].nxt) ans.push_back({e[i].to,e[i].w});
        return ans;
    }
}g;

#define MODIFY 1
#define QUERY 2

// tree_root 为选定的树的根。
int n,m,tree_root;
int deg[500010];
struct node{
    int opt;
    int u,v;
}q[500010];

// 倍增。
int fa[500010][20],dep[500010],dfn[500010],rnk[500010],dfn_max[500010];
long long dis[500010];
void dfs1(int x,int &dfn_cnt,int p=0){
    fa[x][0]=p;
    for(int i=1;i<20;i++) fa[x][i]=fa[fa[x][i-1]][i-1];
    
    dep[x]=dep[p]+1;
    dfn[x]=++dfn_cnt;
    dfn_max[x]=dfn[x];
    rnk[dfn_cnt]=x;

    for(auto [y,w]:g[x]) if(y!=p) dis[y]=dis[x]+w,dfs1(y,dfn_cnt,x),dfn_max[x]=dfn_max[y];
}

// k 级祖先。
int getkfa(int x,int k){
    for(int i=0;i<=19;i++) if(k&(1<<i)) x=fa[x][i];
    return x;
}

// 获取 x 和 y 的 LCA。
int getlca(int x,int y){
    if(dep[x]<dep[y]) swap(x,y);
    x=getkfa(x,dep[x]-dep[y]);
    if(x==y) return x;
    for(int i=19;i>=0;i--) if(fa[x][i]!=fa[y][i]) x=fa[x][i],y=fa[y][i];
    return fa[x][0];
}

// 判断 y 在 x 的哪个方向。
int locate(int x,int y){
    int lca=getlca(x,y);
    if(lca!=x) return fa[x][0];
    return getkfa(y,dep[y]-dep[x]-1);
}

// 预处理。
void init(){
    read(n);
    for(int i=1;i<n;i++){
        int x,y;long long v;read(x,y,v);
        g.addedge(x,y,v),g.addedge(y,x,v);
        deg[x]++,deg[y]++;
    }
    read(m);
    for(int i=1;i<=m;i++){
        read(q[i].opt,q[i].u);
        if(q[i].opt==MODIFY) read(q[i].v);
    }
    int dfn_cnt=0;
    dis[1]=0;
    dfs1(1,dfn_cnt);
}

// 获取树操作和菊花操作的分界点。
int lastlocate[500010];
void get_tree_root(){
    ChthollyTree<bool> odt;
    odt.reset(1,n,false);

    for(int i=1;i<=m;i++){
        if(q[i].opt==QUERY) continue;

        // 已经被影响的点不再进行计算。
        if(odt.query(dfn[q[i].v])) continue;

        int lc=locate(q[i].v,q[i].u);

        // 此前进行过一次操作，且和本次操作方向不同，成为菊花，以中心为根。
        if(lastlocate[q[i].v]&&lastlocate[q[i].v]!=lc) return tree_root=q[i].v,void();
        lastlocate[q[i].v]=lc;

        // 覆盖被操作的点。
        if(lc==fa[q[i].v][0]){
            odt.assign(dfn[q[i].v]+1,dfn_max[q[i].v],true);
        }else{
            odt.assign(1,dfn[q[i].v]-1,true);
            odt.assign(dfn[q[i].v]+1,dfn[lc]-1,true);
            odt.assign(dfn_max[lc]+1,n,true);
        }
    }
    // 对最后没变成菊花的情况另寻根。
    for(int i=1;i<=n;i++) if(!odt.query(dfn[i])) return tree_root=i,void();
}

// 计算从起点出发到其他点的距离。
long long dis2[500010];
void dfs2(int x,int from){for(auto [y,w]:g[x]) if(y!=from) dis2[y]=dis2[x]+w,dfs2(y,x);}

// 计算询问答案。
void solve(){
    // 定根预处理。
    int dfn_cnt=0;
    dis[tree_root]=0;
    dfs1(tree_root,dfn_cnt);

    // 线段树上处理到根的距离最大值和次大值。
    segt.build(1,n,rnk,dis);

    // 寻找原树直径。
    dis2[1]=0;
    dfs2(1,0);

    int dismax=1;
    for(int i=1;i<=n;i++) if(dis2[i]>dis2[dismax]) dismax=i;

    dis2[dismax]=0;
    dfs2(dismax,0);

    int p1=dismax,p2=1;
    for(int i=1;i<=n;i++) if(dis2[i]>dis2[p2]) p2=i;

    // 直径长度。
    long long D=dis2[p2];

    // 维护上一次操作的 v。
    ChthollyTree<int> odt;
    odt.reset(1,n);

    // 计算两点距离。
    auto calc_dis=[&](int x,int p){
        if(x==p) return 0ll;

        int lca;
        if(odt.query(dfn[x])==odt.query(dfn[p])&&odt.query(dfn[x])) lca=odt.query(dfn[x]);
        else lca=getlca(x,p);
        return dis[x]+dis[p]-dis[lca]*2;
    };

    // 模拟操作。
    for(int i=1;i<=m;i++){
        if(q[i].opt==MODIFY){
            info newd;

            // 如果 v 已经被影响过，无视此次更新。
            if(odt.query(dfn[q[i].v])) continue;

            // 操作的 v 不是根，此时直接使用其子树更新直径。
            if(q[i].v!=tree_root){
                newd+=segt.query(dfn[q[i].v]+1,dfn_max[q[i].v]);
                odt.assign(dfn[q[i].v]+1,dfn_max[q[i].v],q[i].v);
            }else{ // 操作的 v 是根，此时使用 locate 所在子树补更新直径。
                int lc=locate(tree_root,q[i].u);

                newd+=segt.query(1,dfn[lc]-1);
                odt.assign(2,dfn[lc]-1,q[i].v);

                newd+=segt.query(dfn_max[lc]+1,n);
                odt.assign(dfn_max[lc]+1,n,q[i].v);
            }

            // 更新直径。
            if(newd.vmax.first+newd.vsmax.first-dis[q[i].v]*2>D){
                D=newd.vmax.first+newd.vsmax.first-dis[q[i].v]*2;
                p1=rnk[newd.vmax.second];
                p2=rnk[newd.vsmax.second];
            }
        }else if(q[i].opt==QUERY) println(max(calc_dis(q[i].u,p1),calc_dis(q[i].u,p2)));
    }
}

int main(){
    init();
    get_tree_root();
    solve();
    
    # ifdef KarmaticEnding
    cerr<<"\n\033[1;38;2;234;200;225mUsed time: "<<clock()*1.0/CLOCKS_PER_SEC<<"s.\033[0m\n";
    # endif
    return 0;
}
```
:::

## Bonus

Bonus 1：**在时间复杂度 $O(n)$ 内实现本题。**

管理在审的时候曾提到本题可以线性。

但我太菜了不会，可以去询问出题人。

Bonus 2：**其余不变，删去 $u\ne v$ 的限制。**

这是这道题被削之前的样子，感兴趣的同学可以做做看。

需要这个 Bonus 的代码的话欢迎私信。
