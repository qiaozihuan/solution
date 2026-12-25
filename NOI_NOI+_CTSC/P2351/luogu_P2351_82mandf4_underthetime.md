## 题意

给定一棵 $n$ 个点的以 $1$ 为根的树，保证每个点的父节点编号小于自己。你需要求出所有在 $[1,n]$ 之间的 $k$，满足存在一种给每个点染色的方案，使得：对于所有相同颜色的点构成的连通块，大小均恰好为 $k$。并且，树会以一个特定的方式变化 $9$ 次，你需要求 $10$ 次答案。

$1\le n\le 1.2\times 10^6$。

## 题解

首先 $k$ 一定需要是 $n$ 的因子，此时划分出恰好 $\frac nk$ 个连通块。我们先考虑当 $k$ 固定时如何判定是否合法。

我们考察最终的划分方案中每个连通块的根，对于某个连通块的根 $u$，它所在的连通块大小为 $k$；而对于它掌管的连通块的所有末端节点，它们的儿子们显然都是其他连通块的根，大小也都是 $k$。所以再归纳一下，你就可以发现：**只有子树大小为** $\bold k$ **的倍数的点可以成为连通块的根。**

我们取出树上子树大小为 $k$ 的倍数的点 $p_1,p_2,\cdots,p_m$，则显然当 $m<\frac nk$ 时选不出 $\frac nk$ 个连通块而无解。接下来考虑两种情况：

### $\bold{m>\frac nk}$

貌似我们只需要随便选其中的点作为连通块的根就好了？考虑对于一个没被选的 $p_i$，它的子树大小至少为 $k$。如果他的祖先中没有连通块的根显然不合法，否则找到它的祖先中第一个被选的 $p_j$，则 $p_i$ 在 $p_j$ 的连通块中。设 $p_i,p_j$ 之间除了 $p_j$ 有 $dis\ge 1$ 个点。考虑从 $p_i$ 开始往下走，对于所有被最先遇到的被选为连通块的点，它都会从 $p_i$ 的子树里取走 $k$ 的正倍数个点。而 $p_i$ 的子树大小还包括 $p_i$ 这个点，所以 $p_i$ 子树里没被划进连通块的点一定至少为 $k$。（这里的分析好像当 $k=1$ 时有些问题，但你注意到 $k=1$ 时大前提 $m>\frac nk$ 没法成立）于是可以得到：$p_j$ 连通块大小至少为 $k+dis>k$，就不合法了。

所以当 $m>\frac nk$ 时**不存在合法方案**。

### $\bold{m=\frac nk}$

唯一的方案就是把这 $m$ 个点全选为连通块的根。想象一下连通块划分的过程：初始所有颜色都是白色，对于每个连通块的根，将它的子树内的点的颜色全部翻转，最后同色的部分构成一个个连通块。连通块数量显然是 $\frac nk$，而根据类似上面的分析，发现每个连通块大小都至少为 $k$，大小之和又是 $n$，**所以每个连通块大小只能是** $\bold{k}$。

于是我们就得到了合法的充要条件：树上子树大小为 $k$ 的倍数的点有恰好 $\frac nk$ 个。

现在朴素的思路就是，对于每次拿到的树，由于保证了父亲节点在自己前面所以可以用反推的形式求出子树大小，存在桶里，每次枚举一个 $k$ 然后按照调和级数的枚举方式统计个数。这样预处理复杂度 $O(n)$，统计复杂度 $O(\sigma(n))$ 即 $n$ 的因子和。用一个 $O(n\log n)$ 的程序打个表：

```cpp
const int N=1e6,maxn=N+5;
ll tab[maxn];
bool MemoryED;int main(){
    for(int i=1;i<=N;i++)
        for(int j=i;j<=N;j+=i)
            tab[j]+=i;
    ll p=0;for(int i=1;i<=N;i++)chkmax(p,tab[i]);
    cout<<p<<'\n';
    return 0;
}
```

最大量级为 $4390848$ ~~意料之外~~，预处理 $n$ 的所有因子 $d$ 及 $n/d$ 的值后乘上 $10$ 的常数也可以通过。

## 代码

注意到对于手写的快读可以直接过滤掉 `,`。

