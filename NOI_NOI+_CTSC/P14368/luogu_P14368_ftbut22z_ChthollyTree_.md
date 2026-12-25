### 知识点：容斥+二项式反演

首先考虑设 $g_k$ 为相邻逆序对数恰好为 $k$ 的方案数，$f_k$ 为钦定了 $k$ 对相邻逆序对的方案数。

根据二项式反演，可得（不会二项式反演的点[这里](https://oiwiki.net/math/combinatorics/combination/#%E4%BA%8C%E9%A1%B9%E5%BC%8F%E5%8F%8D%E6%BC%94)）：

$$g_k=\sum_{i=k}^{n-1}(-1)^{i-k}\binom ik f_i$$

接下来考虑如何计算 $f$ ，我到这里犯糖了，觉得 $f_i=(n-i)^n$，显然连样例都过不了，原因是钦定 $i$ 对相邻逆序对将排列划分成的 $n-i$ 段中不能有空段。

于是容斥一下：

$f_i=\sum_{j=0}^{n-i}\binom{n-i}{j}(-1)^{n-i-j}j^n$

将上式带回上面二项式反演的式子，得到：

$$\begin{aligned}
g_k&=\sum_{i=k}^{n-1}(-1)^{i-k}\binom ik\sum_{j=1}^{n-i}\binom{n-i}{j}(-1)^{n-i-j}j^n\\
&=\sum_{j=1}^{n-k}(-1)^{n-j-k}j^n\sum_{i=k}^{n-j}\binom{i}{k}\binom{n-i}{j}
\end{aligned}
$$
现在可以 $\mathcal O(N^2)$ 计算，可以拿到尊贵的 $49$ 分，想要通过肯定要优化后半部分的计算，即：

$\sum_{i=k}^{n-j}\binom ik\binom{n-i}{j}=A$

其中 $A$ 要可以在 $O(\log n)$ 的时间以内计算，考虑组合意义。

而上面的式子相当于有 $n$ 个数，要在 $[1,i]$ 这段区间内选 $k$ 个数，$(i,n]$ 这段区间里 选 $j$ 个数的方案数，如果把 $i$ 与 $i+1$ 中间的空隙也看做一个单独的元素，则相当于 $n+1$ 个数中选择 $j+k+1$ 个数的方案数，显然为 $\binom{n+1}{j+k+1}$。

于是答案就是：

$$\sum_{j=1}^{n-k}(-1)^{n-j-k}j^n\binom{n+1}{j+k+1}
$$
 代码：
```cpp
#include <unordered_map>
#include <algorithm>
#include <iostream>
#include <utility>
#include <cstring>
#include <vector>
#include <bitset>
#include <string>
#include <stack>
#include <queue>
#include <cmath>
#include <map>
#include <set>

#define ios ios::sync_with_stdio(0);cin.tie(0);cout.tie(0);
#define c1(x) __builtin_popcount(x)
#define uint unsigned long long
#define lowbit(x) x&-x
#define int long long
#define i128 __int128
#define pb push_back
#define db double

using namespace std;

typedef pair<int,int> pii;
typedef pair<db,db> pdd;

template<class T> 
void read(T &a,bool f=0,char ch=getchar()) 
{
    for(a=0;ch<'0'||ch>'9';ch=getchar()) ch=='-' ?f=1:0;
    for(;ch>='0'&&ch<='9';ch=getchar()) a=(a<<3)+(a<<1)+(ch-'0');
    a=f?-a:a;
}

template<class T,class... Y>
void read(T &t,Y &... a) 
{ 
    read(t);read(a...); 
}

namespace Math
{
    #define ri register 
    inline int fpow(ri int x,ri int y,ri int mod)
    {
        int res=1;
        x%=mod;
        while(y)
        {
            if(y&1) res=(res*x)%mod;
            x=(x*x)%mod;
            y>>=1;
        }
        return res;
    }
    class comb
    {
        vector<int> fac,ifac;
        int n,mod;
        public:
        comb(ri int nn,ri int mm){fac.resize(nn+10);ifac.resize(nn+10);n=nn;mod=mm;}
        inline void init()
        {
            fac[0]=1;
            for(int i=1;i<=n;i++) fac[i]=fac[i-1]*i%mod;
            ifac[n]=fpow(fac[n],mod-2,mod);
            for(int i=n-1;i>=0;i--) ifac[i]=ifac[i+1]*(i+1)%mod;
        }
        inline int C(ri int x,ri int y)
        {
            if(x<y) return 0;
            return fac[x]*ifac[y]%mod*ifac[x-y]%mod;
        }
        inline int calcf(ri int x){return fac[x];}
        inline int calcif(ri int x){return ifac[x];}
    };
};

using namespace Math;

const int N=1e5+10,mod=1e9+7;
int n,k,ans;
comb c(N,mod);

signed main()
{
    cin>>n>>k;
    k--;
    c.init();
    for(int i=1;i<=n-k;i++) ans=(ans+((n-i-k)&1?mod-1:1)*fpow(i,n,mod)%mod*c.C(n+1,i+k+1)%mod)%mod;
    cout<<ans;
    return 0;
}
```
