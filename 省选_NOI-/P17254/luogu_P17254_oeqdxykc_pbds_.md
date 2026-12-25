**本篇题解不是正解，想要学习正解的请去看其他题解。**

我们都知道，线性筛有时候跑的还不如埃筛快，这启发我们写埃筛。

首先有个朴素的方法，就是对于所有 $p^k$，先快速幂求出 $f(p^k)^{p^k}$（这一步是 $O(\frac{n}{\log n}\times \log n)=O(n)$ 的），然后对于所有 $p^k \parallel n$ 的 $n$ 求出 $f(p^k)^n$（利用 $f(p^k)^n=f(p^k)^{n-p^k}\times f(p^k)^{p^k}$ 直接递推，不需要再快速幂），最后利用积性函数的性质乘到一起即可。

```cpp
for(int i=1;i<=n;i++)f[i]=1,isprime[i]=(i!=1);
for(int i=2;i<=n;i++){
    if(isprime[i]){
        for(int j=2*i;j<=n;j+=i)isprime[j]=0;
        for(ll j=i;j<=n;j*=i){
            int v;
            cin>>v;
            ll b=ksm(v,j),inc=b;
            for(int k=j;k<=n;k+=j){
                if(k%(j*i))f[k]=f[k]*b%mod;
                b=b*inc%mod;
            }
        }
    }
}
```

这样时间复杂度是埃筛复杂度 $O(n \log \log n)$，大常数，完全过不了。

考虑卡常，第一步当然是加 Barrett 模乘和快读，要是这个都不会真的可以放弃卡常了。

然后我们发现质数表里面偶数都不用存，所以可以只存奇数，省下一部分常数。这个 $2$ 可以单拎出来不需要在循环里面跑。加上一些微小的卡常（比如减少取模）可以跑进 1.7s 以内。

:::info[代码，最慢点 1.67s]
```cpp
#include<bits/stdc++.h>
using namespace std;
char buf[1<<16],*p1=buf,*p2=buf,obuf[1<<16],*op=obuf;
#define getc() (p1==p2&&(p2=(p1=buf)+fread(buf,1,1<<16,stdin),p1==p2)?0:*p1++)
#define flus() fwrite(obuf,1,op-obuf,stdout),op=obuf
#define _putc(x) if(op==obuf+(1<<16))flus();*op++=x
void read(int&x){
    x=0;
    char c=getc();
    while(c<48||c>57)c=getc();
    while(c>=48&&c<=57)x=x*10+(c^48),c=getc();
}
inline void putc(char x){_putc(x);}
void write(int x){
    if(x==0){putc(48);}
    unsigned short z[25],t=0;
    while(x)z[++t]=x%10,x/=10;
    while(t){putc(z[t--]+48);}
}
struct terminator{
    ~terminator(){flus();}
}asdfghjkl;
using ll=long long;
using ull=unsigned long long;
int mod;ull im;
inline __attribute__((always_inline))int modmul(int a,int b){
    ull c=(ull)a*b,t=(ull)((__int128)c*im>>64)*mod;
    return c-t+(c<t?mod:0);
}
inline __attribute__((always_inline))int ksm(int b,int k){
    int ans=1;
    while(k){
        if(k&1)ans=modmul(ans,b);
        b=modmul(b,b);
        k>>=1;
    }
    return ans;
}
bool pm[15000001];
int f[30000001];
void sieve(int N){
    fill(f+1,f+N+1,1);
    for(int j=2;j<=N;j*=2){
        int fv;
        read(fv);
        //fv=j;
        ll b=ksm(fv,j),inc=modmul(b,b);
        int s=j<<1;
        for(int k=j;k<=N;k+=s){f[k]=modmul(f[k],b),b=modmul(b,inc);}
    }
    for(int i=3;i<=N;i+=2){
        if(!pm[i>>1]){
            if(i<40000)for(int j=i*i>>1;j<=N>>1;j+=i)pm[j]=1;
            for(ll j=i;j<=N;j*=i){
                int fv;
                read(fv);
                //fv=j;
                ll b=ksm(fv,j),inc=b;
                for(int k=j,cnt=1;k<=N;k+=j,cnt++){if(cnt!=i)f[k]=modmul(f[k],b);else cnt=0;b=modmul(b,inc);}
            }
        }
    }
}
int main(){
    ios::sync_with_stdio(0);cin.tie(0);
    int n;
    read(n),read(mod),im=(ULLONG_MAX/mod+1);
    sieve(n);
    int ans=0;
    for(int i=1;i<=n;i++)ans^=f[i];
    cout<<ans;
}
```
:::

接下来我们可以分讨一下，当枚举到的质数 $>\sqrt{n}$ 时，内层 $j$ 的循环可以只进行一次，而且也不需要标记非质数了。因此可以把 $\le\sqrt{n}$ 和 $>\sqrt{n}$ 分开写。

乍一看好像能卡的地方都卡了，但是我们仔细分析一下这个时间复杂度，$\sum_{p\in \operatorname{prime}} \lfloor\frac{n}{p}\rfloor =O(n \log \log n)$，我们发现其中 $\frac{n}{3}$、$\frac{n}{5}$ 和 $\frac{n}{7}$ 占了很大一部分常数，我们可以把这些单独拿出来算，展开一下循环，为了防止数组越界可以稍微开大一下数组。

