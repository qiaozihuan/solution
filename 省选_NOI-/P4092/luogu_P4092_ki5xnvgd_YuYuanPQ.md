看一眼题目加上数据范围，显然是可以用树剖的。\
笔者在这里就不讲树剖了，不会的先去学一下吧。

---
这个询问并不像平时做的题那样，可以不用思考直接套用线段树。

但我们可以转化一下：\
因为直接搞不行，那换种思路。经过计算可以发现，$\mathcal{O}(Q\log^2N)$ 的算法是可以过的。我们考虑二分。
- 操作 $1$ 转化为单点赋值为 $1$。
- 操作 $2$ 转化为区间查询。\
这里的操作 $2$ 的转化比较妙：在树剖一条条链往根节点跳的时候，我们可以对每条经过的链进行二分。二分什么呢？显然，从一条链的深度最深的点往链头这段区间的“后缀和”是递增的，那么我们就能对后缀和进行二分了。如果二分到的区间 $[mid,r]$ 的和 $\geq 1$，就让 $l=mid+1$，往右边找。否则往左边找。

注意：
1. 在对当前链二分之前，可以先判断当前链的区间和是否 $\geq 1$（也许能节省一点时间？）。当然了，不这么打也行。
2. 找到就直接返回结果，因为求的是最近的打了标记的祖先。

（独立切的题，开心）

## Code
```cpp
//my_sol
#include<bits/stdc++.h>

typedef int IT;
typedef long long LL;
typedef __int128 int128;
typedef double DB;
typedef long double LDB;

#define pb push_back
#define fst first
#define sec second
#define psh push
#define mkp make_pair
#define PII pair<IT,IT>
#define PLI pair<LL,IT>
#define lowbit(x) ((x)&(-x))
using namespace std;

const int N=1e5+10,ES=N<<1;

int n,Q;
char st[5];

int ecnt,head[N],nxt[ES],to[ES];
void add(int x,int y){
    nxt[++ecnt]=head[x];
    head[x]=ecnt;
    to[ecnt]=y;
    return;
}

int dep[N],fa[N],siz[N],son[N];
void dfs1(int x,int fth){
    dep[x]=dep[fth]+1;
    fa[x]=fth;
    siz[x]=1;
    for(int i=head[x];i;i=nxt[i]){
        int y=to[i];
        if(y==fth) continue;
        dfs1(y,x);
        siz[x]+=siz[y];
        if(siz[y]>siz[son[x]])
            son[x]=y;
    }
}
int top[N];
int id[N],idx;
int pt[N];
void dfs2(int x,int ntop){
    top[x]=ntop;
    id[x]=++idx;
    pt[idx]=x;
    if(!son[x]) return;
    dfs2(son[x],ntop);
    for(int i=head[x];i;i=nxt[i]){
        int y=to[i];
        if(y!=fa[x]&&y!=son[x])
            dfs2(y,y);
    }
}

struct Seg_Tree{
    int sum;
}t[N<<2];
void pushup(int rt){
    t[rt].sum=t[rt<<1].sum+t[rt<<1|1].sum;
    return;
}
void modify(int rt,int l,int r,int qx,int v){
    if(qx<l||r<qx) return;
    if(l==r){
        if(l==qx) t[rt].sum=v;
        return;
    }
    int mid=(l+r)>>1;
    modify(rt<<1,l,mid,qx,v);
    modify(rt<<1|1,mid+1,r,qx,v);
    pushup(rt);
    return;
}
int query(int rt,int l,int r,int ql,int qr){
    if(r<ql||qr<l) return 0;
    if(ql<=l&&r<=qr) return t[rt].sum;
    int mid=(l+r)>>1;
    return query(rt<<1,l,mid,ql,qr)+
        query(rt<<1|1,mid+1,r,ql,qr);
}

int erfen(int x,int y){
    int l=id[x],r=id[y];
    int res=0;
    if(query(1,1,n,l,r)==0) return -1;
    while(l<=r){
        int mid=(l+r)>>1;
        if(query(1,1,n,mid,r)!=0) l=mid+1,res=mid;
        else r=mid-1;
    }
    return pt[res];
}
int SP_query(int x,int y){
    while(top[x]!=top[y]){
        if(dep[top[x]<dep[top[y]]]) swap(x,y);
        int s=erfen(top[x],x);
        if(s!=-1) return s;
        x=fa[top[x]];
    }
    if(dep[x]>dep[y]) swap(x,y);
    int s=erfen(x,y);
    if(s!=-1) return s;
}

int main(){
    scanf("%d%d",&n,&Q);
    for(int i=1;i<n;i++){
        int u,v;
        scanf("%d%d",&u,&v);
        add(u,v);
    }

    dfs1(1,0);
    dfs2(1,1);
    modify(1,1,n,id[1],1);

    while(Q--){
        int x;
        scanf("%s%d",st,&x);
        if(st[0]=='C'){
            modify(1,1,n,id[x],1);
        }
        else{
            printf("%d\n",SP_query(1,x));
        }
    }
    return 0;
}
```
