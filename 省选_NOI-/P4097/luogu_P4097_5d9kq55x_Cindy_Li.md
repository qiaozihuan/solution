李超线段树：用于维护平面上的一次函数，支持在线插入 & 求单点最大值（编号）。

-------------------

### 插入

现在要加入一个一次函数 $f(x)=kx+b$，定义域 $[s,t]$。

*注意：当线段垂直于 $x$ 轴时，应插入定义域为 $[x,x]$ 的一次函数 $f(x)=0\cdot x+y_1$。*

考虑某个被 $f$ 完全覆盖的节点 $x$，区间 $[l,r]$。

标记 $tg_x$ 代表可更新本区间**超过一半**的线段编号。

1. 如果该区间还没有标记，直接标记为 $f$ 即可。
2. 如果已经有标记了，根据定义，需要分类下传标记。

![](https://oi-wiki.org/ds/images/li-chao-tree-1.png)

如图，按 $f$ 取值是否大于 $tg_x$，可以分出两个子区间。
- 一定有一个子区间**超过一半**，将 $tg_x$ 更新为这个子区间对应的较大值。
- 对于另一个**被左/右区间完全包含**的子区间，可以直接递归下传标记。

显然这样做是不会漏掉任何线段的。

具体实现考虑 $l,mid,r$ 三个点处的取值，分类讨论。

实现：
```c++
const double eps=1e-9;
inline int cmp(double x,double y){
    if(x-y>eps) return 1;
    if(y-x>eps) return -1;
    return 0;
}

//...

void updtg(int x,int l,int r,int id){
    if(!tg[x]) return tg[x]=id,void();
    int mid=(l+r)>>1;
    int fmid=cmp(calc(mid,id),calc(mid,tg[x]));
    if(fmid==1 || (!fmid && id<tg[x])) swap(id,tg[x]);
    int fl=cmp(calc(l,id),calc(l,tg[x])),fr=cmp(calc(r,id),calc(r,tg[x]));
    if(fl==1 || (!fl && id<tg[x])) updtg(ls[x],l,mid,id);
    if(fr==1 || (!fr && id<tg[x])) updtg(rs[x],mid+1,r,id);
}
void ins(int x,int l,int r,int s,int t,int id){
    if(l>=s && r<=t) return updtg(x,l,r,id);
    int mid=(l+r)>>1;
    if(s<=mid) ins(ls[x],l,mid,s,t,id);
    if(t>mid) ins(rs[x],mid+1,r,s,t,id);
}
```

### 查询

显然，根据标记的定义，所有包含 $p$ 的线段树节点中，一定有一个的 $tg_x$ 是在 $p$ 处取值最大的线段。

故可以直接递归比较得出答案。

实现：
```c++
Pdi que(int x,int l,int r,int p){
    Pdi res=(Pdi){calc(p,tg[x]),tg[x]};
    if(l==r) return res;
    int mid=(l+r)>>1;
    if(p<=mid) return pmax(res,que(ls[x],l,mid,p));
    return pmax(res,que(rs[x],mid+1,r,p));
}
```

-----------------

### 时间复杂度

查询显然是 $O(\log n)$ 的。

插入时，原线段拆分成 $O(\log n)$ 个区间，每个区间需要 $O(\log n)$ 时间递归下传，总复杂度 $O(\log^2 n)$。

---------

完整代码；

```c++
#include<bits/stdc++.h>
using namespace std;
#define rep(i,x,y) for(int i=x;i<=y;i++)
#define per(i,x,y) for(int i=x;i>=y;i--)
#define REPG(i,g,x) for(int i=g.head[x];~i;i=g.edge[i].nxt)
#define LL long long
#define y1 yyyyyy

template<class T>
inline void read(T &x){
    T s=0,f=1;char c=getchar();
    for(;!isdigit(c);c=getchar()) if(c=='-') f=-1;
    for(;isdigit(c);c=getchar()) s=s*10+c-'0';
    x=s*f;
}

const int N=1e5+5;
const double eps=1e-9;
inline int cmp(double a,double b){
    if(a-b>eps) return 1;
    if(b-a>eps) return -1;
    return 0;
}
struct line{
    double k;
    double b;
    int l,r;
    inline void init(int x0,int y0,int x1,int y1){
        if(x0==x1) k=0,b=max(y0,y1);
        else k=1.0*(y1-y0)/(x1-x0),b=y0-x0*k;
        l=min(x0,x1),r=max(x0,x1);
    }
}ln[N];
int cnt;
inline double calc(int id,int x){
    if(id==0) return 0;
    return ln[id].k*x+ln[id].b;
}
struct Pdi{
    double first;
    int second;
};
Pdi pmax(Pdi a,Pdi b){
    if(cmp(a.first,b.first)!=0) 
        return (cmp(a.first,b.first)==1?a:b);
    return (a.second<b.second?a:b);
}

namespace ST{
    int tot;
    int ls[N],rs[N];
    int tg[N];//mid max

    int build(int l,int r){
        int x=++tot;
        if(l==r) return x;
        int mid=(l+r)>>1;
        ls[x]=build(l,mid);
        rs[x]=build(mid+1,r);
        return x;
    }

    void updtg(int x,int l,int r,int id){
        int mid=(l+r)>>1;
        int fmid=cmp(calc(id,mid),calc(tg[x],mid));//if id better?
        if(fmid==1 || (!fmid && id<tg[x])) swap(id,tg[x]);
        int fl=cmp(calc(id,l),calc(tg[x],l)),fr=cmp(calc(id,r),calc(tg[x],r));
        if(fl==1 || (!fl && id<tg[x])) updtg(ls[x],l,mid,id);
        if(fr==1 || (!fr && id<tg[x])) updtg(rs[x],mid+1,r,id);
    }
    void upd(int x,int l,int r,int s,int t,int id){
        if(l>=s && r<=t) return updtg(x,l,r,id);
        int mid=(l+r)>>1;
        if(s<=mid) upd(ls[x],l,mid,s,t,id);
        if(t>mid) upd(rs[x],mid+1,r,s,t,id);
    }

    inline Pdi que(int x,int l,int r,int p){
        if(r<p || p<l) return (Pdi){0,0};
        int mid=(l+r)>>1;
        double res=calc(tg[x],p);
        if(l==r) return (Pdi){res,tg[x]};
        return pmax((Pdi){res,tg[x]},pmax(que(ls[x],l,mid,p),que(rs[x],mid+1,r,p)));
    }
}
int n;
const int mod1=39989;
const int mod2=1e9+1;
int lstans;
int r1(int x){
    return (x+lstans-1+mod1)%mod1+1;
}
int r2(int y){
    return (y+lstans-1+mod2)%mod2+1;
}

int main(){
    ST::build(1,mod1+1);
    read(n);
    while(n--){
        int op;
        read(op);
        if(op==0){
            int k;read(k);
            int res=ST::que(1,1,mod1+1,r1(k)).second;
            printf("%d\n",res);
            lstans=res;
        }
        else{
            int x0,y0,x1,y1;
            read(x0),read(y0),read(x1),read(y1);
            ln[++cnt].init(r1(x0),r2(y0),r1(x1),r2(y1));
            ST::upd(1,1,mod1+1,ln[cnt].l,ln[cnt].r,cnt);
        }
    }
    return 0;
}
```
