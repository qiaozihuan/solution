你说得对，可以容斥做到 $2^{n+m}$。

但是慢一点的更好想。

## Hints

选好了行列集合，最优操作怎么做。

合法的四元组数量最多有多少？

怎么快速贡献？

## Solution

选中的行列全涂黑，然后观察到四元组最多有 $\frac{n(n+1)}{2}\frac{m(m+1)}{2}$ 个，还是比较少的。那么如果剩余的行列集合都包含了它们，就可以直接向超集贡献。

具体做法就是一次 FWT，然后统计答案，复杂度 $O(2^{n+m}(n+m))$。


循环展开之前最慢点 [400ms](https://www.luogu.com.cn/record/258197789)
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
int n,m,K;
ull oans[5010];
short s[13][13];
short f[(1<<24)+10];
ull qpow(ull a,ull b){
    ull c=1;for(;b;b>>=1,a=a*a)if(b&1)c=c*a;return c;
}
void main(){
    read(n),read(m),read(K);
    for(int i=0;i<n;++i)for(int j=0;j<m;++j)cin>>s[i][j];
    for(int i=0;i<1<<n+m;++i)f[i]=0;
    for(int l1=0;l1<n;++l1)for(int r1=l1+1;r1<n;++r1)
    for(int l2=0;l2<m;++l2)for(int r2=l2+1;r2<m;++r2){
        if(s[l1][l2]==s[r1][r2]&&s[l1][r2]==s[r1][l2]&&s[l1][l2]!=s[l1][r2]){
            f[(1<<l1)+(1<<r1)+(1<<l2+n)+(1<<r2+n)]=1;
        }
    }
    for(int i=2;i<=1<<n+m;i<<=1)
        for(int j=0;j<1<<n+m;j+=i)
            for(int k=0;k<i/2;++k){
                f[j+k+i/2]+=f[j+k];
            }
    int D=n*(n-1)/2*m*(m-1)/2;
    for(int i=0;i<=D;++i)oans[i]=0;
    for(int i=0;i<1<<n+m;++i)oans[f[i]]++;
    ull ans=0;
    for(int i=0;i<=D;++i)ans+=qpow(oans[i],K);
    printf("%llu\n",ans);

}
}
bool en_memory;
signed main(){
    bg_clock=chrono::high_resolution_clock::now();
    GENSOKYO::gskinit();
    int T=1;cin>>T;
    while(T--)GENSOKYO::main();
    debugTime();
    double memory_used=(&en_memory-&bg_memory)/1024.0/1024;
    cerr<<"Memory: "<<memory_used<<"MB"<<endl;
    return 0;
}
```

循环展开之后最慢点 [600ms](https://www.luogu.com.cn/record/258198069)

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
int n,m,K;
ull oans[5010];
short s[13][13];
short f[(1<<24)+10];
ull qpow(ull a,ull b){
    ull c=1;for(;b;b>>=1,a=a*a)if(b&1)c=c*a;return c;
}
void main(){
    read(n),read(m),read(K);
    for(int i=0;i<n;++i)for(int j=0;j<m;++j)cin>>s[i][j];
    for(int i=0;i<1<<n+m;++i)f[i]=0;
    for(int l1=0;l1<n;++l1)for(int r1=l1+1;r1<n;++r1)
    for(int l2=0;l2<m;++l2)for(int r2=l2+1;r2<m;++r2){
        if(s[l1][l2]==s[r1][r2]&&s[l1][r2]==s[r1][l2]&&s[l1][l2]!=s[l1][r2]){
            f[(1<<l1)+(1<<r1)+(1<<l2+n)+(1<<r2+n)]=1;
        }
    }
    for(int i=2;i<=1<<n+m;i<<=1)
        for(int j=0;j<1<<n+m;j+=i){
            int k=0;
            for(;k+8<i/2;k+=8){
                f[j+k+i/2]+=f[j+k];
                f[j+k+1+i/2]+=f[j+k+1];
                f[j+k+2+i/2]+=f[j+k+2];
                f[j+k+3+i/2]+=f[j+k+3];
                f[j+k+4+i/2]+=f[j+k+4];
                f[j+k+5+i/2]+=f[j+k+5];
                f[j+k+6+i/2]+=f[j+k+6];
                f[j+k+7+i/2]+=f[j+k+7];
            }
            for(;k<i/2;++k){
                f[j+k+i/2]+=f[j+k];
            }
        }
    int D=n*(n-1)/2*m*(m-1)/2;
    for(int i=0;i<=D;++i)oans[i]=0;
    for(int i=0;i<1<<n+m;++i)oans[f[i]]++;
    ull ans=0;
    for(int i=0;i<=D;++i)ans+=qpow(oans[i],K);
    printf("%llu\n",ans);

}
}
bool en_memory;
signed main(){
    bg_clock=chrono::high_resolution_clock::now();
    GENSOKYO::gskinit();
    int T=1;cin>>T;
    while(T--)GENSOKYO::main();
    debugTime();
    double memory_used=(&en_memory-&bg_memory)/1024.0/1024;
    cerr<<"Memory: "<<memory_used<<"MB"<<endl;
    return 0;
}
```
