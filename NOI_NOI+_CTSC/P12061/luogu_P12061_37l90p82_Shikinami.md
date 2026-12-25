好题啊。补充一下其他题解没讲到的细节。

首先考虑每个人的最优策略。第一个人肯定随便选，不妨钦定为锁 $1$ 和钥匙 $1$，而第二个人有几种可能选法：

- 选锁 $1$ 和另一个钥匙。
- 选另一个锁和钥匙 $1$。
- 选另一个锁和另一个钥匙。

可以发现前两种成功概率均为 $\dfrac{1}{L+K-1}$，第三种一定不优。具体地，第二种情况可再造 $K$ 个假锁，钥匙 $1$ 均匀匹配真锁和假锁，刚好匹配到所选锁的概率即为成功概率。

再考虑第三个人，此时一定是延续第二个人的决策，仍选锁 $1$ 或仍选钥匙 $1$，形成两种策略。可以发现成功概率仍为 $\dfrac{1}{L+K-1}$，后面的人也一样。

如此操作下去，有几种可能情况：

- 所有人坚持尝试锁 $1$，最后打开了。
- 所有人坚持用钥匙 $1$ 打开了某个锁。
- 所有人坚持用钥匙 $1$ 最后发现它是假的。

对于前两种情况，整个局面少了一个锁和一个真钥匙。第三种情况少了一个假钥匙。三种情况均没有得到任何额外信息。

此时状态也很显然了：设 $f(l,k,i)$ 表示 $L=l,K=k$ 时第 $i$ 个操作的人期望成功次数。

对于情况一，首先第二个人要选策略一，概率 $\dfrac{l-1}{2l+k-2}$，因为第二个人总共有 $2l+k-2$ 种锁钥组合可选。对于第 $i$ 个人，再乘上轮到他且成功的概率 $\dfrac{1}{l+k}$，即可得到

$$
f(l,k,i)\xleftarrow[j]{+}\dfrac{l-1}{2l+k-2}\times\dfrac{1}{l+k}\times \Big[f(l-1,k,i-j)+[j\equiv i]\Big]
$$

这里枚举了 $j$ 表示第 $j$ 轮猜测成功，加上的贡献表示是否由第 $i$ 个人猜出。$i-j$ 是模意义下的。

情况二类似，

$$
f(l,k,i)\xleftarrow[j]{+}\dfrac{l+k-1}{2l+k-2}\times\dfrac{1}{l+k}\times \Big[f(l-1,k,i-j)+[j\equiv i]\Big]
$$

情况三，

$$
f(l,k,i)\xleftarrow{+}\dfrac{l+k-1}{2l+k-2}\times\dfrac{k}{l+k}\times f(l,k-1,i-l)
$$

这里 $\dfrac{k}{l+k}$ 是钥匙 $1$ 为假的概率。于是就可以得到一个 $O(nLK(L+K))$ 的做法。

```cpp
for(int l=1;l<=L;l++)
{
  for(int k=0;k<=K;k++)
  { // 注意下标从 0 开始，下面贡献略有不同
    for(int i=0;i<n;i++)
    {
      ll p1=(l-1)*inv[2*l+k-2]%mod*inv[l+k]%mod;
      ll p2=(l+k-1)*inv[2*l+k-2]%mod*inv[l+k]%mod;
      if(l==1&&k==0)p1=inv[l+k],p2=0; // 特判防止除 0
      for(int j=1;j<=l;j++)
      { // 1
        add(f[l][k][i],p1*(f[l-1][k][(n*M+i-j)%n]+((j-1)%n==i))%mod);
      } // 这里 j-1，与公式中略有不同
      // 3，注意 k>0
      if(k)add(f[l][k][i],p1*k%mod*f[l][k-1][(n*M+i-l)%n]%mod);
      for(int j=1;j<=l+k;j++)
      { // 2
        add(f[l][k][i],p2*(f[l-1][k][(n*M+i-j)%n]+((j-1)%n==i))%mod);
      }
    }
  }
}
```

前两种用前缀和优化即可做到 $O(nLK)$。

```cpp
#include <bits/stdc++.h>

using std::cin;
typedef long long ll;
constexpr int N=100,M=5e3+114,mod=1e9+7;
int n,L,K;
ll inv[M*2],f[M][N][N],g[M][N][N];
void add(ll &x,ll y){(x+=y)>=mod&&(x-=mod);}

int main()
{
  cin.tie(nullptr)->sync_with_stdio(false);
  cin>>n>>L>>K;
  inv[1]=1;
  for(int i=2;i<M*2;i++)inv[i]=(mod-mod/i)*inv[mod%i]%mod;
  for(int l=1;l<=L;l++)
  {
    for(int k=0;k<=K;k++)
    {
      for(int i=0;i<n;i++)
      {
        ll p1=(l-1)*inv[2*l+k-2]%mod*inv[l+k]%mod;
        ll p2=(l+k-1)*inv[2*l+k-2]%mod*inv[l+k]%mod;
        if(l==1&&k==0)p1=inv[l+k],p2=0;
        // for(int j=1;j<=l;j++)
        // {
        // 	add(f[l][k][i],p1*(f[l-1][k][(n*M+i-j)%n]+((j-1)%n==i))%mod);
        // }
        auto get=[&](int o){return (g[l-1][k][n-1]*(o/n)+g[l-1][k][o%n])%mod;};
        add(f[l][k][i],p1*(mod+get(n*M+i-1)-get(n*M+i-l-1)+(l-1-i+n)/n)%mod);
        if(k)add(f[l][k][i],p1*k%mod*f[l][k-1][(n*M+i-l)%n]%mod);
        // for(int j=1;j<=l+k;j++)
        // {
        // 	add(f[l][k][i],p2*(f[l-1][k][(n*M+i-j)%n]+((j-1)%n==i))%mod);
        // }
        add(f[l][k][i],p2*(mod+get(n*M+i-1)-get(n*M+i-l-k-1)+(l+k-1-i+n)/n)%mod);
        if(i)g[l][k][i]=g[l][k][i-1];
        add(g[l][k][i],f[l][k][i]);
        // fprintf(stderr,"%d %d %d: %lld\n",l,k,i,f[l][k][i]);
      }
    }
  }
  for(int i=0;i<n;i++)printf("%lld ",f[L][K][i]);
  return 0;
}
```
