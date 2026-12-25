### 题目大意

等概率随机 $n$ 个值域在 $[1,m]$ 的序列，问至少有一个子段为给定的序列 $S(|S|\le n,S_i\in[1,m])$ 的概率。

### Border Theory

结论：一个字符串 $S$ 的 Border 可以分成不多于 $\lceil \log_2 |S|\rceil$ 个极长等差数列。

证明：设 $p$ 是长度在 $[2^i,2^{i+1})(i\le \log_2 S)$ 中 $S$ 的 Border 中最长的长度，那么其余的 Border 都是 $S_{1...p}$ 的 Border，长度都 $\ge\lceil\frac{p}{2}\rceil$，Border 的定义是公共前后缀，根据它们的长度会发现它们的前后缀部分重合，易证公差就是 $S_{1\dots p}$ 的最短周期。因此证得构成的极长等差数列的数量上界为 $\lceil\log_2 S\rceil$。

思考：不一定仅有一个等差数列，是因为每次取的长度为 $p$ 的 Border，其周期可能变得更短，公差会更小。

### 回归题目

容易想到用 DP 计数，设 $f_i(i\ge |S|)$ 表示选完了 $[1,i]$，仅有子段 $[i-|S|+1,i]$ 为序列 $S$ 的方案数，转移采用容斥：

$$
f_i=m^{i}-(\sum_{j=1}^{i-|S|}f_j\times m^{i-j})-(\sum_{T\ is\ S's \ Border}f_{i-|S|+|T|})
$$

后面的求和采用 Border Theory 优化。对于 Border 的每种等差数列，记其最小的元素 $L$，最大的元素 $R$ 以及公差 $d$，然后用前缀和维护每个 Border 的等差数列，后面的求和就变成了枚举每种等差数列，根据 $L,R,d$ 算出前面的贡献，具体地，更新第 $j$ 种等差数列就是 $sum_{i,j}=sum_{i-d,j}+f_{i,j}$，求和就是 $sum_{i-L,j}-sum_{i-R-d,j}$。

最后答案就等于 $(\sum\limits_{i=|S|}^{n}f_i\times m^{n-i})/(m^n)$。

优化后的时间就是 $O(n\log |S|)$。

### C++ code

```c++
#include<iostream>
using namespace std;
namespace Fast_IO{
    const int BUF=1<<20;
    char rbuf[BUF],*p1=rbuf,*p2=rbuf;
    char wbuf[BUF],*p3=wbuf;
    char _getchar(){return (p1==p2)&&(p2=(p1=rbuf)+fread(rbuf,1,BUF,stdin),p1==p2)?EOF:*p1++;}
    void _putchar(char ch){*p3++=ch;if(p3-wbuf==BUF)fwrite(wbuf,1,BUF,stdout),p3=wbuf;}
    template<typename T>
    void read(T &x){
        x=0;static char ch;T f=1;
        do{ch=_getchar();if(ch=='-')f=-f;}while(!isdigit(ch));
        do{x=(x<<1)+(x<<3)+(ch^48);ch=_getchar();}while(isdigit(ch));
        x*=f;
    }
    template<typename T,typename... Args>
    void read(T &x,Args &...args){read(x),read(args...);}
    template<typename T>
    void write(T x){
        if(x<0)_putchar('-'),x=-x;
        static char stack[1<<9],*tmp;
        tmp=stack;
        do*tmp++=(x%10)^48;while(x/=10);
        while(tmp!=stack)_putchar(*--tmp);
    }
    void write(const char ch){_putchar(ch);}
    void write(const char *ch){while((*ch)!=0)_putchar(*ch++);}
    void write(const string str){for(char ch:str)_putchar(ch);}
    template<typename T,typename... Args>
    void write(T x,Args... args){write(x),write(args...);}
    void flush(){fwrite(wbuf,1,p3-wbuf,stdout),p3=wbuf;}
    struct TMP{~TMP(){flush();}}tmp;
}
using Fast_IO::read;
using Fast_IO::write;
const int N=2e5+7,log_n=20;
int n,S,v[N],kmp[N],L[log_n],R[log_n],D[log_n],sec;
using ll=long long;
const ll mod=998244353;
ll m,f[N],sum,pwm[N],pre[N][log_n];
ll fpow(ll a,ll b){ll res=1;while(b){if(b&1)res=res*a%mod;a=a*a%mod;b>>=1;}return res;}
ll inv(ll x){return fpow(x,mod-2);}
int main(){
    read(n,m,S);
    if(m==1){write(1);return 0;}
    pwm[0]=1;
    for(int i=1;i<=n;++i)
        pwm[i]=pwm[i-1]*m%mod;
    for(int i=1;i<=S;++i)
        read(v[i]);
    for(int i=2,now=0;i<=S;++i){
        while(now>0&&v[now+1]!=v[i])
            now=kmp[now];
        kmp[i]=(now+=(v[now+1]==v[i]));
    }
    for(int i=kmp[S];i;i=kmp[i]){
        D[++sec]=i-kmp[i];
        L[sec]=S-i;
        while(kmp[i]>0&&i-kmp[i]==D[sec])
            i=kmp[i];
        R[sec]=S-i;
    }
    f[S]=1;
    for(int j=1;j<=sec;++j)
        pre[S][j]=1;
    for(int i=S+1;i<=n;++i){
        sum=(sum*m+f[i-S])%mod;
        f[i]=pwm[i-S];
        f[i]=(f[i]-sum+mod)%mod;
        for(int j=1;j<=sec;++j){
            ll psum=0;
            psum=pre[i-L[j]][j];
            if(i-R[j]-D[j]>=0)
                psum=(psum-pre[i-R[j]-D[j]][j]+mod)%mod;
            f[i]=(f[i]-psum+mod)%mod;
        }
        for(int j=1;j<=sec;++j)
            pre[i][j]=(pre[i-D[j]][j]+f[i])%mod;
    }
    ll ans=0;
    for(int i=S;i<=n;++i)
        ans=(ans+f[i]*pwm[n-i])%mod;
    write(ans*inv(pwm[n])%mod);
    return 0;
}
```
