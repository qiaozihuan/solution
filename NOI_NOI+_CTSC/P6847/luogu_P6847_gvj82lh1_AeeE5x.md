## 前言

提供一种与目前题解区都不一样的做法，没有使用线段树合并或启发式合并，就是纯粹的树剖加线段树二分。

## Solution

考虑朴素 DP，$f_{x,t}$ 表示在时刻 $t$，$x$ 子树的最大答案。

这个转移是比较简单的。

- 每轮显然可以取 $f_{x,t}=f_{x,t-1}$。
- 若点 $x$ 在时刻 $t$ 没有果实，就直接取 $\sum\limits_{y\in \operatorname{son}(y)}f_{y,t}$ 转移。
- 若 $x$ 点在时刻 $t$ 有果实，则需要额外加上 $w_x$。

这个 DP 很朴素，但是很难拓展，因为我们还要对 $x$ 有没有果子分类讨论。

我们观察到果子会让 $x$ 向上转移的数**突变**地增加 $w_x$，但是 $\sum\limits_{y\in \operatorname{son}(y)}f_{y,t}$ 还是原来的值。

所以我们考虑引入 $g_{x,t}$ 并修改 $f_{x,t}$ 的定义：

- 设 $g_{x,t}$ 表示 $f_{x,t}$ 在 $t$ 维度的**前缀最大值**。
- 此时 $f_{x,t}$ 的定义是 $\sum\limits_{y\in \operatorname{son}(y)}g_{y,t}$。
- **$x$ 处的果子会使 $g_{x,t}$ 增加 $w_x$，而不影响 $f_{x,t}$。**

---

我们将所有果实按 $d$ 升序排序，这样我们不难注意到 $f$ 和 $g$ 的第二维都没用了。

直接压掉，此时 $g_x$ 是 $f_x$ 的历史最大值。

考虑从点 $x$ 添加果子，依次维护之后的 $f$ 和 $g$ 的变化，只要能做到这一点，就能计算答案。

我们不妨模拟从 $x$ 向上走的情况：

- $x$ 对其父亲 $p$ 用 $f_p\gets w_x+f_{p}$ 更新 $g_p$。
- $p$ 的 $g_p$ 会对 $p$ 的父亲的 $f$ 产生新的影响，可以计算 $g_p$ 前后的差值来向上继续更新。

如果你思考到这一步，恭喜你将一个 $O(nk)$ 的暴力优化到了 $O(nm)$。

---

现在考虑加速 $f$ 和 $g$ 的维护。

显然，加入果实只会更改一条到根链的 $f$ 和 $g$，基于此我们考虑树剖。

但是直接维护 $f$ 和 $g$ 是没办法做到的，这两个数组的更新与子节点强耦合，需要一些更聪明的做法。

不妨考虑维护 $g-f$。

---

手模一下不难发现，拿着 $w_x$ 向上更新的过程，类似于在稀释 $g-f$ 的差值。

只有当一个点的 $g-f$ 被稀释成 $0$ 了，即实际地影响到了 $g_p$，这个点才能继续拿着差值向上更新。

转化到树上，相当于是对一条到根的链的**后缀**推平，超过 $w_x$ 的部分减去多余，等价于执行以下操作 $w_x$ 次：

- 考虑到根链，找深度最深的点满足 $g-f>0$，将其减去 $1$。

上述过程可以直接使用线段树二分来维护，最后剩下的 $w_x'$ 可以直接累加进答案 $\mathrm{sum}$。

最终答案直接就是 $\mathrm{sum}$，因为它维护了 $g_1$ 的实际值。

## Code

大概是不太好写，时间复杂度两只 $\log $。

