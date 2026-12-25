### P14139 题解

#### 前言

想到反函数了没想到把反函数反过来，~~我是杂鱼 QAQ~~ 

#### 思路

考虑到，$y=\dfrac{x^2}{n}$ 相当于 $x=\sqrt{ny}$，所以将原函数 $y=\sqrt{nx}$ 按 $y=x$ 翻转。

对于函数线上的每个整点，会被两个函数计算两遍，否则只计算一遍。

考虑重复计算的点有多少，相当于 $\dfrac{x^2}{n} = k$ 中不同的 $x$ 的值，其中 $k$ 为整数。

相当于有多少个 $x^2$ 是 $n$ 的倍数。设 $n=p^2q$，其中 $p^2$ 为 $n$ 的最大平方数因子。相当于 $x^2=kp^2q$。所以 $kq$ 要为完全平方数。因此 $k=r^2q$，其中 $r^2$ 为 $k$ 的最大平方数因子。

因为 $x\le n$，所以 $x^2 \le n^2$。推出 $k \le n$，所以 $r^2q \le p^2q$，$r \le p$。所以 $r$ 的取值有 $p$ 种，得出 $\dfrac{x^2}{n} = k$ 中不同的 $x$ 值有 $p$ 种，即为 $n$ 的最大质因子。

考虑怎么求 $n$ 的最大质因子，因为 $n \le 10^{18}$，显然可以筛出 $n$ 中 $1 \sim 10^6$ 中的所有质因子，剩下的部分若其为完全平方数则最大平方因子乘上剩下的部分，否则剩下的部分一定不包含平方因子，证明显然。

#### 代码

```cpp
#include<bits/stdc++.h>
#define int long long
using namespace std;
bool isprime[1014514];
int prime[1014514],cnt=0;
void init(int n){
    for(int i=2;i<=n;i++)isprime[i]=true;
    for(int i=2;i<=n;i++){
        if(!isprime[i])continue;
        for(int j=i*2;j<=n;j+=i)isprime[j]=false;
    }
    for(int i=2;i<=n;i++)if(isprime[i])prime[++cnt]=i;
}
const int mod=1000000007;
main(){
    int t;
    cin>>t;
    init(1e6);
    while(t--){
        int n,n1;
        cin>>n;
        n1=n;
        int ans=1;
        for(int i=1;i<=cnt;i++){
            int p=prime[i];
            while(n%(p*p)==0)n/=(p*p),ans*=p;
            if(n%p==0)n/=p;
        }
        if(n!=1){
            int x=sqrt(n);
            if(x*x==n)ans*=x;
        }
        n1%=mod;ans%=mod;
        cout<<(n1*n1%mod+ans)%mod<<endl;
    }
}
```
