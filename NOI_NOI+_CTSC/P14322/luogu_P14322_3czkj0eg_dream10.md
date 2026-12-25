基本和官方题解一样，附上代码供参考。

## Hints

同余有什么充要的刻画吗？

可不可以再离线一次？

## Solution


### Step 1
$b_i \equiv x(\bmod \max a_i)\leftrightarrow \max a_i\mid b_i-x$


### Step 2
离线询问，对 $l$ 从大到小扫描线，用单调栈维护 $\max a_i$，对于每个 $\max a_i$ 相同的连续段对于每个询问涉及连续的 $\max a_i$ 段，还有零散的一个区间，需要计算 $\sum [\max a_i|b_i-x]$。忽略和式的计算达到 $O((n+q)\log n)$

### Step 3

很精妙的一点 $\sum [\max a_i|b_i-x]$ 不好计算，于是在计算过程中将这个值的计算再次离线。差分之后，按照 $i$ 从小到大加入 $i$ ，维护每个 $y$ 的 $\sum [y \mid b_i-x]$，复杂度 $O(n\tau(n))$。

### Step 4

这题卡空间，于是需要把所有 vector 换成数组，善于利用内存池管理。

因为静态空间好测量，减少 vector 等动态空间的使用对应试也有好处。


```
#include<bits/stdc++.h>
using namespace std;
template<typename T>
void read(T &a){
    #define gc getchar()
    char c;a=0;int f=1;
    while(!isdigit(c=gc))if(c=='-')f=-1;
    do a=a*10+c-'0';
    while(isdigit(c=gc));
    a*=f;
}
template<typename T>
void write(T a){
    if(a<0)putchar('-'),a=-a;
    if(a>=10)write(a/10);
    putchar('0'+a%10);
}
char GC(){
    char c=getchar();
    while(c<=32)c=getchar();
    return c;
}
template<typename T>
void chmin(T &x,T y){if(x>y)x=y;}
template<typename T>
void chmax(T &x,T y){if(x<y)x=y;}
typedef long long ll;
typedef long double ld;
typedef unsigned long long ull;
typedef unsigned int ui;
typedef pair<int,int> PII;
typedef pair<ll,int> PLI;
typedef __int128 lll;
mt19937 rng(chrono::system_clock::now().time_since_epoch().count());
int RRand(int n){return (ull)rng()*n>>32;}
int RRand(int l,int r){return l+RRand(r-l+1);}
bool bg_memory;
chrono::_V2::system_clock::time_point bg_clock,en_clock;
namespace GENSOKYO{
void gskinit(){
}
int n,m,x;
const int MAXN=1000010;
int a[MAXN],b[MAXN],qr[MAXN];
int cntD[MAXN];
int D[14000010],*Dpt;
int *d[MAXN];
int stk[MAXN],stkv[MAXN];int tp;
namespace FWK{
int a[MAXN];
int lowbit(int x){return x&-x;}
void upd(int x,int v){for(;x<=n;x+=lowbit(x))a[x]+=v;}
int qry(int x){int res=0;for(;x;x-=lowbit(x))res+=a[x];return res;}
}
struct QQ{
    int l,r,w;
    QQ(){}
    QQ(int l,int r,int w):l(l),r(r),w(w){}
}qq[MAXN*2];
int qans[MAXN*2];
int qnum;
pair<int,int> qsl[MAXN];int cntqsl;
pair<int,int> qqq[MAXN*4];int cntqqq;
int buc[MAXN];
void main(){
    for(int i=1;i<=1000000;++i){
        for(int j=i;j<=1000000;j+=i)
            cntD[j]++;
    }
    Dpt=&D[0];
    for(int i=1;i<=1000000;++i){
        d[i]=Dpt;
        Dpt+=cntD[i];
        cntD[i]=0;
    }
    for(int i=1;i<=1000000;++i){
        for(int j=i;j<=1000000;j+=i)
            d[j][cntD[j]++]=i;
    }
    cin>>n>>m>>x;
    for(int i=1;i<=n;++i)read(a[i]);
    for(int i=1;i<=n;++i)read(b[i]),b[i]=abs(b[i]-x);
    for(int i=1;i<=m;++i)read(qr[i]),qsl[++cntqsl]={qr[i],i};
    sort(qsl+1,qsl+m+1,greater<pair<int,int>>());
    for(int i=1;i<=m;++i)read(qr[i]);
    qnum=0;tp=0;
    stk[0]=n+1;
    int p=1;
    for(int i=n;i>=1;--i){
        while(tp>0&&a[stk[tp]]<=a[i]){
            tp--;
        }
        stk[++tp]=i;
        qq[++qnum]=QQ(stk[tp],stk[tp-1]-1,a[i]);
        while(p<=cntqsl&&qsl[p].first==i){
            int id=qsl[p].second;
            int _r=qr[id];
            int L=0,R=tp,mid;
            while(L<R){
                mid=L+R+1>>1;
                if(stk[mid-1]-1>_r)L=mid;
                else R=mid-1;
            }
            if(L)qq[++qnum]=QQ(stk[L],_r,a[stk[L]]);
            ++p;
        }
    }
    for(int i=1;i<=qnum;++i){
        qans[i]=0;
        qqq[++cntqqq]={qq[i].r,i};
        if(qq[i].l-1>=1)qqq[++cntqqq]={qq[i].l-1,-i};
    }
    sort(qqq+1,qqq+cntqqq+1);
    p=1;
    for(int i=1;i<=n;++i){
        if(b[i]==0){
            buc[0]++;
        }else{
            for(int j=0;j<cntD[b[i]];++j)
                buc[d[b[i]][j]]++;
        }
        while(p<=cntqqq&&qqq[p].first==i){
            int qi=qqq[p].second;
            qans[abs(qi)]+=(buc[qq[abs(qi)].w]+buc[0])*(qi>0?1:-1);
            ++p;
        }
    }
    qnum=0;tp=0;
    stk[0]=n+1;
    p=1;
    for(int i=n;i>=1;--i){
        while(tp>0&&a[stk[tp]]<=a[i]){
            FWK::upd(stk[tp-1]-1,-stkv[tp]);
            tp--;
        }
        stk[++tp]=i;
        stkv[tp]=qans[++qnum];
        FWK::upd(stk[tp-1]-1,stkv[tp]);
        while(p<=cntqsl&&qsl[p].first==i){
            int id=qsl[p].second;
            int _r=qr[id];
            int L=0,R=tp,mid;
            while(L<R){
                mid=L+R+1>>1;
                if(stk[mid-1]-1>_r)L=mid;
                else R=mid-1;
            }
            b[id]=FWK::qry(_r);
            if(L)b[id]+=qans[++qnum];
            ++p;
        }
    }
    for(int i=1;i<=m;++i)printf("%d ",b[i]);puts("");
}
}
bool en_memory;
signed main(){
    bg_clock=chrono::high_resolution_clock::now();
    GENSOKYO::gskinit();
    int T=1;//cin>>T;
    while(T--)GENSOKYO::main();
    en_clock=chrono::high_resolution_clock::now();
    auto duration_clock=chrono::duration_cast<chrono::microseconds>(en_clock-bg_clock);
    double duration_count=duration_clock.count()*0.001;
    double memory_used=(&en_memory-&bg_memory)/1024.0/1024;
    cerr<<"Time:"<<duration_count<<"ms"<<endl;
    cerr<<"Memory: "<<memory_used<<"MB"<<endl;
    return 0;
}
```

## 启示

打 OI 比赛的时候，尽量减少动态内存的使用，尽量把内存时间都缩到限制的 1/2 ，减少失误、
