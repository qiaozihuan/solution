> 好题，牛牛的一个套路。 —— <font color = black>$\textsf H$</font><font color = red>$\textsf {anghang}$</font>

给一种组合数学做法。



首先，容易发现每行恰好有两个棋子，而每列最多有两个棋子，那么答案就是把 $n$ 种棋子，每种两个，放入 $m$ 个无序二元组的方案数，每组元素不同，可以留空。

但是留空又是非常不好处理的，所以我们再进行转化，变成将 $m$ 种棋子，每种两个，放入 $n$ 个无序二元组且每组元素不相同的方案数（不一定要放完）。

我们记它为 $f(n,m)$，这就是我们想要求的答案。



**无序** 和 **二元组元素不相同** 的这两个限制都是不太好处理的，所以我们考虑把这两个东西去掉，

设 $g(n,m)$ 表示把 $m$ 种颜色的球，每种两个，放入 $2 \times n$ 个格子里面的方案数（格子有序），不一定要放完。

于是我们来枚举多少种颜色是放了两个的，多少种颜色只放了一个或者没有放，于是有
$$
g(n,m) = (2n)! \sum_{i=0}^{\min(m-n,n)} \frac {\binom m {n-i} \binom {m-n+i} {2i}} {2^{n-i}}
$$
上面的式子枚举了 $n-i$ 种颜色的球放了两个，所以有 $\binom {m} {n-i}$ 种选法，而剩下的 $m-n+i$ 种球放了一种或者根本没有放，而剩下的格子数量是 $2i$ 种，所以贡献是 $\binom {m-n+i} {2i}$。

在这里我们放球的方法是让前 $2n-2i$ 个格子放 $n-i$ 种颜色的球，每种两个，后面的 $2i$ 放其他颜色，而由于格子有序，所以要乘上 $(2n)!$。

由于前面相同颜色的球之间的交换是没有贡献的，所以我们需要除以 $2^{n-i}$。



同时，我们发现 $g(n,m)$ 也是可以用 $f(n,m)$ 表示出来的，具体来说，我们去枚举有多少个二元组的元素是相同的，还需要注意有序二元组和无序二元组的转化，也就是
$$
g(n,m) = \sum_{i=0}^{n} \binom n i A_{m}^{i} 2^{n-i} f(n-i,m-i)
$$
其中 $2^{n-i}$ 是让 $f(n-i,m-i)$ 中的二元组有序，而 $A_m^i$ 是给选出来的 $i$ 个相同二元组的球的颜色定序。

进行一些化简，我们得到
$$
\begin{aligned}
g(n,m) = & \sum_{i=0}^n \binom n i \frac {m!} {(m-i)!} 2^{n-i} f(n-i,m-i)
\\
\frac {g(n,m)} {m!} = & \sum_{i=0}^n \binom n i \frac {2^{n-i} f(n-i,m-i)} {(m-i)!}
\end{aligned}
$$
发现这里面的 $g$ 和 $f$ 所用到的 $n,m$ 之差是相同的，所以我们考虑换元，设
$$
\begin{aligned}
G(i) = & \frac {g(i,i-n+m)} {(i-n+m)!}
\\
F(i) = & \frac {2^i f(i,i-n+m)} {(i-n+m)!}
\end{aligned}
$$
于是原式就变成
$$
\begin{aligned}
G(n) = & \sum_{i=0}^n \binom n i F(n-i)
\\
= & \sum_{i=0}^n \binom n i F(i)
\end{aligned}
$$
这个形式就是一个标标准准的 **二项式反演** 的形式，那么我们想求的 $F(i)$ 就是
$$
\begin{aligned}
F(n) = & \sum_{i=0}^n \binom n i (-1)^{n-i} G(i) 
\\
= & \sum_{i=0}^n \binom n i (-1)^i G(n-i)
\end{aligned}
$$
那么
$$
\begin{aligned}
\frac {2^n f(n,m)} {m!} = & \sum_{i=0}^n (-1)^i \binom n i \frac {g(n-i,m-i)} {(m-i)!}
\\
f(n,m) = & \frac {m!} {2^n} \sum_{i=0}^n (-1)^i \binom n i \frac {g(n-i,m-i)} {(m-i)!}
\end{aligned}
$$
每次求 $g$ 的时间复杂度是 $\mathcal O(\min(m-n,n))$，所以总时间复杂度 $\mathcal O(\min (m-n,n) n)$。



```cpp
#include <bits/stdc++.h>
using namespace std;

const int N=2e5+5,H=998244353;
int n,m,fac[N],ifac[N],two[N],inv2;

int adc(int a,int b){return a+b>=H?a+b-H:a+b;}
int dec(int a,int b){return a<b?a-b+H:a-b;}
int mul(int a,int b){return 1ll*a*b%H;}
void add(int &a,int b){a=adc(a,b);}
void del(int &a,int b){a=dec(a,b);}

int qpow(int a,int b=H-2){
  int res=1;
  while(b){if(b&1) res=mul(res,a);a=mul(a,a),b>>=1;}
  return res;
}

void init(){
  fac[0]=two[0]=1;inv2=qpow(2);
  for(int i=1;i<N;i++) fac[i]=mul(i,fac[i-1]),two[i]=mul(inv2,two[i-1]);
  ifac[N-1]=qpow(fac[N-1]);
  for(int i=N-1;i>=1;i--) ifac[i-1]=mul(i,ifac[i]);
}

int binom(int n,int m){
  if(m<0||n<m) return 0;
  return mul(fac[n],mul(ifac[m],ifac[n-m]));
}

int g(int n,int m){
  int res=0;
  for(int i=0;i<=min(m-n,n);i++) add(res,mul(mul(binom(m,n-i),binom(m-n+i,2*i)),two[n-i]));
  return mul(res,fac[2*n]);
}

int f(int n,int m){
  int res=0;
  for(int i=0;i<=n;i++){
	if(i&1) del(res,mul(binom(n,i),mul(g(n-i,m-i),ifac[m-i])));
	else add(res,mul(binom(n,i),mul(g(n-i,m-i),ifac[m-i])));
  }
  return mul(mul(fac[m],two[n]),res);
}

int main(){
  /*2024.5.25 H_W_Y P4831 Scarlet loves WenHuaKe 二项式反演*/
  init();
  scanf("%d%d",&n,&m);
  printf("%d\n",f(n,m));
  return 0;
}
```
