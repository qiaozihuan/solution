## 前言

原来最后一步不是卡常啊。

这题比较好玩。

## Solution

接下来将会有一坨式子出现。

$$
f(l,r)=\sum^{a_l}_{b_1=1}\sum^{a_{l+1}}_{b_2=1}\sum^{a_{l+2}}_{b_3=1}\dots\sum^{a_{r}}_{b_{r-l+1}=1} [\gcd(b_1,b_2,b_3,\dots,b_{r-l+1})=1]
$$

$$
f(l,r)=\sum^{a_l}_{b_1=1}\sum^{a_{l+1}}_{b_2=1}\sum^{a_{l+2}}_{b_3=1}\dots\sum^{a_{r}}_{b_{r-l+1}=1} \sum\limits_{d\mid \gcd(b_1,b_2,b_3,\dots,b_{r-l+1})} \mu(d)
$$

$$
f(l,r)=\sum\limits_{d=1}^{V} \sum^{a_l}_{b_1=1}\sum^{a_{l+1}}_{b_2=1}\sum^{a_{l+2}}_{b_3=1}\dots\sum^{a_{r}}_{b_{r-l+1}=1} [d\mid \gcd(b_1,b_2,b_3,\dots,b_{r-l+1})] \mu(d)
$$  

$$
f(l,r)=\sum\limits_{d=1}^{V} \sum\limits_{b_1=1}^{a_l/d}\sum\limits_{b_2=1}^{a_{l+1}/d}\sum\limits_{b_3=1}^{a_{l+2}/d}\dots\sum\limits_{b_{r-l+1}=1}^{a_{r}/d} \mu(d)
$$

$$
f(l,r)=\sum\limits_{d=1}^{V} \mu(d) \prod\limits_{i=l}^{r} \left\lfloor\frac{a_i}{d} \right\rfloor
$$

$$
\mathrm{Ans} = \sum\limits_{1\le l\le r\le n} \sum\limits_{d=1}^{V} \mu(d) \prod\limits_{i=l}^{r} \left\lfloor\frac{a_i}{d} \right\rfloor
$$

$$
\mathrm{Ans} = \sum\limits_{d=1}^{V} \mu(d) \sum\limits_{1\le l\le r\le n} \prod\limits_{i=l}^{r} \left\lfloor\frac{a_i}{d} \right\rfloor
$$

你发现后面这一半可以直接用线段树来维护。

然后你就做到了 $O(n\sqrt V\log n)$。

### Code

:::info[代码]
```cpp
#include<bits/stdc++.h>
#define inf 0x3f3f3f3f
#define infll 0x3f3f3f3f3f3f3f3fll
#define uint unsigned int
#define ulong unsigned long
using namespace std;

static const uint mod=998244353;

static inline uint add(uint x,uint y){return (x+y>=mod?x+y-mod:x+y);}
static inline void cadd(uint &x,uint y){x=add(x,y);}

static inline uint sub(uint x,uint y){return (x>=y?x-y:x+mod-y);}
static inline void csub(uint &x,uint y){x=sub(x,y);}

static inline uint mul(uint x,uint y){return (uint)(1ull*x*y%mod);}

bool isprime[70010];
vector<int> primes;
int mu[70010];

void sieve(int n){
    for(int i=2;i<=n;i++) isprime[i]=true;
    mu[1]=1;
    for(int i=2;i<=n;i++){
        if(isprime[i]) primes.push_back(i),mu[i]=-1;
        for(int p:primes){
            if(i*p>n) break;
            isprime[i*p]=false;
            if(i%p==0) break;
            mu[i*p]=-mu[i];
        }
    }
}

struct info{
    uint prod,v,vl,vr;
    info(){}
    info(uint _prod,uint _v,uint _vl,uint _vr):prod(_prod),v(_v),vl(_vl),vr(_vr){}  
    friend info operator+(const info &x,const info &y){
        return {mul(x.prod,y.prod),add(add(x.v,y.v),mul(x.vr,y.vl)),add(x.vl,mul(y.vl,x.prod)),add(mul(x.vr,y.prod),y.vr)};
    }
};

info t[280010];
int tpos[280010];

static inline void pushup(int p){
    t[p]=(t[p<<1]+t[p<<1|1]);
}

void build(int l,int r,int p){
    if(l==r) return tpos[l]=p,void();
    int mid=(l+r)>>1;
    build(l,mid,p<<1),build(mid+1,r,p<<1|1);
}

static inline void assign(int x,uint v){
    int p=tpos[x];
    t[p]={v,v,v,v},p>>=1;
    while(p) pushup(p),p>>=1;
}

int n,V;
int a[70010];

vector<int> apr[70010],mdf[70010];

int main(){
    cin.tie(0)->sync_with_stdio(false);
    
    sieve(70000);

    cin>>n;
    for(int i=1;i<=n;i++) cin>>a[i],V=max(V,a[i]),apr[a[i]].push_back(i);

    for(int v=1;v<=V;v++){
        for(int d=1;d<=v;){
            int fac=v/d,dr=v/fac;
            mdf[d].push_back(v),d=dr+1;
        }mdf[v+1].push_back(v);
    }build(1,n,1);
    
    uint ans=0;
    for(int d=1;d<=V;d++){
        for(uint v:mdf[d]) for(int id:apr[v]) assign(id,v/d);
        if(mu[d]==1) cadd(ans,t[1].v);
        if(mu[d]==-1) csub(ans,t[1].v);
    }
    cout<<ans<<"\n";
    
    # ifdef KarmaticEnding
    cerr<<"\n\033[1;38;2;234;200;225mUsed time: "<<clock()*1.0l/CLOCKS_PER_SEC<<"s.\033[0m\n";
    # endif
    return 0;
}
```
:::

