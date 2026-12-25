[> Problem Link <](https://www.luogu.com.cn/problem/P10322)  

这篇题解看起来很长，其实只是把步骤写的较为详细罢了，希望能够耐心看完。  

## 题意

能级：
$$
v(i)=
\begin{cases}
0 & d\nmid i^k\\
\text{最小的} \ k \ {使得} & d\mid i^k
\end{cases}
$$

所有箭在强化后的攻击力之和：  
$$ans=\sum_{i=1}^n i^{v(i)+1}$$

## 思路分析

### step1 换求和顺序

设 $f(k)$ 为所有能级为 $k$ 的箭的攻击力之和：
$$f(k)=\sum_{i=1}^n i^{k+1}[k=v(i)]$$

质因数分解 $d=\prod_{i=1}^{r} p_i^{t_i}$，记 $t_{max}$ 为最大的 $t_i$，有：  
$$ans=\sum_{i=1}^n i^{v(i)+1}=\sum_{k=1}^{t_{max}} f(k)$$

### step2 化简 $f(k)$
设 $d_k=\prod_{i=1}^{r} p_i^{\left\lceil\frac{t_i}{k}\right\rceil}$。  
那么有（充要条件）：$d\mid i^k\Leftrightarrow d_k\mid i$。  
所以有（充要条件）：$(v(i)=k)\Leftrightarrow (d_{k-1}\nmid i)\wedge(d_{k}\mid i)$。 

化简 $f(k)$：  

$$
f(k)=\sum_{i=1}^n i^{k+1}[k=v(i)]=
\begin{cases}
\sum_{i=1}^n i[d_{t_{max}}\nmid i] & k=0\\
\sum_{i=1}^n i^2[d_1\mid i] & k=1\\
\sum_{i=1}^n i^{k+1}[d_{k-1}\nmid i][d_{k}\mid i] & k>1
\end{cases}
$$

分别消去逻辑判断：

- 当 $k=0$ 时： 

$$
\begin{aligned}
\sum_{i=1}^n i[d_{t_{max}}\nmid i]
=&\sum_{i=1}^n i[1-d_{t_{max}}\mid i]\\
=&\sum_{i=1}^n i-\sum_{i=1}^n i[d_{t_{max}}\mid i]\\
=&\sum_{i=1}^n i-d_{t_{max}}\sum_{i=1}^{\left\lfloor\frac{n}{d_{t_{max}}}\right\rfloor} i\\
\end{aligned}
$$

- 当 $k=1$ 时：  

$$
\begin{aligned}
\sum_{i=1}^n i^2[d_1\mid i]
=&\sum_{i=1}^{\left\lfloor\frac{n}{d_1}\right\rfloor} (id_1)^2\\
=&d_1^2\sum_{i=1}^{\left\lfloor\frac{n}{d_1}\right\rfloor} i^2
\end{aligned}
$$

- 当 $k>1$ 时：  

$$
\begin{aligned}
\sum_{i=1}^n i^{k+1}[d_{k-1}\nmid i][d_{k}\mid i]
=&\sum_{i=1}^{\left\lfloor\frac{n}{d_k}\right\rfloor} (id_k)^{k+1}[d_{k-1}\nmid id_k]  \hspace{1cm} \color{#999999}<\text{换}\ i\to id_k>\\
=&d_k^{k+1}\sum_{i=1}^{\left\lfloor\frac{n}{d_k}\right\rfloor} i^{k+1}[1-\frac{d_{k-1}}{d_k}\mid i]\\
=&d_k^{k+1}\left(\sum_{i=1}^{\left\lfloor\frac{n}{d_k}\right\rfloor} i^{k+1}-\sum_{i=1}^{\left\lfloor\frac{n}{d_k}\right\rfloor} i^{k+1}[\frac{d_{k-1}}{d_k}\mid i]\right)\\
=&d_k^{k+1}\left(\sum_{i=1}^{\left\lfloor\frac{n}{d_k}\right\rfloor} i^{k+1}-\sum_{i=1}^{\left\lfloor\frac{\left\lfloor\frac{n}{d_k}\right\rfloor}{\frac{d_{k-1}}{d_k}}\right\rfloor} \left(i\frac{d_{k-1}}{d_k}\right)^{k+1}\right) \color{#999999}<\text{换}\ i\to i\frac{d_{k-1}}{d_k}>\\
=&d_k^{k+1}\sum_{i=1}^{\left\lfloor\frac{n}{d_k}\right\rfloor} i^{k+1}-d_{k-1}^{k+1}\sum_{i=1}^{\left\lfloor\frac{\left\lfloor\frac{n}{d_k}\right\rfloor}{\frac{d_{k-1}}{d_k}}\right\rfloor} i^{k+1}
\end{aligned}
$$

## 工程细节  


记 $sum(n,k)=\sum_{i=1}^ni^k$。  
这里等幂和可以 $\Theta(k\log k)$ 或 $\Theta(k^2)$ 计算。  
此时：

$$
f(k)=
\begin{cases}
sum(n,1)-d_{t_{max}}sum(\left\lfloor\frac{n}{d_{t_{max}}}\right\rfloor,1) & k=0\\
d_1^2sum(\left\lfloor\frac{n}{d_1}\right\rfloor,2) & k=1\\
d_k^{k+1}sum(\left\lfloor\frac{n}{d_k}\right\rfloor,k+1)-d_{k-1}^{k+1}sum(\left\lfloor\frac{\left\lfloor\frac{n}{d_k}\right\rfloor}{\frac{d_{k-1}}{d_k}}\right\rfloor,k+1)& k>1
\end{cases}
$$

当 $d=1$ 时注意特判为 $sum(n,2)$。

## 代码实现

```cpp
#include <bits/stdc++.h>
#define P 998244353ll
int64_t B[30]={1,499122176,166374059,0,565671800,0,308980395,0,565671800,0,892369952,0,247549973,0,166374060,0,624392049,0,203902097,0,293422811,0,947614962,0,247463393,0,167799576,0,56462502,0};
int64_t F[30]={1,1,2,6,24,120,720,5040,40320,362880,3628800,39916800,479001600,237554682,331032489,972509923,586493473,986189864,781263551,868586527,401576539,447152495,853155713,655938692,768863313,254940118,638976950,282223649,914551701,567646151};
int64_t T,n,d,D[30],t_max;
int64_t fpow(int64_t a,int64_t n) {
  int64_t ans=1;for(a%=P;n;n>>=1,(a*=a)%=P)if(n&1)(ans*=a)%=P;return ans;
}
int64_t sum(int64_t n,int64_t k){
  int64_t ans=0,i=k,ni=n=(n+1)%P;
  for(;i!=-1;--i,(ni*=n)%=P)ans+=(F[k+1]*fpow(F[i],P-2)%P*fpow(F[k+1-i],P-2)%P*B[i]%P*ni%P);
  return (ans%P*fpow(k+1,P-2)+P*P)%P;
}
int64_t f(int64_t k){
  if(k==0)return (sum(n,1)-D[t_max]*sum(n/D[t_max],1)%P+P)%P;
  if(k==1)return (D[1]*D[1]%P*sum(n/D[1],2))%P;
  return (fpow(D[k],k+1)*sum(n/D[k],k+1)%P-fpow(D[k-1],k+1)*sum(n/D[k]/(D[k-1]/D[k]),k+1)%P+P)%P;
}
int main() {
  std::ios_base::sync_with_stdio(0);
  std::cin.tie(0), std::cout.tie(0);
  std::cin>>T;
  while(T--){
    std::cin>>n>>d;
    if(d==1){std::cout<<sum(n,2)<<"\n";continue;}//特判
    std::map<int64_t,int64_t> p;//质因数分解
    for(int64_t i=2;i*i<=d;++i)while(!(d%i))++p[i],d/=i;
    if (d!=1)p[d]=1;
    t_max=0;for(auto[p_i,t_i]:p)t_max=std::max(t_max,t_i);
    for(int64_t i=1;i<=t_max;i++){//求D_i
      D[i]=1;for(auto[p_i,t_i]:p)D[i]*=fpow(p_i,int64_t(t_i/(i*1.0)+0.99));
    }
    //代入公式计算
    int64_t ans=0;for(int64_t k=0;k<=t_max;++k)ans+=f(k);
    std::cout<<ans%P<<"\n";
  }
  return 0;
}
```
