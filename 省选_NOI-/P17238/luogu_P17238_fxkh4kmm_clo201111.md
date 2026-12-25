### 5/10pts
$$a_k=\sum_{i=1}^n\sum_{j=1}^n\operatorname{gcd}(ij,k)=\sum_{i=1}^n\sum_{j=1}^n\sum_{d\mid ij\wedge d\mid k}\phi(d)=\sum_{d|k}\phi(d)\cdot cnt_d$$
其中 $cnt_d$ 为满足 $1\leq i,j\leq n$，$d\mid ij$ 的 $(i,j)$ 数量。

于是对于每个 $1\leq d\leq n$，我们可以预处理 $cnt_d$：枚举 $i,j$ 再枚举 $ij$ 的约数，将这些约数的 $cnt$ 自增一。这部分时间复杂度为 $O(n^3)$。然后再对每个 $1\leq k\leq n$，枚举 $k$ 的约数 $d$，对 $\phi(d)\cdot cnt_d$ 求和，时间复杂度 $O(n^2\sqrt n)$。总的时间复杂度 $O(n^3)$，可以通过子任务 $1$。

:::info[Code]
顺便把 $m=2$ 的也写了。
```cpp
#include<iostream>
#include<stdlib.h>
#include<algorithm>
#include<string.h>
#include<numeric>
#include<vector>
#include<set>
#include<queue>
using namespace std;
int n,mod;
long long ans;
int a[5000005],cnt[5000005];
__inline int Euler(int n) {
  int res=n;
  for(int i=2;1ll*i*i<=n;i++)
    if(n%i==0) {
      res=res-res/i;
      while(n%i==0) {
        n=n/i;
	  }
	}
  if(n>1)
    res=res-res/n;
  return res;
}
int main() {
  ios::sync_with_stdio(0);
  cout.tie(0);
  cin>>n>>mod;
  if(mod==2) {
    for(int k=1;k<=n;k++)
      if(k%2)
        a[k]=n%2;
      else
        a[k]=((n+1)>>1)%2;
  }
  else {
    for(int i=1;i<=n;i++)
      for(int j=1;j<=n;j++) {
        for(int d=1;d<=n && 1ll*d*d<=1ll*i*j;d++)
          if((1ll*i*j)%d==0) {
            cnt[d]++;
            if(1ll*d*d!=1ll*i*j && 1ll*i*j/d<=n)
              cnt[1ll*i*j/d]++;
          }
      }
    for(int k=1;k<=n;k++)
      for(int d=1;d<=k;d++) {
        if(k%d==0)
          a[k]=(a[k]+1ll*Euler(d)*cnt[d])%mod;
      }
  }
  for(int k=1;k<=n;k++)
    ans=(ans^(1ll*k*a[k]));
  cout<<ans<<'\n';
}
```
:::