---

卡不过去。

注意到 $d$ 很小的时候线段树会有非常多的修改。

考虑对 $d$ 阈值分治，取为 $B$。

对于 $d\le B$，我们可以直接扫一遍整个序列得到后面的式子，这个是简单的。

对于 $d> B$，我们仍使用上面的线段树维护。

这样做的复杂度大概是 $O(nB+\dfrac{nV}{B}\log n)$。

取 $B=\sqrt {V\log n}$，大概 $1200$ 左右，不卡常都能冲过去。

## Code

:::success[代码]
```cpp
#include<bits/stdc++.h>
#define inf 0x3f3f3f3f
#define infll 0x3f3f3f3f3f3f3f3fll
#define uint unsigned int
#define ulong unsigned long
using namespace std;

static const uint mod=998244353;

static inline uint add(uint x,uint y){return (x+y>=mod?x+y-mod:x+y);}
static inline void cadd(uint &x,uint y){x=add(x,y);}

static inline uint sub(uint x,uint y){return (x>=y?x-y:x+mod-y);}
static inline void csub(uint &x,uint y){x=sub(x,y);}

static inline uint mul(uint x,uint y){return (uint)(1ull*x*y%mod);}
static inline void cmul(uint &x,uint y){x=mul(x,y);}

bool isprime[70010];
vector<int> primes;
int mu[70010];

void sieve(int n){
    for(int i=2;i<=n;i++) isprime[i]=true;
    mu[1]=1;
    for(int i=2;i<=n;i++){
        if(isprime[i]) primes.push_back(i),mu[i]=-1;
        for(int p:primes){
            if(i*p>n) break;
            isprime[i*p]=false;
            if(i%p==0) break;
            mu[i*p]=-mu[i];
        }
    }
}

struct info{
    uint prod,v,vl,vr;
    info(){}
    info(uint _prod,uint _v,uint _vl,uint _vr):prod(_prod),v(_v),vl(_vl),vr(_vr){}  
    friend info operator+(const info &x,const info &y){
        return {mul(x.prod,y.prod),add(add(x.v,y.v),mul(x.vr,y.vl)),add(x.vl,mul(y.vl,x.prod)),add(mul(x.vr,y.prod),y.vr)};
    }
};

info t[280010];
int tpos[280010];

static inline void pushup(int p){
    t[p]=(t[p<<1]+t[p<<1|1]);
}

void build(int l,int r,int *a,uint d,int p){
    if(l==r) return tpos[l]=p,t[p]={a[l]/d,a[l]/d,a[l]/d,a[l]/d},void();
    int mid=(l+r)>>1;
    build(l,mid,a,d,p<<1),build(mid+1,r,a,d,p<<1|1);
    pushup(p);
}

static inline void assign(int x,uint v){
    int p=tpos[x];
    t[p]={v,v,v,v},p>>=1;
    while(p) pushup(p),p>>=1;
}

int n,V;
int a[70010];

vector<int> apr[70010],mdf[70010];

const int B=1200;

int main(){
    cin.tie(0)->sync_with_stdio(false);
    
    sieve(70000);

    cin>>n;
    for(int i=1;i<=n;i++) cin>>a[i],V=max(V,a[i]),apr[a[i]].push_back(i);

    for(int v=1;v<=V;v++){
        for(int d=1;d<=v;){
            int fac=v/d,dr=v/fac;
            mdf[d].push_back(v),d=dr+1;
        }mdf[v+1].push_back(v);
    }

    uint ans=0;
    for(int d=1;d<=B;d++) if(mu[d]){
        uint suf=0,sum=0;
        for(int i=1;i<=n;i++){
            suf=mul(add(suf,1),a[i]/d);
            cadd(sum,suf);
        }
        if(mu[d]==1) cadd(ans,sum);
        if(mu[d]==-1) csub(ans,sum);
    }

    build(1,n,a,B,1);
    for(int d=B+1;d<=V;d++){
        for(uint v:mdf[d]) for(int id:apr[v]) assign(id,v/d);
        if(mu[d]==1) cadd(ans,t[1].v);
        if(mu[d]==-1) csub(ans,t[1].v);
    }
    cout<<ans<<"\n";
    
    # ifdef KarmaticEnding
    cerr<<"\n\033[1;38;2;234;200;225mUsed time: "<<clock()*1.0l/CLOCKS_PER_SEC<<"s.\033[0m\n";
    # endif
    return 0;
}
```
:::