:::success[代码]
```
#include<bits/stdc++.h>
#define inf 0x3f3f3f3f
#define infll 0x3f3f3f3f3f3f3f3fll
#define uint unsigned int
#define ulong unsigned long
using namespace std;

// Fast IO...

class segmenttree{
    private:
        struct node{
            long long v;
            long long lz;
        }t[400010];

    public:
        void pushup(int p){
            t[p].v=(t[p<<1].v+t[p<<1|1].v);
        }

        void update(int p,long long v,int l,int r){
            t[p].v=v*(r-l+1);
            t[p].lz=v;
        }

        void pushdown(int p,int l,int mid,int r){
            if(t[p].lz!=-1){
                update(p<<1,t[p].lz,l,mid);
                update(p<<1|1,t[p].lz,mid+1,r);
            }
            t[p].lz=-1;
        }

        void assign(int x,long long v,int nowl,int nowr,int p=1){
            if(nowl==nowr) return update(p,v,nowl,nowr);
            int mid=(nowl+nowr)>>1;
            pushdown(p,nowl,mid,nowr);
            if(x<=mid) assign(x,v,nowl,mid,p<<1);
            else assign(x,v,mid+1,nowr,p<<1|1);
            pushup(p);
        }

        long long query(int x,int nowl,int nowr,int p=1){
            if(nowl==nowr) return t[p].v;
            int mid=(nowl+nowr)>>1;
            pushdown(p,nowl,mid,nowr);
            if(x<=mid) return query(x,nowl,mid,p<<1);
            else return query(x,mid+1,nowr,p<<1|1);
        }

        void modify(int l,int r,long long &k,int nowl,int nowr,int p=1){
            if(!k) return;
            if(l<=nowl&&nowr<=r){
                if(t[p].v<=k) return k-=t[p].v,update(p,0,nowl,nowr);
                else if(nowl==nowr) return t[p].v-=k,k=0,void();
                int mid=(nowl+nowr)>>1;
                pushdown(p,nowl,mid,nowr);
                modify(l,r,k,mid+1,nowr,p<<1|1),modify(l,r,k,nowl,mid,p<<1);
                return pushup(p);
            }
            int mid=(nowl+nowr)>>1;
            pushdown(p,nowl,mid,nowr);
            if(r>mid) modify(l,r,k,mid+1,nowr,p<<1|1);
            if(l<=mid) modify(l,r,k,nowl,mid,p<<1);
            pushup(p);
        }
}segt;

int n,m,k;
vector<int> g[100010];

struct sps{
    int x,d;
    long long v;
}a[100010];

int fa[100010],siz[100010],dep[100010],son[100010];
void dfs1(int x){
    siz[x]=1,dep[x]=dep[fa[x]]+1,son[x]=0;
    for(int y:g[x]){
        dfs1(y),siz[x]+=siz[y];
        if(siz[y]>siz[son[x]]) son[x]=y;
    }
}

int top[100010],dfn[100010],rnk[100010],dfn_cnt;
void dfs2(int x,int p){
    top[x]=p,rnk[dfn[x]=++dfn_cnt]=x;
    if(son[x]) dfs2(son[x],p);
    for(int y:g[x]) if(y!=son[x]) dfs2(y,y);
}

void modify(int x,long long &k){
    while(x){
        segt.modify(dfn[top[x]],dfn[x],k,1,n);
        x=fa[top[x]];
    }
}

int main(){
    read(n,m,k);
    for(int i=2;i<=n;i++) read(fa[i]),g[fa[i]].push_back(i);
    dfs1(1),dfs2(1,1);

    for(int i=1;i<=m;i++) read(a[i].x,a[i].d,a[i].v);
    sort(a+1,a+1+m,[&](sps x,sps y){return x.d!=y.d?x.d<y.d:dep[x.x]>dep[y.x];});

    long long sum=0;
    for(int i=1;i<=m;i++){
        auto [x,_,v]=a[i];
        segt.assign(dfn[x],segt.query(dfn[x],1,n)+v,1,n);
        modify(fa[x],v);
        sum+=v;
    }
    println(sum);
    
    # ifdef KarmaticEnding
    cerr<<"\n\033[1;38;2;234;200;225mUsed time: "<<clock()*1.0/CLOCKS_PER_SEC<<"s.\033[0m\n";
    # endif
    return 0;
}
```
:::
