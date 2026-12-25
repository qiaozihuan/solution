给定 $b_1,b_2,...,b_n$，求有多少个数组满足 $0\le a_i\le b_i$ 且 $\bigoplus_{i=1}^na_i=0$，$1\le n\le 50,1\le V< 2^{32}$。

其实出题人可以加入取模后把 $n$ 开到 $10^6$ 的。

首先 $b_i$ 加一，将条件转化为 $0\le a_i< b_i$。

我们考虑钦定一个二进制位 $i$，在此位选择若干个脱离上界的 $a_j$。

假设存在 $b_j$ 在 $i$ 位是 $1$，$a_j$ 在此位脱离上界的话，那么低于这位的其它值任意取，$a_j$ 都可以通过调整使异或和为 $0$。

所以我们要求在第 $i$ 位刚好脱离上界，这一位的 $1$ 有偶数个，至少有一个脱离上界。

构建多项式 $f(x)=\prod_{[i]b_j=0}(b_j\bmod 2^i)\prod_{[i]b_j=1}((b_j\bmod 2^i)x+2^i)$，那么方案数即为 $\sum_{i=0}^m [2|i]([x^i]f(x))$。

对于这种式子，显然考虑单位根反演。

假设总共有 $m$ 次项，我们有 $[k|n]=\frac 1 k \sum_{i=0}^{k-1}\omega_{k}^{in}$，那么 $\sum_{i=0}^m[k|i][x^i]f(x)=\sum_{i=0}^m(\frac 1 k\sum_{j=0}^{k-1}\omega_{k}^{ij})[x^i]f(x)=\frac 1 k\sum_{i=0}^{k-1}f(\omega_k^i)$。

在这里 $k=2$，那么这一位的答案即为 $\dfrac{\frac{f(-1)+f(1)}2-[2|m]([x^m]f(x))}{2^i}$，原因是需要钦定一个脱离上界的来调整。

这里钦定调整没有选择哪一个数问题，因为对于某个答案，调整 $a_i$ 或调整 $a_j$ 都会到达这个结果，是重复的，所以直接除 $2^i$即可。

注意当某一位的 $1$ 个数为奇数时，那么不可能全都贴上界了，计算完这一位答案就停止继续下一位的计算。

由于本题要求非空，最后答案需要减一，时间复杂度 $O(n\log V)$。

计算时可以考虑对一个比答案大的质数取模。

code:
```cpp
#include<bits/stdc++.h>
using namespace std;
// #pragma GCC optimize(1)
// #pragma GCC optimize(2)
// #pragma GCC optimize(3)
// #pragma GCC optimize("Ofast")
// #pragma GCC optimize("unroll-loops")
// #pragma GCC target("sse,sse2,sse3,ssse3,sse4,popcnt,abm,mmx,avx,avx2,tune=native")
// #define ull unsigned long long
// #define ulll __uint128_t
// struct FastMod{
//     ull p,w;FastMod(ull p=2):p(p),w((ull)(((ulll)(1)<<64)/p)) {}
//     ull reduce(ull x) {ull d=(ull)(((ulll)(w)*x)>>64),r=x-p*d;return r>= p?r-p:r;}
// }FM;
// #define modd FM.reduce
#define int __int128
#define y0 Y0
#define y1 Y1
#define lc (now<<1)
#define rc (now<<1|1)
#define min(a,b) (a<b?a:b)
#define max(a,b) (a>b?a:b)
#define P pair<int,int>
#define mkp make_pair
#define x first
#define y second
#define modd(x) (((x)%mod+mod)%mod)
#define rd read()
#define lowbit(x) ((x)&(-(x)))
#define abs(x) ((x)<0?-(x):(x))
#define submod(x,y) (((x-=y)<0)&&(x+=mod))
#define addmod(x,y) (((x+=y)>=mod)&&(x-=mod))
#define addval(x,y) (x+y>=mod?x+y-mod:x+y)
#define subval(x,y) (x-y<0?x-y+mod:x-y)
mt19937_64 rnd(chrono::steady_clock::now().time_since_epoch().count());
#define fflush() fwrite(obuf,1,O-obuf,stdout),O=obuf
char buf[(1<<21)+10],*p1=buf,*p2=buf,obuf[(1<<21)+10],*O=obuf;
#define getchar() (p1==p2&&(p2=(p1=buf)+fread(buf,1,1<<21,stdin),p1==p2)?EOF:*p1++)
#define putchar(x) (O-obuf<(1<<21)?*O++=(x):(fwrite(obuf,1,1<<21,stdout),O=obuf,*O++=(x)))
inline int read(int u=0, char c=getchar(), bool f=false){
    for(;!isdigit(c);c=getchar()) f|=c=='-';
    for(;isdigit(c);c=getchar()) u=(u<<1)+(u<<3)+(c^'0');
    return f?-u:u;
}
inline void read(string &s,char c=getchar()){
    for(;(c<'A'||c>'Z')&&(c<'a'||c>'z')&&(c<'0'||c>'9');c=getchar());s.clear();
    for(;(c>='A'&&c<='Z')||(c>='a'&&c<='z')||(c>='0'&&c<='9');c=getchar()) s.push_back(c);
}
inline void wt(int x){
    if(x<0) x=-x,putchar('-');
    if(x>9) wt(x/10);
    putchar((x%10)^'0');
}
inline void wt(string s){for(char c:s) putchar(c);}
inline void wt(int x,char k){wt(x),putchar(k);}
const int mod=(((__int128)(1)<<64)+13);
const int inf=~0U>>1,linf=~0ULL>>1,iinf=1e18;
const int N=1e6+10;
int n,b[N],ans;
int times(int x,int k){int res=0;for(;k;addmod(x,x),k>>=1) if(k&1) addmod(res,x);return res;}
main(){
    //freopen(".in","r",stdin);
    //freopen(".out","w",stdout);
    n=rd;for(int i=1;i<=n;i++) b[i]=rd+1;int inv2=(mod+1)/2,sum=inv2;
    for(int i=1;i<=32;i++) sum=times(sum,inv2);
    for(int i=32;i>=0;i--){
        int sum1=1,sum2=1,cnt=0,res=1;
        for(int j=1;j<=n;j++){
            if(b[j]>>i&1) sum1=sum1*(b[j]%(1ll<<i)+(1ll<<i))%mod,sum2=sum2*(-(b[j]%(1ll<<i))+(1ll<<i))%mod,res=res*(b[j]%(1ll<<i))%mod,cnt++;
            else sum1=sum1*(b[j]%(1ll<<i))%mod,sum2=sum2*(b[j]%(1ll<<i))%mod,res=res*(b[j]%(1ll<<i))%mod;
        }
        if(cnt%2==0) submod(sum1,res),submod(sum2,res);
        ans=(ans+times((sum1+sum2)%mod,sum))%mod;addmod(sum,sum);
        if(cnt&1) break;
    }submod(ans,1);wt(ans,'\n');
    return fflush(),0;
}
```
