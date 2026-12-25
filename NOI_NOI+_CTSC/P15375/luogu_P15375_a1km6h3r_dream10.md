## Solution

好题。

思维过程：看到 $b_i=10$ 的部分分恍然大悟。

首先肯定有一个维护 $a_i$ 高精度乘积，然后除 $b_j$ 得到除法结果，然后得到取模结果的做法，很坏。

但是这里还有一个事情，$b_i$ 是固定的，有什么好处吗？

高精度的权值一定要相同吗，不能是第一位 $b_1$，第二位 $b_2$ 吗，如此拓展，正好搞出来一个新的高精度，而且正好可以包含答案，就是一个后缀。

代码如下。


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
const int MAXN=5010;
const int P=998244353,P2=1000000007;
int n,m;
int a[MAXN],b[MAXN];
ll c[MAXN];
ll f[MAXN][MAXN];
void main(){
    read(n),read(m);
    for(int i=1;i<=n;++i)read(a[i]);
    for(int i=1;i<=m;++i)read(b[i]);
    c[1]=1;
    for(int i=1;i<=n;++i){
        for(int j=1;j<=m;++j)c[j]*=a[i];
        for(int j=1;j<=m;++j){
            c[j+1]+=c[j]/b[j];
            c[j]%=b[j];
        }
        ll tmp=0,val=1;
        for(int j=1;j<=m;++j){
            tmp=(tmp+c[j]*val)%P;
            f[i][j]=tmp;
            // printf("show %d %d %lld %d\n",i,j,f[i][j],c[j]);
            val=val*b[j]%P;
        }
    }
    for(int i=1;i<=n;++i){
        ll ans=0;
        for(int j=1;j<=m;++j){
            ans=(ans*P+f[i][j])%P2;
        }
        printf("%lld\n",ans);
    }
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
