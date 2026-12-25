赛时思路，可能绕了弯子。

对于一个分配的 $a$，方案数为 $\frac{m!}{a_1!a_2!\dots a_n!}$。

构造生成函数 $f(x)=\frac{x^0}{0!}+\frac{x^2}{2!}+\frac{x^4}{4!}+\dots=\cosh(x)=\frac{e^x+e^{-x}}2,g(x)=\frac{x^1}{1!}+\frac{x^3}{3!}+\frac{x^5}{5!}+\dots=\sinh(x)=\frac{e^x-e^{-x}}2$。

答案为 $m!\binom{n}{k}[x^m](f(x)^{n-k}g(x)^k)$。然后推一下式子：

$$\begin{aligned}
  m!\binom{n}{k}[x^m](f(x)^{n-k}g(x)^k) &=m!\binom{n}{k}2^{-n}[x^m]((e^x+e^{-x})^{n-k}(e^x-e^{-x})^k)\\
&=m!\binom{n}{k}2^{-n}[x^m]((\sum_{i=0}^{n-k}\binom{n-k}{i}e^{x(n-k-i)}e^{-xi})(\sum_{i=0}^k\binom{k}{i}(-1)^ie^{x(k-i)}e^{-xi}))\\
&=m!\binom{n}{k}2^{-n}[x^m](\sum_{i=0}^{n-k}\sum_{j=0}^{k}\binom{n-k}{i}\binom{k}{j}e^{x(n-k-i)}e^{-xi}e^{x(k-i)}e^{-xi})\\
&=m!\binom{n}{k}2^{-n}[x^m](\sum_{i=0}^{n-k}\sum_{j=0}^{k}\binom{n-k}{i}\binom{k}{j}(-1)^{j}e^{x(n-2i-2j)})\\
&=m!\binom{n}{k}2^{-n}[x^m](\sum_{i=0}^ne^{x(n-2i)}\sum_{j=0}^i(-1)^j\binom{n-k}{i-j}\binom{k}{j})
\end{aligned}$$

最后一步是改变枚举方式。其中有 $m![x^m]e^{x(n-2i)}=(n-2i)^m$，所以可以得到答案为：

$$\binom{n}{k}2^{-n}\sum_{i=0}^n(n-2i)^m(\sum_{j=0}^i(-1)^j\binom{n-k}{i-j}\binom{k}{j})$$

设 $h_i=\sum_{j=0}^i(-1)^j\binom{n-k}{i-j}\binom{k}{j}$，然后发现 $h_i=[x^i](1-x)^k(1+x)^{n-k}$（我去不早说）。

我会求导，设 $H(x)=(1-x)^k(1+x)^{n-k}$，则：

$$\begin{aligned}

H'(x)&=-k(1-x)^{k-1}(1+x)^{n-k}+(n-k)(1-x)^k(1+x)^{n-k-1}\\
&=(1-x)^k(1+x)^{n-k}(\frac{-k}{1-x}+\frac{n-k}{1+x})\\
&=(1-x)^k(1+x)^{n-k}(\frac{n-2k-nx}{1-x^2})
\end{aligned}$$

也就是 $(1-x^2)H'(x)=(n-2k-nx)H(x)$，摁到对应系数上就是 $(i+1)h_{i+1}=(n-2k)h_i-(n-i+1)h_{i-1}$，这就可以线性递推了。

实现还要注意，$(n-2i)^m$ 要在线性筛时线性预处理；组合数 $O(n)$ 算，因为空间上无法再存阶乘及其逆元的数组。

```cpp
#include<bits/stdc++.h>
#define ll long long
using namespace std;
const int M=3e7+5,P=998244353;
int n,m,k,ans;
int vis[M],vni[M],pw[M];
vector<int> pr;
void add(int&x,int y){
    if((x+=y)>=P)x-=P;
}int qp(int x,int y){
    int res=1;
    for(;y;y>>=1,x=(ll)x*x%P)
        if(y&1)res=(ll)x*res%P;
    return res;
}void init(){
    const int n=3e7+2;
    vni[1]=pw[1]=1;
    for(int i=2;i<=n;++i)
        vni[i]=P-(ll)(P/i)*vni[P%i]%P;
    for(int i=2;i<=n;++i){
        if(!vis[i])pr.push_back(i),pw[i]=qp(i,m);
        for(int p:pr){
            if((ll)i*p>n)break;
            vis[i*p]=1;
            pw[i*p]=(ll)pw[i]*pw[p]%P;
            if(i%p==0)break;
        }
    }
}int C(int n,int m){
    int res=1;
    for(int i=1;i<=n;++i)
        res=(ll)res*(m-n+i)%P,
        res=(ll)res*vni[i]%P;
    return res;
}signed main(){
    ios::sync_with_stdio(0);
    cin.tie(0),cout.tie(0);
    cin>>n>>m>>k,init();
    for(int i=0,tp=(n-k-k+P)%P,pc=0,cur=1,nc=0;i<=n;++i){
        int t=n-i-i,val=pw[abs(t)];
        if(t<0&&m%2==1)val=(P-val)%P;
        add(ans,(ll)val*cur%P);
        nc=((ll)vni[i+1]*((ll)tp*cur%P-(ll)(n-i+1)*pc%P)%P+P)%P;
        pc=cur,cur=nc;
    }cout<<(ll)ans*C(k,n)%P*qp(499122177,n)%P<<'\n';
    return 0;
}
```
