## 做法

首先假设 $x<y$，这样 $y$ 是 $x$ 的祖先。

一个想法是枚举 $y$ 的子树，它对应序列上的一个区间 $[l,r]$，也就是 $y$ 所支配的区间，它满足 $p_{l-1}>p_y$ 且 $p_r > p_y$，且 $y$ 是 $[l,r]$ 的区间最大值。如果 $x$ 在这个子树内是前缀最大值，那么它就对应了一段左链。

发现枚举 $r$ 根本没必要，$r$ 对答案没有任何影响，只需要枚举 $l$ 即可。现在就是已知 $l,x,y$，要对满足以下要求的排列计数：

- $p_y>p_{l-1}$
- **$x,y$ 都是区间 $[l,y]$ 的前缀最大值。**

**可以考虑插入法**，按照这样的顺序插入：先插入 $[l,x-1]$，再插入 $x$，此时 $x$ 只能插入在最后，再插入 $[x+1,y-1]$，再插入 $y$，此时 $y$ 也只能插入在最后，最后插入剩下的。每一段的权值都是一个上升幂。直接写出来，结果大概是这样的：

```cpp
mint res=1;
res*=fac[x-l];
if(y!=x){
    res*=fac[y-l]*invfac[x-l+1];
}
int len=0;
if(l!=1){
    len+=l-2;
}
len+=n-y;
res*=fac[n]*invfac[n-len];
ans+=res;
```

特判 $x=y$ 和 $l=1$，化简一下式子，可以得到它就是：

$$
n!\sum_{i=1}^{x-1}\frac{1}{(x-i)(y-i)(y-i+1)}
$$

后面的部分就是个数学题了。首先 $\frac{1}{(y-i)(y-i+1)}$ 可以裂项，变成 $\frac{1}{y-i}-\frac{1}{y-i+1}$。

然后就变成了求：

$$
\sum \frac{1}{x-i}\times \frac{1}{y-i}
$$

和

$$
\sum \frac{1}{x-i}\times \frac{1}{y-i+1}
$$

这两个式子的求法是一样的，都是继续裂项。例如第一个，$\frac{1}{x-i}\times \frac{1}{y-i}$ 可以变成 $(\frac{1}{x-i}-\frac{1}{y-i})\times \frac{1}{y-x}$。之后预处理前缀和即可 $O(1)$ 回答每次询问。


## 代码


```cpp
#include<bits/stdc++.h>
#define ll long long
#define ull unsigned long long
#define pii pair<ll,ll>
#define fi first
#define se second
#define i128 __int128
#define ALL(x) x.begin(),x.end()
#define file(x) freopen(x".in","r",stdin),freopen(x".out","w",stdout)
#ifdef LOCAL
#include "debug.h"
#else
#define debug(...) 42
#endif
using namespace std;
const ll INF=1e18;
const int N=5000005;
const int MOD1=1e9+7,MOD2=998244353;
const int MOD=MOD1;
template <class T>
using must_int = enable_if_t<is_integral<T>::value, int>;
template <int id>
struct modint {
  static int mod;
  static unsigned umod;
  static void setmod(int p) { mod = umod = p; }
  unsigned v;
  modint() : v(0) {}
  template <class T, must_int<T> = 0>
  modint(T x){x%=mod;v=x<0?x+mod:x;}
  modint operator+() const { return *this; }
  modint operator-() const { return modint() - *this; }
  friend int raw(const modint &self) { return self.v; }
  friend ostream&operator<<(ostream&os,const modint&self){return os<<raw(self);}
  modint&operator+=(const modint&rhs){v+=rhs.v;if(v>=umod)v-=umod;return*this;}
  modint&operator-=(const modint&rhs){v-=rhs.v;if(v>=umod)v+=umod;return*this;}
  modint&operator*=(const modint&rhs){v=1ull*v*rhs.v%umod;return*this;}
  modint&operator/=(const modint&rhs){assert(rhs.v);return*this*=qpow(rhs,mod-2);}
  template <class T, must_int<T> = 0>
  friend modint qpow(modint a,T b){modint r=1;for(;b;b>>=1,a*=a)if(b&1)r*=a;return r;}
  friend modint operator+(modint lhs, const modint &rhs) { return lhs += rhs; }
  friend modint operator+(modint lhs, const int &rhs) { return lhs += ((modint)rhs); }//
  friend modint operator+(int lhs, const modint &rhs) { return ((modint)lhs) += rhs; }//
  friend modint operator-(modint lhs, const modint &rhs) { return lhs -= rhs; }
  friend modint operator-(modint lhs, const int &rhs) { return lhs -= ((modint)rhs); }//
  friend modint operator-(int lhs, const modint &rhs) { return ((modint)lhs) -= rhs; }//
  friend modint operator*(modint lhs, const modint &rhs) { return lhs *= rhs; }
  friend modint operator*(modint lhs, const int &rhs) { return lhs *= ((modint)rhs); }//
  friend modint operator*(int lhs, const modint &rhs) { return ((modint)lhs) *= rhs; }//
  friend modint operator/(modint lhs, const modint &rhs) { return lhs /= rhs; }
  friend modint operator/(modint lhs, const int &rhs) { return lhs /= ((modint)rhs); }//
  friend modint operator/(int lhs, const modint &rhs) { return ((modint)lhs) /= rhs; }//
  bool operator==(const modint &rhs) const { return v == rhs.v; }
  bool operator!=(const modint &rhs) const { return v != rhs.v; }
  operator unsigned ()const{return v;}
};
template <int T>
string to_string(modint<T> x){return std::to_string(x.v);}
template<int id>unsigned modint<id>::umod;template<int id>int modint<id>::mod;
using mint=modint<1>;
int n,x,y;
int P;
mint fac[N],invfac[N];
mint inv[N];
mint suminv[N];
void init(){
    int mx=5e6;
    fac[0]=1;
    for(int i=1;i<=mx;i++){
        fac[i]=fac[i-1]*i;
    }
    invfac[mx]=1/fac[mx];
    for(int i=mx-1;i>=0;i--){
        invfac[i]=invfac[i+1]*(i+1);
    }
    for(int i=1;i<=mx;i++){
        inv[i]=fac[i-1]*invfac[i];
        suminv[i]=suminv[i-1]+inv[i];
    }
}
void solve_(){
    cin>>n>>x>>y;
    if(x>y){
        swap(x,y);
    }
    if(x==y){
        cout<<fac[n]<<"\n";
        return;
    }
    mint ans=0;
    //l=1
    mint tmp=1;
    tmp*=fac[y-1]*inv[x];
    tmp*=fac[n]*invfac[y];
    ans+=tmp;
    mint res=0;
    res+=(suminv[x-1]-(suminv[y-1]-suminv[y-x]))*inv[y-x];
    res-=(suminv[x-1]-(suminv[y]-suminv[y-x+1]))*inv[y-x+1];
    // for(int l=2;l<=x;l++){
    //     res+=inv[y-l+1]*inv[x-l+1];
    //     res-=inv[y-l+2]*inv[x-l+1];
    // }
    res*=fac[n];
    ans+=res;
    cout<<ans<<"\n";
}
signed main(){
    ios::sync_with_stdio(false);
    cin.tie(0);
    cout.tie(0);
    int testcase,multitest=1;
    if(multitest)cin>>testcase>>P;
    else testcase=1;
    mint::setmod(P);
    init();
    while(testcase--){
        solve_();
    }
    return 0;
}
```
