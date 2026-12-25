存在简单的 1log 做法。

假设只有一个求和，对于 $i\in[0,n)$，我们可以把 $i\operatorname{xor}x$ 分为 $\operatorname{popcount(i)}$ 个区间：枚举 $i,x$ 的 LCP，在 $x$ 的某个为 $1$ 的位上钦定 $i$ 为 $0$，更低的位自由。则异或 $x$ 后更低的位仍然自由选，这一位及以上固定。区间和容易 $O(1)$ 算。

类似地，钦定 $i$ 的第 $a$ 位和 $j$ 的第 $b$ 位，不妨设 $a\geq b$，则 $a$ 位及以上固定，$a-1\sim b$ 位 $i$ 可以自由选，$b$ 位以下 $i,j$ 都自由选。异或 $x$ 后，可以视作 $a-1$ 位以下都自由选，每个数会被算 $2^b$ 次。注意到这个区间只和 $\max(a,b)$ 和 $[a\ne b]$ 有关，因此最后只有 $O(\log n)$ 次区间求和。枚举 $\max(a,b)$，假设 $a>b$，则每个 $b$ 产生 $2^b$ 次，这个区间被算的次数就是 $m$ 低于 $a$ 位的部分，$a<b$ 同理，$a=b$ 单独算。

```cpp
#include<bits/stdc++.h>
using namespace std;
int t,mod,ans;
long long n,m,k;
int f(long long l,long long r){
  return r=max(r-k,0ll),l=max(l-k,0ll),((__int128)(l+r)*(r-l+1)/2)%mod;
}
int main(){
  cin>>t;
  while(t--){
    cin>>n>>m>>k>>mod;
    for(int i=max(__lg(n),__lg(m));i>=0;i--){
      if(n>>i&1||m>>i&1)ans=(ans+((n>>i&1)*(m&((1ll<<i)-1))+(m>>i&1)*(n&((1ll<<i)-1)))%mod*(f((n^m^1ll<<i)&~((1ll<<i)-1),(n^m^1ll<<i)|((1ll<<i)-1))))%mod;
      if(n>>i&1&&m>>i&1)ans=(ans+(1ll<<i)%mod*(f((n^m)&~((1ll<<i)-1),(n^m)|((1ll<<i)-1)))+mod)%mod;
    }
    cout<<ans<<'\n',ans=0;
  }
  return 0;
}
```
