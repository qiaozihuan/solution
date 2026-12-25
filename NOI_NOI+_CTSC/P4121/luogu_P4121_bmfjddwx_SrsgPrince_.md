# Luogu P4121 [WC2005] 双面棋盘 Solution

题面传送门：[P4121 [WC2005] 双面棋盘](https://www.luogu.com.cn/problem/P4121)。

建议在我的 [博客](https://www.luogu.com.cn/blog/fy123333/LuoguP4121Solution) 中查看。

## 题目分析 Hint

题目：

有一个 $n \times n$ 的一个棋盘，初始给定上面的黑与白，每次操作将 $(x,y)$ 的格子颜色翻转，对于操作后的状态，计算黑白连通块个数。$1 \leq n \leq 200, 1 \leq m \leq 1 \times 10^4$。

这个题目要动态维护连通性，每次操作都有单点修改和全局查。

## 思路 Solution

看到动态维护图连通，容易想到 Link-Cut Tree，如果不会的话可以做做 [BZOJ4025](https://www.lydsy.com/JudgeOnline/problem.php?id=4025)，题目是给一张图以及每条边的出现时间和消失时间，让你求每个时间段这张图是否是二分图。

对于每两个相邻的格子，我们都连上边，再根据每条边加入和删除的时候离线下来，然后 LCT 维护就行了。先说说修改，我们拆成四种，对于这个格子附近的 $4$ 个相邻的格子，相同颜色 $\operatorname{cut()}$，不同颜色 $\operatorname{link()}$，然后每次修改完之后把颜色翻过来，再加一个查询。维护肯定不能暴力判断，即使这题的数据范围小，考虑在每次进行一次修改的时候维护，在 $\operatorname{link()}$ 的时候，如果连边的两个节点在不同的块里，那么合并后连通块个数要 $-1$，在 $\operatorname{cut()}$ 的时候，如果这条边的两个节点仅靠这一条边连通，那么在断边的时候会使得连通块数量 $+1$，在操作完之后，要再减掉一个原先颜色的连通块个数，然后再加上翻转过后颜色的连通块个数。

【代码】：

```cpp
#include<bits/stdc++.h>
constexpr int maxn=210,maxt=maxn*maxn<<4,maxr=maxn*maxn<<3;
constexpr int maxq=1e4+10,maxb=maxq<<2,inf=__INT_MAX__;
constexpr int dx[]={0,-1,0,0,1},dy[]={0,0,-1,1,0};
int n,q,a,b,nx,ny,totn,cnt,col[maxn][maxn],cpy[maxn][maxn];
int opt1[maxq],opt2[maxq],res[2],ans[maxr];
// 快读快写板子
struct Query{
    int x,y,tme,dist,idx,col;
    bool opt; // 这里 opt 是 false 的就是同色的 cut 操作，true 即不同色的 link 操作
    inline friend bool operator<(register const Query&lhs,register const Query&rhs)_GLIBCXX_NOEXCEPT{
        return lhs.tme==rhs.tme?lhs.opt<rhs.opt:lhs.tme<rhs.tme;
    }
}qry[maxr];
inline int getEdge(register int b,register int e,register int u,register int v);
inline int getVertex(register int x,register int y);
namespace LinkCutTree{
    int chd[2][maxt],fa[maxt],mn[maxt],val[maxt],pos[maxt];
    int top,stk[maxr],blft[maxr],brgt[maxr];
    bool rev[maxt],exs[maxt];
    inline void clear(register int x){
        chd[0][x]=chd[1][x]=0;
        fa[x]=0;
        pos[x]=0;
        val[x]=mn[x]=inf;
        rev[x]=exs[x]=false;
    }
    inline bool nRoot(register int x){
        return chd[0][fa[x]]==x||chd[1][fa[x]]==x;
    }
    inline bool check(register int x){
        return chd[1][fa[x]]==x;
    }
    inline void reverse(register int x){
        std::swap(chd[0][x],chd[1][x]);
        rev[x]^=1;
    }
    inline void pushUp(register int x){
        mn[x]=val[x];
        pos[x]=x;
        if(chd[0][x])
            if(mn[chd[0][x]]<mn[x]){
                mn[x]=mn[chd[0][x]];
                pos[x]=pos[chd[0][x]];
            }
        if(chd[1][x])
            if(mn[chd[1][x]]<mn[x]){
                mn[x]=mn[chd[1][x]];
                pos[x]=pos[chd[1][x]];
            }
    }
    inline void pushDown(register int x){
        if(rev[x]){
            if(chd[0][x])
                reverse(chd[0][x]);
            if(chd[1][x])
                reverse(chd[1][x]);
            rev[x]=false;
        }
    }
    inline void rotate(register int x){
        register int y=fa[x],z=fa[y];
        register bool k=check(x);
        chd[k][y]=chd[!k][x];
        fa[chd[!k][x]]=y;
        if(nRoot(y))
            chd[check(y)][z]=x;
        fa[x]=z;
        chd[!k][x]=y;
        fa[y]=x;
        pushUp(y);
    }
    inline void pushTag(register int x){
        top=0;
        stk[++top]=x;
        while(nRoot(x)){
            x=fa[x];
            stk[++top]=x;
        }
        while(top)
            pushDown(stk[top--]);
    }
    inline void splay(register int x){
        register int y,z;
        pushTag(x);
        while(nRoot(x)){
            y=fa[x];
            z=fa[y];
            if(nRoot(y))
                rotate((check(x)==check(y))?y:x);
            rotate(x);
        }
        pushUp(x);
    }
    inline void access(register int x){
        for(register int y=0;x;x=fa[y=x]){
            splay(x);
            chd[1][x]=y;
            pushUp(x);
        }
    }
    inline void makeRoot(register int x){
        access(x);
        splay(x);
        reverse(x);
    }
    inline int findRoot(register int x){
        access(x);
        splay(x);
        while(chd[0][x]){
            pushDown(x);
            x=chd[0][x];
        }
        return x;
    }
    inline void split(register int x,register int y){
        makeRoot(x);
        access(y);
        splay(y);
    }
    inline void link(register int x,register int y){
        makeRoot(x);
        if(findRoot(y)!=x)
            fa[x]=y;
    }
    inline void cut(register int x,register int y){
        split(x,y);
        fa[x]=chd[0][y]=0;
        pushUp(y);
    }
    inline void updateVertex(register int p,register int clr){
        register int x=qry[p].x,y=qry[p].y,dist=qry[p].dist,idx=qry[p].idx;
        if(findRoot(y)==findRoot(x)){
            split(x,y);
            if(mn[y]>dist)
                return void();
            register int tmp=pos[y];
            cut(tmp,blft[tmp]);
            cut(tmp,brgt[tmp]);
            clear(tmp);
        }
        else
            res[clr]--;
        register int nx=idx+maxb;
        val[nx]=dist;
        exs[nx]=true;
        pos[nx]=nx;
        blft[nx]=x;
        brgt[nx]=y;
        link(nx,x);
        link(nx,y);
        pushUp(nx);
    }
    inline void deleteVertex(register int p){
        register int x=qry[p].x,y=qry[p].y,idx=qry[p].idx;
        cut(idx+maxb,x);
        cut(idx+maxb,y);
        exs[idx+maxb]=false;
    }
}
inline int getEdge(register int b,register int e,register int u,register int v){
    if(b==u){
        if(e>v)
            std::swap(e,v);
        return (b-1)*(n-1)+e;
    }
    else{
        if(b>u)
            std::swap(b,u);
        return (n-1)*n+(b-1)*n+e;
    }
}
inline int getVertex(register int x,register int y){
    return (x-1)*n+y;
}
signed main(){
    register int i,j;
    quickRead<int>(n);
    std::memset(ans,-1,sizeof(ans));
    for(i=1;i<=n;++i)
        for(j=1;j<=n;++j){
            quickRead<int>(col[i][j]);
            cpy[i][j]=col[i][j];
            res[col[i][j]]++;
        }
    for(i=1;i<=n;++i)
        for(j=1;j<=n;++j){
            a=getVertex(i,j);
            b=col[i][j];
            if(j!=n&&col[i][j+1]==col[i][j]){
                qry[++cnt].x=a;
                qry[cnt].y=a+1;
                qry[cnt].tme=0;
                qry[cnt].idx=getEdge(i,j,i,j+1);
                qry[cnt].opt=1;
                qry[cnt].col=b;
            }
            if(i!=n&&col[i+1][j]==col[i][j]){
                qry[++cnt].x=a;
                qry[cnt].y=a+n;
                qry[cnt].tme=0;
                qry[cnt].idx=getEdge(i,j,i+1,j);
                qry[cnt].opt=1;
                qry[cnt].col=b;
            }
        }
    quickRead<int>(q);
    for(i=1;i<=q;++i){
        quickRead<int,int>(opt1[i],opt2[i]);
        a=getVertex(opt1[i],opt2[i]);
        for(j=1;j<=4;++j){
            nx=opt1[i]+dx[j];
            ny=opt2[i]+dy[j];
            totn=getVertex(nx,ny);
            if(nx<=0||nx>n||ny<=0||ny>n)
                continue;
            if(cpy[opt1[i]][opt2[i]]==cpy[nx][ny]){
                qry[++cnt].x=a;
                qry[cnt].y=totn;
                qry[cnt].tme=i;
                qry[cnt].idx=getEdge(opt1[i],opt2[i],nx,ny);
                qry[cnt].opt=0;
            }
            else{
                qry[++cnt].x=a;
                qry[cnt].y=totn;
                qry[cnt].tme=i;
                qry[cnt].idx=getEdge(opt1[i],opt2[i],nx,ny);
                qry[cnt].opt=1;
            }
        }
        cpy[opt1[i]][opt2[i]]^=1;
    }
    std::sort(qry+1,qry+cnt+1);
    for(i=1;i<=cnt;++i)
        qry[i].dist=q+1;
    for(i=cnt;i>=1;--i){
        if(~ans[qry[i].idx])
            qry[i].dist=ans[qry[i].idx];
        ans[qry[i].idx]=qry[i].tme;
    }
    for(i=1;i<=maxb;++i)
        LinkCutTree::val[i]=inf;
    for(i=1;i<=cnt&&!qry[i].tme;++i)
        LinkCutTree::updateVertex(i,qry[i].col);
    for(j=1;j<=q;++j){
        a=col[opt1[j]][opt2[j]];
        for(;i<=cnt&&qry[i].tme<=j;++i)
            if(!qry[i].opt){
                if(!LinkCutTree::exs[qry[i].idx+maxb])
                    continue;
                LinkCutTree::deleteVertex(i);
                ++res[a];
            }
            else
                LinkCutTree::updateVertex(i,!a);
        --res[a];
        ++res[!a];
        col[opt1[j]][opt2[j]]^=1;
        quickWrite<int,char,int,char>(res[1],' ',res[0],'\n');
    }
    return 0;
}
```

复杂度是 $O(nm \log n)$，有 LCT 的常数。此外还有一个做法是线段树分治+可撤销并查集，不优化是 $\log^2n$ 的，代码比 LCT 短多了，而且很有可能能跑过 LCT。
