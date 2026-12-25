## Solution


场上没来得及写。

这个题需要一定的分类讨论，根据对称性将 $x=1,3$ 和 $x=2$ 分割开来。

首先发现一些共同的性质，对于前 $i$ 列，如果不是走向终点，发现要填满并且出来的话一定是这样走的：

```
1  12 123 ..
2  43 654 ..
3  56 789 ..
```

前 $i$ 列，从第 $1$ 行进入，从第 $1$ 行出来的方案数是 $\begin{cases}
    0, & i=1 \\
    2^{i-2}, & i>1
\end{cases}$，从第 $3$ 行出来的方案数是 $\begin{cases}
    1, & i=1 \\
    2^{i-2}, & i>1
\end{cases}$。

枚举前面这样走的前缀，后面就要避免这种走法，希望能找到规律。

### $x=1,3$

声称 $x=1$ 是不可以的，因为枚举没找到。

对于 $x=3$，考虑一些边界情况 $y=n$，这样就只有一种走法。

其他情况，那么经过枚举，发现走的方式是这样：

```
123    145 
874 or 236
965    987
```

容易根据奇偶性讨论，得到一个 $2$ 的幂，或者为 $0$。

### $x=2$

有了上面的基础就很容易了。

$y=n$ 没有方案。

其他情况是这样的：

```
1234    1256
C985 or C347
BA76    BA98
```

也是奇偶性讨论得到一个 $2$ 的幂，或者为 $0$。

### 优化

最后放弃枚举前缀填满的行数，写出来式子，用等比数列求和化简即可。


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
const int MAXN=2000010;
const int P=998244353;
int n,x,y;
void madd(ll &x,ll y){x=(x+y)%P;}
ll pw2[MAXN];
void gskinit(){
    pw2[0]=1;for(int i=1;i<=2000000;++i)pw2[i]=pw2[i-1]*2%P;
}
ll Ans;
ll solveI(int n,int x,int y){
    if(x==1){
        return 0;
    }else if(x==3){
        if(y==n)return 1;
        if(y==1)return n%2==1?pw2[(n-1)/2]:0;
        return (n-y)%2==0?pw2[(n-y)/2-1]:0;
    }else{
        if(y==1)return n%2==0?pw2[n/2-1]:0;
        if(y==n)return 0;
        return (n-y)%2==1?pw2[(n-y-1)/2]:0;
    }
}
void main(){
    read(n),read(x),read(y);
    ll ans=0;
    if(x==1||x==3){
        ans=solveI(n,x,y);
        if(1<y)ans=(ans+solveI(n-1,4-x,y-1))%P;
        if(2<=y-1){
            ans=(ans+(solveI(n-(y-1),1,1)+solveI(n-(y-1),3,1))*pw2[(y-1)-2])%P;
        }
        if(2<=y-2){
            if(y==n){
                ans=(ans+(pw2[y-3]-pw2[0]))%P;
            }else if(n%2==y%2){
                ans=(ans+pw2[(n-y)/2-1]%P*(pw2[y-3]-pw2[0]))%P;
            }
        }
    }else{
        ans=solveI(n,2,y);
        if(1<y)ans=(ans+solveI(n-1,2,y-1))%P;
        if(2<=y-1)ans=(ans+solveI(n-(y-1),2,1)*pw2[y-2])%P;
        if(2<=y-2&&n%2!=y%2){
            ans=(ans+(ll)(pw2[y-2]-pw2[1])*pw2[(n-y-1)/2]%P)%P;
        }
    }
    Ans^=ans;
}
}
bool en_memory;
signed main(){
    bg_clock=chrono::high_resolution_clock::now();
    GENSOKYO::gskinit();
    int T=1;cin>>T;
    while(T--)GENSOKYO::main();
    printf("%lld\n",GENSOKYO::Ans);
    // debugTime();
    double memory_used=(&en_memory-&bg_memory)/1024.0/1024;
    // cerr<<"Memory: "<<memory_used<<"MB"<<endl;
    return 0;
}
```
