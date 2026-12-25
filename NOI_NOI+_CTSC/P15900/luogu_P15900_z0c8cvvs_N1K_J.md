野排团队赛偶遇神秘数学题，拼尽全力接力终于战胜。

分割线以前部分由 [yyz1005](https://www.luogu.com.cn/user/220824) 完成，分割线以后部分由 [wangtairan114](https://www.luogu.com.cn/user/1023189) 完成。

拼好题说是。（？）

首先，我们不难注意到，设 $a_i$ 表示第 $i$ 种筷子选取多少双，此时不匹配对数应当为 $\dfrac{1}{2} \cdot \sum\limits_{i=1}^m[a_i 为奇数]$，即两种有奇数双种类的筷子凑出了一对不匹配的筷子。

因此 $E = \dfrac{1}{2} \cdot E(\sum\limits_{i=1}^m[a_i 为奇数])$，对于我们要输出的 $E \cdot C_{s}^{2n}$ 即 $\dfrac{1}{2}\sum\limits_{所有情况}\sum\limits_{i=1}^m[a_i 为奇数]$。

我们不妨来探究出现奇数次和出现偶数次之间的联系，规定 $F_i$ 和 $G_i$ 分别表示第 $i$ 种筷子出现偶数和奇数次的方案数。

从生成函数的角度来考虑，考虑所有筷子总选择构成的生成函数 $\prod\limits_{i=1}^m(x+1)^{k_i} = (x+1)^s$。

对于 $F_i$，我们本质上是只关心 $(x+1)^{k_i}$ 的偶数次项，我们注意到这就是 $\dfrac{(1+x)^{k_i}+(1-x)^{k_i}}{2}$。

要注意，这只是对于第 $i$ 种筷子本身的分析，我们将其带回整体的生成函数

即有：

$$\dfrac{\frac{(1+x)^{k_i}+(1-x)^{k_i}}{2}}{(x+1)^{k_i}} \cdot (x+1)^s\\=\dfrac{(1+x)^{k_i}+(1-x)^{k_i}}{2} \cdot (x+1)^{s-k_i}\\=\dfrac{1}{2}(x+1)^s+\dfrac{1}{2}(1+x)^{s-k_i}(1-x)^{k_i}$$

$F_i$ 的值即为 $x^{2n}$ 的系数，即 $F_i = \dfrac{1}{2}C_{s}^{2n}+\dfrac{1}{2}[x^{2n}](1-x)^{k_i}(1+x)^{s-k_i}$。

那么 $G_i = C_{s}^{2n}-F_i = \dfrac{1}{2}C_{s}^{2n}-\dfrac{1}{2}[x^{2n}](1-x)^{k_i}(1+x)^{s-k_i}$。

答案即为：$\dfrac{1}{2} \cdot \sum G_i = \dfrac{1}{4} \cdot m \cdot C_{s}^{2n}-\dfrac{1}{4}\sum[x^{2n}](1-x)^{k_i}(1+x)^{s-k_i}$。

---

本质上，我们要求：
$$\sum_{i=1}^m[x^{2n}](1-x)^{k_i}(1+x)^{s-k_i}$$

$$=\sum_{i=1}^m[x^{2n}]\sum_{j=0}^{k_i}\binom{k_i}{j}(-1)^jx^j\sum_{j=0}^{s-k_i}\binom{s-k_i}{j}x^j$$

$$=\sum_{i=1}^m\sum_{j=0}^{k_i}\binom{k_i}{j}(-1)^j\binom{s-k_i}{2n-j}$$

设 $f(n,m,k)=\sum_{i=0}^n(-1)^i\binom{n}{i}\binom{m-n}{k-i}$，那么上式 $ans=\sum_{i=1}^mf(k_i,s,2n)$。

其中变量为 $n$，常量为 $m,k$。

$$f(n,m,k)=\sum_{i=0}^n(-1)^i\binom{n}{i}\binom{m-n}{k-i}$$

$$=\sum_{i=0}^n(-1)^i\frac{n!(m-n)!}{i!(n-i)!(m-n-k+i)!(k-i)!}$$

$$=\frac{n!(m-n)!}{k!(m-k)!}\sum_{i=0}^n(-1)^i\binom{k}{i}\binom{m-k}{n-i}$$

设 $f(i)=(-1)^i\binom{k}{i},g(i)=\binom{m-k}{i}$，那么我们只需求出 $h(n)=fg$ 就可以 $O(1)$ 计算 $f(n,m,k)$。

$\frac{n!(m-n)!}{k!(m-k)!}$ 和 $g$ 均可以线性递推。

```
#include <cstring>
#include <string>
#include <stdio.h>
#include <cmath>
#include <algorithm>
#include <iostream>
#include <stack>
#include <queue>
#include <limits.h>
#include <list>
#include <set>
#include <map>
#include <unordered_map>
#include <bitset>
#include <random>
#include <vector>
// #pragma GCC target("avx")
using namespace std;
#define INF 0x3f3f3f3f3f3f3f3fll
#define IINF 0x3f3f3f3f
#define DINF 100000
#define ll long long
#define sc scanf
#define pr printf
#define v1 first
#define v2 second
#define lowbit(x) ((x)&(-(x)))
const int N=4e6+5;
int a[N];
int inv[N],invf[N];
int ff[N];
int mod=998244353;
void init(int k){
    inv[0]=inv[1]=invf[0]=invf[1]=ff[0]=ff[1]=1;
    for(int i=2; i <= k; i++){
        ff[i]=(ll)ff[i-1]*i%mod;
        inv[i]=(ll)inv[mod%i]*(mod-mod/i)%mod;
        invf[i]=(ll)invf[i-1]*inv[i]%mod;
    }
}
void cadd(int &x,int y){
    if((x+=y)>=mod)x-=mod;
}
int add(int x,int y){
    if((x+=y)>=mod)return x-mod;return x;
}
int c(int n,int m){
    if(n<m||n<0||m<0)return 0;
    return (ll)ff[n]*invf[m]%mod*invf[n-m]%mod;
}
int tg[N];
int init2(int n){
    int lim=0;
    while((1<<lim)<=n)++lim;
    for(int i=0; i < 1<< lim; i++)tg[i]=(tg[i>>1]>>1)|((i&1)<<lim-1);
    return lim;
}
ll qpow(ll x,ll y){
    ll ans=1;
    while(y){
        if(y&1)ans=ans*x%mod;
        x=x*x%mod;
        y>>=1;
    }
    return ans;
}
void NTT(int *a,int lim){
    for(int i=0; i < 1<< lim; i++){
        if(tg[i]<i)swap(a[i],a[tg[i]]);
    }
    for(int i=0; i < lim; i++){
        int w=qpow(3,(mod-1)>>i+1);
        for(int j=0; j < 1<< lim; j+=1<<i+1){
            for(int k=0,wn=1; k < 1<< i; k++){
                int x=a[j+k],y=(ll)a[j+k+(1<<i)]*wn%mod;
                a[j+k]=add(x,y);
                a[j+k+(1<<i)]=add(x,mod-y);
                wn=(ll)wn*w%mod;
            }
        }
    }
}
void INTT(int *a,int lim){
    NTT(a,lim);
    reverse(a+1,a+(1<<lim));
    int tmp=qpow(1<<lim,mod-2);
    for(int i=0; i < 1<< lim; i++)a[i]=(ll)a[i]*tmp%mod;
}
int f[N],g[N],h[N];
ll pre[N];
void init(ll m,int k){
    if(m<0)pre[0]=0;
    else pre[0]=1;
    for(int i=1; i <= k; i++){
        if(i>m)pre[i]=0;else
        pre[i]=pre[i-1]*((m+1-i)%mod)%mod*inv[i]%mod;
    }
}
int main(){
    init(N-1);
    int n,m;
    sc("%d%d",&n,&m);
    ll s=0;
    for(int i=1; i <= m; i++)sc("%d",&a[i]),s+=a[i];
    init(s,n*2);
    int ans=(ll)m*pre[n*2]%mod;
    for(int i=0; i <= n*2; i++)f[i]=(ll)((i&1)?mod-1:1)*c(n*2,i)%mod;
    init(s-n*2,n*2);
    for(int i=0; i <= n*2; i++)g[i]=pre[i];
    int lim=init2(n*4);
    NTT(f,lim);NTT(g,lim);
    for(int i=0; i < 1<< lim; i++)h[i]=(ll)f[i]*g[i]%mod;
    INTT(h,lim);
    pre[n*2]=1;
    for(int i=n*2-1; ~i; i--)pre[i]=pre[i+1]*inv[i+1]%mod*((s-i)%mod)%mod;
    for(int i=1; i <= m; i++){
        cadd(ans,mod-(ll)pre[a[i]]*h[a[i]]%mod);
    }
    cout << (ll)ans*inv[4]%mod << endl;
    return 0;
}
```
