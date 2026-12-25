组合数学。

## 题意

在一个 $n\times m$ 的黑白棋盘中，初始在 $(0,0)$ 点，每次只能向上或向右，最终走到 $(n,m)$ 点，得分为路径分割棋盘后左上部分中白格的数量减去黑格的数量，求得分为 $k$ 的路径方案数。 

## 思路

每次移动必然换一条对角线。将每个格子映射到其右下角的点，这样右下角的点可以代表一条对角线。一开始是白色，第二步如果向右，则黑白相互抵消，观察可以得出，在偶数步向右都是可以直接抵消，而向上则令答案加一。

问题在矩形左下角割成的等腰直角三角形部分，这里是偶数步向右走答案减一，而向上走不边。本以为右上角会跟它抵消吧就不用考虑了，不过看一眼右上角，很显然是并没有影响的，因为上面的线始终是平的。那这就很好解决了，前面几步设减少了 $x$，那后面加了 $y$，很显然后面要补上来前面，即 $x+k=y$。

额，发现还是处理不了。我们考虑把左边补全，发现这些候补的无论如何都会被算进去，贡献是 $\lfloor\frac{n}{2}\rfloor$，总贡献就是 $k+\lfloor\frac{n}{2}\rfloor$。所以我们只需要分配这 $k+\lfloor\frac{n}{2}\rfloor$ 步就好了，偶数步分配 $k+\lfloor\frac{n}{2}\rfloor$ 次向上走，有 $\binom{\lfloor\frac{n+m}{2}\rfloor}{k+\lfloor\frac{n}{2}\rfloor}$ 种方案，奇数步要分配 $n-k-\lfloor\frac{n}{2}\rfloor$ 次向上走，有 $\binom{n+m-\lfloor\frac{n+m}{2}\rfloor}{n-k-\lfloor\frac{n}{2}\rfloor}$ 种方案，答案就是 $\binom{\lfloor\frac{n+m}{2}\rfloor}{k+\lfloor\frac{n}{2}\rfloor}\binom{n+m-\lfloor\frac{n+m}{2}\rfloor}{n-k-\lfloor\frac{n}{2}\rfloor}$。

::::success[代码]

```cpp line-numbers
#include<iostream>
#define int long long
using namespace std;
const int N=1.5e5+10,mod=998244353;
int T,n,m,k,fac[N],inv[N];
int pow(int a,int b)
{
  int res=1;
  while(b)
  {
    if(b&1)res=res*a%mod;
    a=a*a%mod;
    b>>=1;
  }
  return res;
}
int C(int n,int m)
{
  if(n<0||m<0||n<m)return 0;
  return fac[n]*inv[m]%mod*inv[n-m]%mod;
}
signed main()
{
  ios::sync_with_stdio(false);
  cin.tie(nullptr);
  cin>>T;
  fac[1]=1;
  for(int i=2; i<N; ++i)fac[i]=fac[i-1]*i%mod;
  inv[N-1]=pow(fac[N-1],mod-2);
  for(int i=N-2; i>=0; --i)inv[i]=inv[i+1]*(i+1)%mod;
  while(T--)
  {
    cin>>n>>m>>k;
    cout<<C((n+m)/2,k+n/2)*C(n+m-(n+m)/2,n-k-n/2)%mod<<'\n';
  }
  return 0;
}
```

::::