:::info[快读快写部分]
```cpp
#if(defined(_WIN32)||defined(_WIN64))
#define fread _fread_nolock
#define fwrite _fwrite_nolock
#else
#define fread fread_unlocked
#define fwrite fwrite_unlocked
#endif
#define SuperIO
namespace FastIO_SuperGetcharPutchar{
    const int LENGTH=1<<21;
    char ibuf[LENGTH],obuf[LENGTH],*p1,*p2,*p3=obuf,*p4=obuf+LENGTH-1; 
    inline void sp_flush(){fwrite(obuf,1,p3-obuf,stdout),p3=obuf;}
    inline char sp_getchar(){
        if(p1==p2){
            p2=(p1=ibuf)+fread(ibuf,1,LENGTH,stdin);
            return p1==p2?EOF:*p1++;
        } return *p1++;
    } inline void sp_putchar(const char &x){*p3++=x;if(p3==p4)sp_flush();}
    struct FLUSH{~FLUSH(){sp_flush();}}HSULF;
}
#define getchar FastIO_SuperGetcharPutchar::sp_getchar
#define putchar FastIO_SuperGetcharPutchar::sp_putchar
#ifndef SuperIO
    #if(defined(_WIN32)||defined(_WIN64))
    #define getchar _getchar_nolock
    #define putchar _putchar_nolock
    #else
    #define getchar getchar_unlocked
    #define putchar putchar_unlocked
    #endif
#endif
namespace FastIO_Plus{
    inline int read(){
        char c=getchar();int f=1;for(;c<'0'||c>'9';c=getchar())if(c=='-')f=-f;
        int s=0;for(;c>='0'&&c<='9';c=getchar())s=(s<<1)+(s<<3)+(c^48);
        return s*f;
    }inline ll lread(){
        char c=getchar();int f=1;for(;c<'0'||c>'9';c=getchar())if(c=='-')f=-f;
        ll s=0;for(;c>='0'&&c<='9';c=getchar())s=(s<<1)+(s<<3)+(c^48);
        return s*f;
    }inline void read(char&c){c=getchar();}
    inline void read(float&x){scanf("%f",&x);}
    inline void read(double&x){scanf("%lf",&x);}
    inline void read(long double&x){scanf("%Lf",&x);}
    inline void read(char*s){
        int n=0;for(char c=getchar();c!=EOF&&c!='\n'&&c!=' ';c=getchar())s[n++]=c;
        s[n]='\0';
    }template<typename T>inline void read(T&x){
        char c=getchar();T f=T(1);
        for(;c<'0'||c>'9';c=getchar())if(c=='-')f=T(-1);
        for(x=T(0);c>='0'&&c<='9';c=getchar())x=(x<<1)+(x<<3)+(c^48);
    }template<typename T,typename...Arp>inline void read(T&x,Arp&...arp){read(x),read(arp...);}
    const int LENGTH=(1<<7);char stk[LENGTH];int top;
    inline void write(const char&c){putchar(c);}
    inline void write(const char*s){int len=strlen(s);for(register int i=0;i<len;i++)putchar(s[i]);}
    template<typename T>inline void write(T val){
        if(val==0)return putchar('0'),void(0);
        if(val<0)putchar('-'),val=-val;
        for(top=0;val>0;stk[top++]=val%10+'0',val/=10);
        for(;top;putchar(stk[--top]));
    }template<typename T,typename...Arp>inline void write(T x,Arp...arp){write(x),write(arp...);}
}using namespace FastIO_Plus;
```

:::

```cpp
#include<bits/stdc++.h>
bool MemoryST;using namespace std;
#define ll long long
#define mk make_pair
#define open(x) freopen(#x".in","r",stdin),freopen(#x".out","w",stdout)
#define lowbit(x) ((x)&(-(x)))
#define lson l,mid,rt<<1
#define rson mid+1,r,rt<<1|1
#define BCNT __builtin_popcount
#define cost_time (1e3*clock()/CLOCKS_PER_SEC)<<"ms"
#define cost_space (abs(&MemoryST-&MemoryED)/1024.0/1024.0)<<"MB"
const int inf=0x3f3f3f3f;
const ll linf=1e18;
mt19937 rnd(random_device{}());
template<typename T>void chkmax(T&x,T y){x=max(x,y);}
template<typename T>void chkmin(T&x,T y){x=min(x,y);}
template<typename T>T abs(T x){return(x<0)?-x:x;}
const int maxn=1.2e6+5;
int n,fa[maxn];
/*
输入输出优化
...
*/
int siz[maxn],tab[maxn];
pair<int,int>d[maxn];int m;
bool MemoryED;int main(){
    read(n);for(int i=2;i<=n;i++)read(fa[i]);
    for(int i=1;i<=n;i++)if(n%i==0)d[++m]=mk(i,n/i);
    for(int t=1;t<=10;t++){
        write("Case #",t,":\n");
        for(int i=1;i<=n;i++)siz[i]=1,tab[i]=0;
        for(int i=n;i>1;i--)siz[fa[i]]+=siz[i],tab[siz[i]]++;
        tab[siz[1]]++;for(int i=1;i<=m;i++){
            auto[k,tg]=d[i];int cnt=0;
            for(int j=k;j<=n;j+=k)cnt+=tab[j];
            if(cnt==tg)write(k,'\n');
        }if(t<10)for(int x=2;x<=n;x++)fa[x]=(fa[x]+19940105)%(x-1)+1;
    }
    return 0;
}
```