### 100pts
开始用到一些数论知识了：Dirichlet 卷积。[不会的移步 P5495](https://www.luogu.com.cn/problem/P5495)。

众所周知，通过 Dirichlet 卷积，我们可以在 $O(n\ln\ln n)$ 的时间复杂度内对每个 $1\leq k\leq n$ 求出 $\sum_{i\mid k} g(i)$。这里 $g(i)$ 即 $\phi(i)\cdot cnt_i$。

设 $g=\operatorname{gcd}(i,d)$，则 $d\mid ij$ 即 $\dfrac{d}{g}\mid j$。按 $g$ 进行分类，对于相同的 $g$，$j$ 的个数显然为 $\left\lfloor\dfrac{ng}{d}\right\rfloor$，$i$ 的个数为满足 $1\leq x\leq\left\lfloor\dfrac{n}{g}\right\rfloor$，$\operatorname{gcd}\left(x,\dfrac{d}{g}\right)=1$ 的 $x$ 的个数，记它为 $f\left(\left\lfloor\dfrac{n}{g}\right\rfloor,\dfrac{d}{g}\right)$。于是根据乘法原理，
$$cnt_d=\sum_{g\mid d}\left\lfloor\dfrac{ng}{d}\right\rfloor f\left(\left\lfloor\dfrac{n}{g}\right\rfloor,\dfrac{d}{g}\right)$$
显然，求出 $f$ 后求 $cnt$ 的时间复杂度为 $O(n\ln n)$。

那么问题转为求 $f\left(\left\lfloor\dfrac{n}{g}\right\rfloor,y\right)$，即不超过 $\left\lfloor\dfrac{n}{g}\right\rfloor$ 且与 $y$ 互质的正整数个数。注意到
$$f\left(\left\lfloor\dfrac{n}{g}\right\rfloor,y\right)=\sum_{1\leq x\leq\left\lfloor\frac{n}{g}\right\rfloor\wedge\operatorname{gcd}(x,y)=1} 1=\sum_{i\mid y}\mu(i)\left\lfloor\dfrac{n}{gi}\right\rfloor$$
枚举 $g$，$i$ 求得 $\mu(i)\left\lfloor\dfrac{n}{gi}\right\rfloor$，再求一遍 Dirichlet 前缀和即可求得所有 $f$，从而再求得 $cnt$ 和 $a$。对于 Möbius 函数和欧拉函数，用筛素数的方式预处理出即可。时间复杂度 $O(n\ln n\ln\ln n)$。整个过程共求两遍 Dirichlet 前缀和。

当然这个复杂度是比较危险的，需要卡时。对于 $f$ 不能开 $n\times n$ 的数组，而为了避免使用 `vector` 或指针动态分配内存拖慢效率，首先对 $g$ 分类时可以用整除分块的思想，对于相同的 $g$，我们可以直接对 $f$ 进行原地修改赋初始值，然后求 Dirichlet 前缀和求得最终的 $f$，接着马上用 $f$ 计算 $cnt$，这样 $f$ 只需要开 $O(n)$ 的空间又保证了效率。当然最重要的是，计算 $f$，$cnt$，$a$ 的时候**不要边算边取余数**！这会严重拖慢效率，直接用 $64$ 位整数计算取余数之前的结果，最后统计输出的答案时再取余数。

AC Code：
```cpp
#include<iostream>
#include<stdlib.h>
#include<algorithm>
#include<string.h>
#include<numeric>
#include<vector>
#include<cstdbool>
#include<set>
#include<queue>
using namespace std;
int n,mod;
long long ans;
int miu[5000005],Euler[5000005];
_Bool isprime[5000005];
long long a[5000005],f[5000005];
__inline void preprocess() {
  miu[1]=Euler[1]=1;
  static int prime[5000005];
  fill(isprime,isprime+n+1,1);
  isprime[0]=isprime[1]=0;
  int cnt=0;
  for(int i=2;i<=n;i++) {
    if(isprime[i]) {
      prime[++cnt]=i;
      miu[i]=-1;
      Euler[i]=i-1;
    }
    for(int j=1;j<=cnt && 1ll*i*prime[j]<=n;j++) {
      isprime[i*prime[j]]=0;
      if(i%prime[j]==0) {
        miu[i*prime[j]]=0;
        Euler[i*prime[j]]=Euler[i]*prime[j];
        break;
	  }
	  else {
		miu[i*prime[j]]=-miu[i];
		Euler[i*prime[j]]=Euler[i]*(prime[j]-1);
	  }
	}
  }
}
int main() {
  ios::sync_with_stdio(0);
  cout.tie(0);
  cin>>n>>mod;
  preprocess();
  for(int lg=1,rg;lg<=n;lg=rg+1) {
    rg=n/(n/lg);
    for(int i=1;i<=n/lg;i++)
      f[i]=n/lg/i*miu[i];
    for(int i=2;i<=n/lg;i++)
      if(isprime[i]) {
        for(int j=1;1ll*i*j<=n/lg;j++)
          f[i*j]+=f[j];
	  }
	for(int i=1;i<=n/lg;i++)
	  for(int g=lg;g<=rg;g++) {
	    a[i*g]+=(1ll*n/i*f[i]);
	  }
  }
  for(int i=1;i<=n;i++)
    a[i]*=Euler[i];
  for(int k=2;k<=n;k++)
    if(isprime[k]) {
      for(int i=1;1ll*k*i<=n;i++)
        a[k*i]+=a[i];
	}
  for(int k=1;k<=n;k++) {
    a[k]%=mod;
    ans=(ans^(k*a[k]));
  }
  cout<<ans<<'\n';
}

```
[AC 记录](https://www.luogu.com.cn/record/292645973)
