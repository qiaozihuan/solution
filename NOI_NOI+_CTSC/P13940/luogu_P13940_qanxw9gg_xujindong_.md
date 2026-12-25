对于一个数论函数，考虑构建一个生成函数来表达狄利克雷卷积。定义无穷序列 $f$ 的狄利克雷生成函数（Dirichlet series generating function，DGF）为 $\tilde{F}(x)=\sum_{i=1}^{\infty}\frac{f_i}{i^x}$。这个形式是一个狄利克雷级数。

对于 $h=f\ast g$ 的 DGF，将 $\tilde{F}$ 和 $\tilde{G}$ 相乘，$\tilde{F}$ 的第 $i$ 项和 $\tilde{G}$ 的第 $j$ 项会贡献到 $\tilde{H}$ 的第 $ij$ 项。因此狄利克雷卷积就是 DGF 的乘法。交换律，结合律，对加法分配律都是显然的。逆元唯一性也可以从前往后递推出逆元。

我们需要定义 DGF 的导数和积分。导数的核心性质是线性性和莱布尼茨法则，也就是说我们定义出来的导子 $D$ 要满足 $D(f+g)=Df+Dg,D(fg)=D(f)\cdot g+f\cdot D(g)$。可以证明，满足这两条性质之后，定义积分作为逆运算，其他基本性质基本上就对了。对其他微分环也是如此。

如链式法则 $(f\circ g)'=(f'\circ g)g'$，其中 $f$ 是多项式/形式幂级数（要求复合能够形式收敛），$g$ 是 DGF。

先归纳证明 $(f^k(x))'=kf^{k-1}(x)f'(x)$：

$$\begin{aligned}(f^{k+1}(x))&=f(x)(f^k(x))'+f'(x)f^k(x)\\&=kf^k(x)f'(x)+f'(x)f^k(x)\\&=(k+1)f^k(x)f'(x)\end{aligned}$$

$$\begin{aligned}(f\circ g)'(x)&=\left(\sum_{i=0}^{\infty}f_ig^i(x)\right)'\\&=\sum_{i=1}^{\infty}f_iig^{i-1}(x)g'(x)\\&=(f'\circ g)(x)g'(x)\end{aligned}$$

积分换元等性质也可以证明。

现在来定义 DGF 的积分。对上面的定义式 $\tilde{F}(x)=\sum_{i=1}^{\infty}\frac{f_i}{i^x}$ 求导会得到 $D(\tilde{F}(x))=\sum_{i=1}^{\infty}\frac{-f_i\ln i}{i^x}$。带了个 $\ln$ 很坏，实际上我们只要任意点乘一个完全加性函数就是对的。设这个函数是 $h$：

$$\begin{aligned}D(\tilde F\tilde G)(x)&=\sum_{i=1}^n\frac{h(i)}{i^x}\sum_{ab=i}f_ag_b\\&=\sum_{i=1}^n\sum_{ab=i}(h(a)+h(b))\frac{f_a}{a^x}\frac{g_b}{b^x}\\&=\sum_{i=1}^n\sum_{ab=i}\frac{f_ah(a)}{a^x}\frac{g_b}{b^x}+\sum_{i=1}^n\sum_{ab=i}\frac{f_a}{a^x}\frac{g_bh(b)}{b^x}\\&=(D(\tilde F)\cdot\tilde G+\tilde F\cdot D(\tilde G))(x)\end{aligned}$$

任取一个非平凡的完全加性函数，如可重质因子数 $\Omega(n)$ 即可。

$\ln,\exp$ 用泰勒级数定义，$e^x=\sum_{i=0}^{\infty}\frac{x^i}{i!},\ln(1+x)=\sum_{i=1}^{\infty}\frac{(-1)^{i-1}}ix^i$，条件是 $\exp$ 常数项为 $0$，$\ln$ 常数项为 $1$。原来 $\exp$ 和 $\ln$ 的性质仍然满足，因为这些等式形如形式幂级数复合狄利克雷级数，外层的形式幂级数的系数序列相等。

$\ln$ 的做法一样，导完积回来，$\ln f(x)=\int\frac{f'(x)}{f(x)}\mathrm dx$。对 $\exp$，有 $g'(x)=(\exp f(x))'=g(x)f'(x)$，即 $g_i=\frac1{\Omega(n)}\sum_{d\mid i,d\ne i}g_df_{\frac id}\Omega(\frac id)$。暴力做都是 $O(n\log n)$ 的。这样当常数项为 $1$ 时有理次幂也解决了，$\ln$ 完乘 $k$ 再 $\exp$ 回来即可。

```cpp
#include<bits/stdc++.h>
using namespace std;
char buf1[2097152],*ip1=buf1,*ip2=buf1;
inline int getc(){
  return ip1==ip2&&(ip2=(ip1=buf1)+fread(buf1,1,2097152,stdin),ip1==ip2)?EOF:*ip1++;
}
template<typename T>void in(T&a){
  T ans=0;
  char c=getc();
  for(;c<'0'||c>'9';c=getc());
  for(;c>='0'&&c<='9';c=getc())ans=ans*10+c-'0';
  a=ans;
}
template<typename T,typename ...Args>void in(T&a,Args&...args){
  in(a),in(args...);
}
const int mod=998244353;
int n,k,pinv[20],prime[9597],o[100005],f[100005],g[100005];
bool vis[100005];
template<typename T>T qpow(T a,T b,T n,T ans=1){
  for(a%=n;b;b>>=1)b&1&&(ans=1ll*ans*a%n),a=1ll*a*a%n;
  return ans;
}
template<typename T>T inv(T a,T b){
  return qpow(a,b-2,b);
}
int o_init(int n,int prime[],int o[],bool vis[],int cnt=0){
  o[1]=0;
  for(int i=2;i<=n;i++)vis[i]=1;
  for(int i=2;i<=n;i++){
    if(vis[i])prime[++cnt]=i,o[i]=1;
    for(int j=1,v,p;i*prime[j]<=n;j++){
      p=prime[j],v=i*p,vis[v]=0,o[v]=o[i]+1;
      if(i%p==0)break;
    }
  }
  return cnt;
}
void dgfln(int n,int f[],int g[]){
  for(int i=1;i<=n;i++)g[i]=1ll*f[i]*o[i]%mod;
  for(int i=1;i<=n;i++)for(int d=2;i*d<=n;d++)g[i*d]=(g[i*d]-1ll*g[i]*f[d]%mod+mod)%mod;
  for(int i=1;i<=n;i++)g[i]=1ll*g[i]*pinv[o[i]]%mod;
}
void dgfexp(int n,int f[],int g[]){
  for(int i=1;i<=n;i++)g[i]=0;
  g[1]=1;
  for(int i=1;i<=n;i++){
    g[i]=1ll*g[i]*pinv[o[i]]%mod;
    for(int d=2;i*d<=n;d++)g[i*d]=(g[i*d]+1ll*g[i]*f[d]%mod*o[d])%mod;
  }
}
int main(){
  pinv[0]=pinv[1]=1,in(n,k),k=inv(k,mod),o_init(n,prime,o,vis);
  for(int i=2;i<=__lg(n);i++)pinv[i]=1ll*pinv[mod%i]*(mod-mod/i)%mod;
  for(int i=1;i<=n;i++)in(f[i]);
  dgfln(n,f,g);
  for(int i=1;i<=n;i++)g[i]=1ll*g[i]*k%mod;
  dgfexp(n,g,f);
  for(int i=1;i<=n;i++)cout<<f[i]<<(i==n?'\n':' ');
  return 0;
}
```
