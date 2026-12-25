## Solution

复杂了。

首先将 $k$ 超过 $n!$ 的部分去除，然后设 $K\approx V!$。

接着枚举一个递减的后缀，然后整体转移，这样的话后面的贡献一致，前面也可以统一贡献，要注意的是可以全体递减，这样要手动 `next_permutation`，做两次即可。

最后因为先处理小的阶乘，所以 `K` 如果有剩余，还要在升序后缀再做一遍，从大到小就可以完全统计。

复杂度 $O(n+V^2)$。 $V^2$ 是因为要枚举后缀和后面经历了几次完全排列。



```
#include<bits/stdc++.h>
using namespace std;
bool bg_memory;
chrono::_V2::system_clock::time_point bg_clock,en_clock;
void debugTime(){
    en_clock=chrono::high_resolution_clock::now();
    auto duration_clock=chrono::duration_cast<chrono::microseconds>(en_clock-bg_clock);
    double duration_count=duration_clock.count()*0.001;
    cerr<<"Time:"<<duration_count<<"ms"<<endl;
}
namespace GENSOKYO{
template<typename T>
void read(T &a){
    char c;a=0;int f=1;
    while(!isdigit(c=getchar()))if(c=='-')f=-1;
    do a=a*10+c-'0';
    while(isdigit(c=getchar()));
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
template<typename T1,typename T2>
void chmin(T1 &x,T2 y){if(x>y)x=y;}
template<typename T1,typename T2>
void chmax(T1 &x,T2 y){if(x<y)x=y;}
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
void gskinit(){
}
int id,n;ll K;
const int MAXN=400010;
const ll INF=10000000000000;
ll oans[MAXN],oans2[MAXN],oans3[MAXN];
ll fac[MAXN];
int p[MAXN];ll sp[MAXN];
void process(){
    ll sC=0;
    for(int i=n-1;i>=1;--i){
        oans[i]+=p[i]*sC;
        if(K>0&&p[i]<p[i+1]&&K>=fac[n-i]){
            int pt=i+1;while(pt+1<=n&&p[pt+1]>p[i])++pt;
            ll tmp=min((ll)pt-(i+1)+1,K/fac[n-i]),S=sp[i+1];
            for(int j=0;j<tmp;++j){
                S+=p[i]-p[pt-j];
                swap(p[i],p[pt-j]);
                oans[i]+=p[i]*fac[n-i];
                oans2[i+1]+=fac[n-i]*S/(n-i);
                sC+=fac[n-i];
                K-=fac[n-i];
            }
        }
    }
    for(int i=n;i>=1;--i)sp[i]=sp[i+1]+p[i];
}
void main(){
    read(id),read(n),read(K);
    fac[0]=1;for(int i=1;i<=n;++i)fac[i]=min(fac[i-1]*i,INF);
    for(int i=1;i<=n;++i)oans[i]+=K/fac[n]*fac[n]*(n+1)/2;K%=fac[n];
    for(int i=1;i<=n;++i)read(p[i]);
    for(int i=n;i>=1;--i)sp[i]=sp[i+1]+p[i];
    process();
    if(K>0){
        bool ok=1;
        for(int i=1;i<n;++i)ok&=p[i]>p[i+1];
        if(ok){
            --K;reverse(p+1,p+n+1);
            for(int i=1;i<=n;++i)oans[i]+=p[i];
            for(int i=n;i>=1;--i)sp[i]=sp[i+1]+p[i];
        }
    }
    process();
    if(K>0){
        next_permutation(p+1,p+n+1);
        int x=n-1;for(;fac[n-x]<K;--x);
        for(int i=x;i<n&&K>0;++i){
            ll tmp=K/fac[n-i],S=0;
            for(int j=i+1;j<=n;++j)S+=p[j];
            for(int j=0;j<tmp;++j){
                oans[i]+=p[i]*fac[n-i];
                oans2[i+1]+=fac[n-i]*S/(n-i);
                oans3[i-1]+=fac[n-i];
                S+=p[i]-p[i+1+j];
                swap(p[i],p[i+1+j]);
                K-=fac[n-i];
            }
        }
    }
    for(int i=1;i<=n;++i)oans2[i]+=oans2[i-1],oans[i]+=oans2[i];
    for(int i=n;i>=1;--i)oans3[i]+=oans3[i+1],oans[i]+=oans3[i]*p[i];
    for(int i=1;i<=n;++i)write(oans[i]),putchar('\n');
}
}
bool en_memory;
signed main(){
    bg_clock=chrono::high_resolution_clock::now();
    GENSOKYO::gskinit();
    int T=1;//cin>>T;
    while(T--)GENSOKYO::main();
    // debugTime();
    double memory_used=(&en_memory-&bg_memory)/1024.0/1024;
    // cerr<<"Memory: "<<memory_used<<"MB"<<endl;
    return 0;
}
```
