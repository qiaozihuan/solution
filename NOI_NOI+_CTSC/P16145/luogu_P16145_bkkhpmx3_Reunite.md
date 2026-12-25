~~为什么你们做法都这么牛啊。~~

考虑 dp，先离散化一下，设 $f_{u,i}$ 为 $u$ 子树内最多选到值为 $i$ 的最大选点数，转移为：

$$f_{u,i}=\sum_{v\in son_u}f_{v,i}$$

$$f_{u,a_u}=\max\{\sum_{v\in son_u}f_{v,a_u},1+\sum_{v\in son_u}f_{v,a_u-1} \}$$

考虑优化，第一反应是线段树合并，但是想了一会感觉有的地方有点问题，考虑更朴素的启发式合并。先考虑合并两棵广义上的子树，看似需要写很多后缀加 $\max$ 的操作，但不需要，注意到 dp 值是单调不降的，且形成若干连续段，端点一定为子树中的值，可以暴力提取出小子树内所有的值，在线段树上查出 dp 值，然后排序去重，对于每一个连续段对位加即可。

现在还得加上 $u$ 这个点的决策，合并完所有子树后，设 $x=1+f_{u,a_u-1},y=f_{u,a_u}$，这里的 $f$ 是没有加入 $u$ 影响的。看似我们需要后缀对 $x$ 取 $\max$ 或者找出所有要修改的段，实际上不需要，我们注意到一个性质：如果 $x>y$ 那么一定有 $x=y+1$，因为前面说了 dp 值单调不降，$f_{u,a_u}\geq f_{u,a_u-1}$。也就是说我们至多只需要对一个区间进行区间 $+1$ 即可。

启发式合并带上线段树就是 $2$ 个 $\log$ 了，几个地方可以优化但不能改变瓶颈，懒的写了，总共就是 $O(n\log_2^2 n)$。

```cpp
#include <cstdio>
#include <cstring>
#include <algorithm>
#include <vector>
using namespace std;

int n,m,tot,dfs_clock;
int a[200005];
int b[200005];
int rt[200005];
int nfd[200005];
int dfn[200005];
int lc[16000005];
int rc[16000005];
int tg[16000005];
vector <int> g[200005];
pair <int,int> F[200005];

inline void in(int &n){
    n=0;
    char c=getchar();
    while(c<'0' || c>'9') c=getchar();
    while(c>='0'&&c<='9') n=n*10+c-'0',c=getchar();
    return ;
}

inline int qry(int u,int l,int r,int k){
    if(!u) return 0;
    if(l==r) return tg[u];
    int mid=(l+r)>>1;
    if(k<=mid) return tg[u]+qry(lc[u],l,mid,k);
    else return tg[u]+qry(rc[u],mid+1,r,k);
}

inline void add(int &u,int l,int r,int L,int R,int x){
    if(!u) u=++tot;
    if(L<=l&&r<=R){tg[u]+=x;return ;}
    int mid=(l+r)>>1;
    if(L<=mid) add(lc[u],l,mid,L,R,x);
    if(R>mid) add(rc[u],mid+1,r,L,R,x);
    return ;
}

inline void Merge(int u,int v,int l,int r,int L,int R){
    if(!rt[u]){rt[u]=rt[v];return ;}
    int A=rt[u],B=rt[v];
    if(R-L>r-l) swap(A,B),swap(l,L),swap(r,R);
    int n=0;
    for(int i=L;i<=R;i++) F[++n]={a[nfd[i]],qry(B,1,m,a[nfd[i]])};
    sort(F+1,F+1+n);
    n=unique(F+1,F+1+n)-F-1;
    F[n+1]={m+1,1e9};
    for(int i=1;i<=n;i++){
        int j=i;
        while(j<=n&&F[i].second==F[j].second) j++;
        add(A,1,m,F[i].first,F[j].first-1,F[i].second);
        i=j-1;
    }
    rt[u]=A;
    return ;
}

inline void dfs(int u){
    dfn[u]=++dfs_clock;
    nfd[dfs_clock]=u;
    if(g[u].empty()){
        add(rt[u],1,m,a[u],m,1);
        return ;
    }
    for(int v:g[u]){
        dfs(v);
        Merge(u,v,dfn[u]+1,dfn[v]-1,dfn[v],dfs_clock);
    }
    int x=a[u]==1?0:qry(rt[u],1,m,a[u]-1);
    int y=qry(rt[u],1,m,a[u]);
    x++;
    if(y<x){
        int l=a[u],r=m,mid,pos=a[u];
        while(l<=r){
            mid=(l+r)>>1;
            int z=qry(rt[u],1,m,mid);
            if(z==y) pos=mid,l=mid+1;
            else r=mid-1;
        }
        add(rt[u],1,m,a[u],pos,x-y);
    }
    return ;
}

int main(){
    in(n);
    for(int i=1;i<=n;i++){
        in(a[i]),in(b[0]);
        g[b[0]].push_back(i);
        b[i]=a[i];
    }
    sort(b+1,b+1+n);
    m=unique(b+1,b+1+n)-b-1;
    for(int i=1;i<=n;i++) a[i]=lower_bound(b+1,b+1+m,a[i])-b;
    dfs(1);
    printf("%d\n",qry(rt[1],1,m,m));

    return 0;
}
```
