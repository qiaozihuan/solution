模拟赛放了个 $n\le 5000$ 的，因此来写一个 $n^2$ 的做法。

-----

设 $t_i$ 为第 $i$ 句话的真假，那么若第 $i$ 句话成立就相当于要求：

 - $p_i=1:t_i=t_{x_i}$
 - $p_i=0:t_i=\neg t_{x_i}$

其中 $\neg$ 是逻辑非。

整理有 $t_i\oplus t_{x_i}=\neg p_i$。于是从 $i$ 向 $x_i$ 连一条边权为 $\neg p_i$ 的边，一组 $x$ 有解当且仅当存在 $t$ 满足所有边的限制。

连出的图是一个基环森林，其合法就等价于对于任意环，异或其边上所有权值必须为 $0$，这个证明不难。

我们称边权异或和为 $1$ 的环为奇环。每个连通块中至多只有一个环，故任意两个奇环一定不交。

我们所求即为没有奇环的方案数。直接求很难，我们设一张图中奇环数量为 $k$，那么有 $[k=0]=\sum_{S\subset 奇环集合}(-1)^{|S|}$。

考虑证明，由二项式定理，后者又等于 $\sum_{i=0}^k\binom{k}{i}(-1)^i=(1-1)^k=0^k$。

所以当且仅当 $k=0$ 即没有奇环时上面的式子会有贡献 $1$。那么现在的问题就变成了选择一些奇环，如果选了奇数个贡献 $-1$，偶数个贡献 $1$，求和。

一个环为奇环当且仅当其中 $p_i=0$ 的点有奇数个，我们设 $f_i$ 表示现在有 $i$ 个 $p_i=0$ 的点，放进若干个奇环中得到的贡献和。

枚举第 $i$ 个点所在奇环大小 $j$，这里 $2\nmid j$，从剩下的 $i-1$ 个点中选择 $j-1$ 组成一个环，由于是有向边所以在固定 $i$ 后剩下 $j-1$ 个点可以随意排列，得到转移如下：

$$f_i=-\sum_{j\le i\wedge 2\nmid j}\binom{i-1}{j-1}(j-1)!f_{i-j}$$

现在考虑计算最后的答案，枚举钦定的环中含有 $x$ 个 $p_i=0$ 和 $y$ 个 $p_i=1$ 的点，将这 $y$ 个点依次插入，不难发现插入第 $z$ 个点时方案数是 $x+z-1$，总的就是 $\frac{(x+y-1)!}{(x-1)!}$，剩余 $n-x-y$ 个点可以任意选，是 $n^{n-x-y}$。

设原序列中 $0,1$ 数量分别为 $c_0,c_1$，答案即为

$$\sum_{x=0}^{c_0}\sum_{y=0}^{c_1}f_x\binom{c_0}{x}\binom{c_1}{y}\frac{(x+y-1)!}{(x-1)!}n^{n-x-y}$$

这里我们认为当 $x=0$ 时若 $y=0$ 则 $\frac{(x+y-1)!}{(x-1)!}=1$，否则为 $0$。

```c++
#include<bits/stdc++.h>
using namespace std;
typedef long long lo;
/*略去了快读快写*/
const int N=5005,mod=998244353;
string s;
lo n,fac[N],inv[N],pw[N],c0,c1,f[N];
lo C(lo x,lo y){return x<y||x<0||y<0?0:fac[x]*inv[y]%mod*inv[x-y]%mod;}
int main()
{
  read(s);n=s.size();
  fac[0]=inv[0]=inv[1]=pw[0]=f[0]=1;
  for(lo i=1;i<=n;i++)
    fac[i]=fac[i-1]*i%mod,pw[i]=pw[i-1]*n%mod,
    c0+=(s[i-1]=='0'),c1+=(s[i-1]=='1');
  for(lo i=2;i<=n;i++)inv[i]=(mod-mod/i)*inv[mod%i]%mod;
  for(lo i=2;i<=n;i++)(inv[i]*=inv[i-1])%=mod;
  for(lo i=1;i<=c0;i++)
  {
    lo s=0;
    for(lo j=1;j<=i;j++)if(j&1)
      (s+=f[i-j]*C(i-1,j-1)%mod*fac[j-1]%mod)%=mod;
    f[i]=mod-s;
  }
  lo res=0;
  for(lo i=0;i<=c0;i++)for(lo j=0;j<=c1;j++)
  {
    if(!i&&j)continue;
    lo val=(!i&&!j?1:fac[i+j-1]*inv[i-1]%mod);
    (res+=f[i]*C(c0,i)%mod*C(c1,j)%mod*val%mod*pw[n-i-j]%mod)%=mod;
  }
  write(res);
}
/*
_|       _|_|_|_| _|_|_|_|
_|           _|   _|    _|
_|         _|     _|  _|_|
_|_|_|_| _|_|_|_| _|_|_|_|_|
*/
```