这样就能通过了，如果还不能过，你需要知道洛谷评测姬波动是很大的（能达到 $10\%$ 左右），多交几遍就行了。

:::info[代码，最慢点 1.42s]
```cpp
#include<bits/stdc++.h>
using namespace std;
char buf[1<<16],*p1=buf,*p2=buf,obuf[1<<16],*op=obuf;
#define getc() (p1==p2&&(p2=(p1=buf)+fread(buf,1,1<<16,stdin),p1==p2)?0:*p1++)
#define flus() fwrite(obuf,1,op-obuf,stdout),op=obuf
#define _putc(x) if(op==obuf+(1<<16))flus();*op++=x
void read(int&x){
    x=0;
    char c=getc();
    while(c<48||c>57)c=getc();
    while(c>=48&&c<=57)x=x*10+(c^48),c=getc();
}
inline void putc(char x){_putc(x);}
void write(int x){
    if(x==0){putc(48);}
    unsigned short z[25],t=0;
    while(x)z[++t]=x%10,x/=10;
    while(t){putc(z[t--]+48);}
}
struct terminator{
    ~terminator(){flus();}
}asdfghjkl;
#if __cplusplus>201100
using ll=long long;
using ull=unsigned long long;
#else
typedef long long ll;
typedef unsigned long long ull;
#endif
int mod;ull im;
inline __attribute__((always_inline))int modmul(int a,int b){
    ull c=(ull)a*b,t=(ull)((__int128)c*im>>64)*mod;
    return c-t+(c<t?mod:0);
}
inline __attribute__((always_inline))int ksm(int b,int k){
    int ans=1;
    while(k){
        if(k&1)ans=modmul(ans,b);
        b=modmul(b,b);
        k>>=1;
    }
    return ans;
}
bitset<15000001>pm;
int f[50000001];
void sieve(int N){
    fill(f+1,f+N+1,1);
    for(int j=2;j<=N;j*=2){
        int fv;
        read(fv);
        //fv=j;
        int b=ksm(fv,j),inc=modmul(b,b);
        int s=j<<1;
        for(int k=j;k<=N;k+=s){f[k]=modmul(f[k],b),b=modmul(b,inc);}
    }
    for(int j=4;j<=N>>1;j+=3)pm[j]=1;
    for(int j=3;j<=N;j*=3){
        int fv;
        read(fv);
        //fv=j;
        int b=ksm(fv,j),inc=b,inc2=modmul(b,b);
        for(int k=j;k<=N;k+=j){
            f[k]=modmul(f[k],b),b=modmul(b,inc),k+=j;
            f[k]=modmul(f[k],b),b=modmul(b,inc2),k+=j;
        }
    }
    for(int j=12;j<=N>>1;j+=5)pm[j]=1;
    for(int j=5;j<=N;j*=5){
        int fv;
        read(fv);
        //fv=j;
        int b=ksm(fv,j),inc=b,inc2=modmul(b,b);
        for(int k=j;k<=N;k+=j){
            f[k]=modmul(f[k],b),b=modmul(b,inc),k+=j;
            f[k]=modmul(f[k],b),b=modmul(b,inc),k+=j;
            f[k]=modmul(f[k],b),b=modmul(b,inc),k+=j;
            f[k]=modmul(f[k],b),b=modmul(b,inc2),k+=j;
        }
    }
    for(int j=24;j<=N>>1;j+=7)pm[j]=1;
    for(int j=7;j<=N;j*=7){
        int fv;
        read(fv);
        //fv=j;
        int b=ksm(fv,j),inc=b,inc2=modmul(b,b);
        for(int k=j;k<=N;k+=j){
            f[k]=modmul(f[k],b),b=modmul(b,inc),k+=j;
            f[k]=modmul(f[k],b),b=modmul(b,inc),k+=j;
            f[k]=modmul(f[k],b),b=modmul(b,inc),k+=j;
            f[k]=modmul(f[k],b),b=modmul(b,inc),k+=j;
            f[k]=modmul(f[k],b),b=modmul(b,inc),k+=j;
            f[k]=modmul(f[k],b),b=modmul(b,inc2),k+=j;
        }
    }
    int LIM=min(N,5999);
    for(int i=11;i<=LIM;i+=2){
        if(!pm[i>>1]){
            for(int j=i*i>>1;j<=N>>1;j+=i)pm[j]=1;
            for(ll j=i;j<=N;j*=i){
                int fv;
                read(fv);
                //fv=j;
                int b=ksm(fv,j),inc=b;
                for(int k=j,cnt=1;k<=N;k+=j,cnt++){if(cnt!=i)f[k]=modmul(f[k],b);else cnt=0;b=modmul(b,inc);}
            }
        }
    }
    for(int i=6001;i<=N;i+=2){
        if(!pm[i>>1]){
            int fv;
            read(fv);
            //fv=i;
            int b=ksm(fv,i),inc=b;
            for(int k=i;k<=N;k+=i){f[k]=modmul(f[k],b),b=modmul(b,inc);}
        }
    }
}
int main(){
    ios::sync_with_stdio(0);cin.tie(0);
    int n;
    read(n),read(mod),im=(ULLONG_MAX/mod+1);
    sieve(n);
    int ans=0;
    for(int i=1;i<=n;i++)ans^=f[i];
    cout<<ans;
}
```
submission：https://www.luogu.com.cn/record/294061582
:::
