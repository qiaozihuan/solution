### P5825 排列计数

欧拉数：一忘皆空。

一点欧拉数的结论都不记得了（甚至还是 AC 后看题解区才发现是欧拉数），所以只能乱推了。

---

对于一个长度为 $n$ 的上升段来说，贡献了 $n-1$ 个上升位置。

故假设序列分为了 $i$ 个极长上升段，就有 $n-i$ 个升高。

于是拿二项式反演缝一下非极长上升段就好了。具体来说，假设 $f_i$ 为恰好有 $i$ 个升高的排列数，$g_i$ 为钦定 $i$ 个上升段的方案数，则：
$$
f_i=\sum_{j=i}^{n-1}\binom{j}{i}(-1)^{j-i}g_{n-j}
$$
考虑 $g_i=n![x^n](e^{x}-1)^i$，则：
$$
f_i=\sum_{j=i}^{n-1}\binom{j}{i}(-1)^{j-i}g_{n-j}\\
=\frac{1}{i!}\sum_{j=i}^{n-1}(\frac{(-1)^{j-i}}{(j-i)!})(j!g_{n-j})\\
$$
令 $a_i=\frac{(-1)^{i}}{i!}$、$b_i=i!g_{n-i}$。翻转 $a$，即 $a^{R}_i=a_{n-1-i}$，则：
$$
f_i=\frac{1}{i!}\sum_{j=0}^{n-1+i}a^{R}_{n-1+i-j}b_j\\
$$
卷积即可。

再讨论如何求 $g$，考虑到：
$$
g_i=n![x^n]\sum_{j=0}^{i}\binom{i}{j}e^{jx}(-1)^{i-j}\\
g_i=i!\sum_{j=0}^{i}\frac{j^n}{j!}\frac{(-1)^{i-j}}{(i-j)!}
$$
卷积即可。

```cpp
#include<bits/stdc++.h>
using namespace std;
namespace Poly{
const int mod=998244353,g=3,N=524288;
#define poly vector<int>
    int fpow(int a,int b=mod-2){
        int r=1;
        while(b){
            if(b&1)r=1ll*r*a%mod;
            a=1ll*a*a%mod;
            b>>=1;
        }
        return r;
    }
int sz,w[N+5];
    void ntt(poly &a){
        for(int len=sz,mid=sz>>1;len>=2;len>>=1,mid>>=1){
            int wn=fpow(g,(mod-1)/len);
            for(int i=w[0]=1;i<mid;i++)w[i]=1ll*w[i-1]*wn%mod;
            for(int i=0;i<sz;i+=len){
                for(int j=0;j<mid;j++){
                    int x=a[i+j],y=a[i+j+mid];
                    a[i+j]=(x+y)%mod;
                    a[i+j+mid]=1ll*(x-y+mod)*w[j]%mod;
                }
            }
        }
    }
    void intt(poly &a){
        for(int len=2,mid=1;len<=sz;len<<=1,mid<<=1){
            int wn=fpow(fpow(g,(mod-1)/len));
            for(int i=w[0]=1;i<mid;i++)w[i]=1ll*w[i-1]*wn%mod;
            for(int i=0;i<sz;i+=len){
                for(int j=0;j<mid;j++){
                    int x=a[i+j],y=1ll*w[j]*a[i+j+mid]%mod;
                    a[i+j]=(x+y)%mod;
                    a[i+j+mid]=(x-y+mod)%mod;
                }
            }
        }
        int t=fpow(sz);
        for(int i=0;i<sz;i++)a[i]=1ll*a[i]*t%mod;
    }
    poly mul(poly a,poly b){
        int n=(int)a.size()+(int)b.size()-1;
        sz=1;while(sz<n)sz<<=1;a.resize(sz),b.resize(sz);
        ntt(a),ntt(b);for(int i=0;i<sz;i++)a[i]=1ll*a[i]*b[i]%mod;intt(a);
        a.resize(n);
        return a;
    }
}
using namespace Poly;
int n,fac[N+5],ifac[N+5];
poly a,b,c;
signed main(){
    for(int i=fac[0]=1;i<=N;i++)fac[i]=1ll*fac[i-1]*i%mod;
    ifac[N]=fpow(fac[N]);
    for(int i=N-1;i>=0;i--)ifac[i]=1ll*ifac[i+1]*(i+1)%mod;
    ios::sync_with_stdio(false);
    cin.tie(0);
    cout.tie(0);
    cin>>n;a.resize(n),b.resize(n+1),c.resize(n+1);
    for(int i=0;i<=n;i++){
        b[i]=1ll*ifac[i]*fpow(i,n)%mod;
        c[i]=ifac[i];
        if(i&1)c[i]=(mod-c[i])%mod;
    }
    b=mul(b,c);b.resize(n+1);
    for(int i=0;i<=n;i++)b[i]=1ll*fac[i]*b[i]%mod;
    reverse(b.begin(),b.end());b.pop_back();
    for(int i=0;i<n;i++){
        a[i]=ifac[i];if(i&1)a[i]=(mod-a[i])%mod;
        b[i]=1ll*fac[i]*b[i]%mod;
    }
    reverse(a.begin(),a.end());
    a=mul(a,b);
    for(int i=0;i<n;i++)a[i]=1ll*ifac[i]*a[i+n-1]%mod;
    a.resize(n);a.push_back(0);
    for(auto ed:a)cout<<ed<<' ';
}
```
