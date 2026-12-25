答案可能很大，不好直接维护。注意到对于一个值域区间 $[L,R]$，其价值为 $x$，$\forall a_1,a_2,a_1+a_2=x$，总能找到 $x \in [L,R]$，满足 $[L,x],[x,R]$ 的价值分别为 $a_1,a_2$。即对于最终答案的一个乘数 $x$，我们可以将其分解成两个更小的乘数。  

注意到 $a_1,a_2$ 尽量相等时，$a_1a_2$ 最大。即对于 $(\dfrac{x}{2})^2 \geq x$，即 $x \geq 4$ 的乘数，我们都能将其向下分解。**所以最终答案的乘数中只有若干 $2$ 或 $3$**。  

我们希望对每个值域区间的右端点 $r$，求出最大的左端点 $l$，满足 $[l,r]$ 的权值为 $2$（或 $3$）。显然可以双指针。  

问题是如何除了值域加入/删除一个数 $x$ 对序列区间的影响。

注意到对于序列区间，如果相互包含，被包含的区间是无效的。所以**序列区间的右端点随左端点严格递增**。  

将序列按左端点排序，那么在值域上加入/删除一个数 $x$ 能影响的序列区间是一段区间，可以线段树二分求出。  

所以加入/删除一个数变成区间加，然后查询最大值，也用线段树维护。  

定义 $f_{i}$ 表示右端点小于等于 $i$ 的区间乘积的最大值。剩下的问题是，如何比较两个 $2^{x1}3^{y1},2^{x2}3^{y2}$ 的大小。注意到问题可以被转化成比较 $2^x,3^y$ 之间的大小。两边取对数，问题变成比较 $x,y\log_{2}3$ 的大小。  

时间复杂度 $O(n \log n)$。

代码实现得不好，跑得很慢：

```cpp
#include <cstdio>
#include <cstdlib>
#include <cctype>
#include <cmath>
#include <algorithm>
#define FOR(i,a,b) for(int i = (a);i <= (b);++i)
#define REP(i,a,b) for(int i = (a);i >= (b);--i)
#define ld long double
static char stkk[200];
template<typename T>inline void output(T x){
    if(!x)return putchar('0'),void();
    if(x<0)x = ~x+1,putchar('-');
    int top = 0;
    for(;x;stkk[++top]=x%10^48,x/=10);
    for(;top;putchar(stkk[top--]));
}
template<typename T>inline void readx(T &x){
    x = 0;int y = 1;char c = getchar();
    for(;c<48||c>58;c = getchar())if(c=='-')y = -1;
    for(;c>=48&&c<=58;c = getchar())x = (x<<1)+(x<<3)+(c^48);
    x *= y;
}
const int N = 3e5+10,mo = 998244353;
const ld eps = 1e-12,K = ((ld)std::log((ld)3))/((ld)std::log((ld)2));
static int n,m,a[N],pos[N];
static int r[N],mxr;
static int tpl[N],tpr[N];
struct D0{
    #define ls (x<<1)
    #define rs (x<<1|1)
    #define mid ((l+r)>>1)
    int mxr[N<<2];
    int mxv[N<<2],ad[N<<2];
    inline void pushup(int x){
        mxv[x] = std::max(mxv[ls],mxv[rs]);
    }
    void bd(int x,int l,int r,int *R){
        mxv[x] = ad[x] = 0;
        if(l==r)return mxr[x]=R[l],void();
        bd(ls,l,mid,R),bd(rs,mid+1,r,R);
        mxr[x] = std::max(mxr[ls],mxr[rs]);
    }
    inline void add_ad(int x,int d){
        ad[x]+=d,mxv[x]+=d;
    }
    inline void pushdown(int x){
        if(ad[x])add_ad(ls,ad[x]),add_ad(rs,ad[x]),ad[x] = 0;
    }
    void my_ad(int x,int l,int r,int pl,int pr,int d){
        if(r<pl||l>pr)return;
        if(pl<=l&&r<=pr)return add_ad(x,d),void();
        pushdown(x);
        my_ad(ls,l,mid,pl,pr,d),my_ad(rs,mid+1,r,pl,pr,d);
        pushup(x);
    }
    int qy_r(int x,int l,int r,int v){//most left mxr >= v
        if(l==r)return l;
        if(mxr[ls]>=v)return qy_r(ls,l,mid,v);
        return qy_r(rs,mid+1,r,v);
    }
    int qy_mx(){
        return mxv[1];
    }
    #undef ls
    #undef rs
    #undef mid
}t0;
inline bool renew_dl(int x,int v){
    if(tpl[x]<=tpr[x])t0.my_ad(1,1,n,tpl[x],tpr[x],-1);
    return t0.qy_mx()>=v;
}
inline void ad_p(int x){
    if(tpl[x]<=tpr[x])t0.my_ad(1,1,n,tpl[x],tpr[x],1);
}
inline void get(int v,int *L){
    t0.bd(1,1,n,r);
    for(int i = 1,j = 1;i <= n;++i){
        tpr[i] = pos[i];
        tpl[i] = mxr>=pos[i]?t0.qy_r(1,1,n,pos[i]):n+1;
        ad_p(i);
        while(1){
            if(renew_dl(j,v))++j;
            else {ad_p(j);break;}
        }
        if(t0.qy_mx()>=v)L[i] = j;
    }
}
inline int sgn(ld x){
    return std::fabs(x)<=eps?0:x<0?-1:1;
}
static int L[2][N];
struct node{
    int x,y;
    bool operator<(const node& A)const{
        if(x>=A.x&&y>=A.y)return 0;
        if(x<A.x&&y<A.y)return 1;
        int p0 = x-A.x,p1 = y-A.y;
        if(p0<0){
            p0 = ~p0+1;
            return sgn((ld)p1*K-p0)<0;
        }
        else if(p1<0){
            p1 = ~p1+1;
            return sgn(p0-(ld)p1*K)<0;
        }
        else puts("cmp_err"),exit(0);
    }
}f[N];
inline void ckmax(node &x,node y){
    if(x<y)x = y;
}
inline void dp(){
    node tmp;int t;
    FOR(i,1,n){
        f[i] = f[i-1];
        if((t=L[0][i])){
            tmp = f[t-1];
            ++tmp.x;
            ckmax(f[i],tmp);
        }
        if((t=L[1][i])){
            tmp = f[t-1];
            ++tmp.y;
            ckmax(f[i],tmp);
        }
    }
}
signed main(){
    //file
    //rd
    readx(n),readx(m);
    FOR(i,1,n)readx(a[i]),pos[a[i]] = i;
    int tl,tr;
    FOR(i,1,m){
        readx(tl),readx(tr);
        if(r[tl]<tr)r[tl] = tr;
    }
    FOR(i,1,n){
        if(r[i]<=mxr)r[i] = 0;
        else mxr = r[i];
    }
    //get _{2/3}
    get(2,L[0]),get(3,L[1]);
    //dp
    dp();
    //output
    int ans = 1;
    FOR(i,1,f[n].x)ans = ans*2ll%mo;
    FOR(i,1,f[n].y)ans = ans*3ll%mo;
    output(ans),putchar(10);
    return 0;
}
```
