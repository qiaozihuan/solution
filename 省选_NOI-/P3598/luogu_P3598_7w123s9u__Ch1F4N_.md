$\text{lcm}$ 在值域过大没法枚举质因子贡献的情况下几乎没法处理，先 $\gcd-\text{lcm}$ 容斥一下，考虑 $\gcd_i(f(a_i))$ 有没有比较好的表示方法。

考虑化简 $f$，结合 $x \bmod 10^9+7 \not = 1$ 容易想到 $f(n) = \frac{x^{n+1}}{x-1}$。

令 $a_i \gets a_i+1$，$\frac{1}{x-1}$ 可以整个提出来，于是只需要考察 $\gcd_i(x^{a_i}-1)$ 的形式。

不妨令 $m<n$，观察 $\gcd(x^n-1,x^m-1)$，有：$\gcd(x^n-1,x^m-1)=\gcd(x^n-x^m,x^m-1)=\gcd(x^m(x^{n-m}-1),x^m-1)$，注意到 $x^m,x^m-1$ 互质，所以有 $\gcd(x^n-1,x^m-1)=\gcd(x^m-1,x^{n-m}-1)$套一下辗转相除得到 $\gcd(x^n-1,x^m-1)=x^{\gcd(n,m)}-1$。

$\gcd-\text{lcm}$ 容斥之后，需要求出 $\prod_{S \subseteq \{1,2,3,\dots,n\}} (x^{\gcd_{i \in S}(a_i)}-1)^{|S|+1}$。

考虑先 $O(n \sqrt {a_i} \log n)$ 地找出所有可能出现的 $\gcd$ 值，我们要对其中每个值域求出 $\gcd$ 恰好为其的集合个数，考虑容斥一下，我们对于其中每个值求出 $\gcd$ 为其倍数的集合个数，并记为 $f_i$，那么我们最后要求的 $g_i$ 满足 $\sum_{j|i} g_j=f_i$，考虑这样一个容斥过程：从大往小遍历 $i$，先令 $g_i \gets f_i$，然后让 $g_i$ 减去所有 $g_{i \times j}$，由于这个是一个枚举倍数的过程，考虑用 Dirichlet 前缀和的方法（高维差分）优化一下，枚举所有质因子 $w$，从小往大枚举 $d$ 让 $f_d \gets f_d - f_{d \times w}$，最后得到的 $f$ 数组就是我们要求的 $g$，这样做时间复杂度为 $O(n \times d(a_i) \times w(a_i))$，可以通过。


```cpp
#include<bits/stdc++.h>
using namespace std;
#define int long long
const int mod = 1e9+7;
set<int> S;
unordered_map<int,int> dp[2];
set<int> w;
const int maxn = 114;
int n,a[maxn];
int qpow(int a,int b){
    int res=1;
    for(int i=0;i<31;i++){
        if((1<<i)&b) res=res*a%mod;
        a=a*a%mod;
    }
    return res;
}
int Qpow(int a,int b){
    int res=1;
    for(int i=0;i<31;i++){
        if((1<<i)&b) res=res*a%(mod-1);
        a=a*a%(mod-1);
    }
    return res;
}
int X;
signed main(){
    ios::sync_with_stdio(0);
    cin.tie(0),cout.tie(0);
    cin>>X>>n;
    X%=mod;
    for(int i=1;i<=n;i++){
        cin>>a[i];
        a[i]++;
        set<int> s;
        for(int j=1;j*j<=a[i];j++){
            if(a[i]%j==0) S.insert(j),s.insert(j);
            if(a[i]%(a[i]/j)==0) S.insert(a[i]/j),s.insert(a[i]/j);
        }
        int u=a[i];
        for(int j:s){
            if(j==1) continue;
            if(u%j==0){
                w.insert(j);
                while(u%j==0) u/=j;
            }
        }
    }
    for(int x:S){
        int cnt=0;
        for(int i=1;i<=n;i++){
            if(a[i]%x==0) cnt++;
        }
        dp[0][x]=(Qpow(2,cnt-1)+(mod-1)-1)%(mod-1);
        dp[1][x]=Qpow(2,cnt-1);
    }
    for(int x:w){
        auto d=S.begin();
        while(d!=S.end()){
            if((*d)%x==0){
                dp[0][(*d)/x]=(dp[0][(*d)/x]+(mod-1)-dp[0][(*d)])%(mod-1);
                dp[1][(*d)/x]=(dp[1][(*d)/x]+(mod-1)-dp[1][(*d)])%(mod-1);
            }
            d++;
        }
    }
    for(int x:S){
        dp[0][x]=qpow((qpow(X,x)+mod-1)%mod,dp[0][x]);
        dp[1][x]=qpow((qpow(X,x)+mod-1)%mod,dp[1][x]);
    }
    int res=1;
    for(int x:S){
        res=res*dp[1][x]%mod*qpow(dp[0][x],mod-2)%mod;
    }
    res=res*qpow(X-1,mod-2)%mod;
    cout<<res<<"\n";
    return 0;
}
```
