我们先从 $n=2$ 入手，此时是二维平面。

先枚举起点的位置，即 $\sum\limits_{i=1}^{m_1}\sum\limits_{j=1}^{m_2}$。

再枚举直线斜率，可以表述为在~~每一个方向上一次走多少~~起点到终点的长度。
$$
\sum\limits_{i=1}^{m_1}\sum\limits_{j=1}^{m_2}\sum\limits_{d_1=1}^{m_1-i}\sum\limits_{d_2=1}^{m_2-j}\dbinom{\gcd(d_1,d_2)-1}{c-2}
$$
把 $d_1,d_2$ 对应求和号提前，式子变为：
$$
\sum\limits_{d_1=1}^{m_1-1}\sum\limits_{d_2=1}^{m_2-1}(m_1-d_1)(m_2-d_2)\dbinom{\gcd(d_1,d_2)-1}{c-2}
$$
接下来尝试推广到 $n$ 更大的情况，式子变为：
$$
\sum\limits_{d_1,d_2,\dots,d_n}\dbinom{\gcd(d_1,d_2,\dots,d_n)-1}{c-2}\prod\limits_{i=1}^n(m_i-d_i)
$$
枚举 $\gcd$，式子变为：
$$
\sum\limits_g\dbinom{g-1}{c-2}\sum\limits_{d_1,d_2,\dots,d_n}[\gcd(d_1,d_2,\dots,d_n)=g]\prod\limits_{i=1}^n(m_i-d_i)
$$
使用莫比乌斯反演，式子变为：
$$
\sum\limits_g\dbinom{g-1}{c-2}\sum\limits_{d_1,d_2,\dots,d_n}(\sum_{dg|d_1,d_2,\dots,d_n}\mu(d))\prod\limits_{i=1}^n(m_i-d_i)
$$
整理可得：
$$
\sum\limits_v(\sum\limits_{dg=v}\dbinom{g-1}{c-2}\mu(d))\sum\limits_{v|d_1,d_2,\dots,d_n}\prod\limits_{i=1}^n(m_i-d_i)
$$
把 $\prod$ 提到外面，式子变为：
$$
\sum\limits_v(\sum\limits_{dg=v}\dbinom{g-1}{c-2}\mu(d))\prod\limits_{i=1}^n\sum\limits_{v|d_i}(m_i-d_i)
$$
对于左半部分可以 $O(mc\log m)$ 预处理，右半部分直接 $O(nm)$ 计算即可通过，需要注意 $d$ 取值的边界。总复杂度 $O(Tnm+mc\log m)$。

可以使用整除分块来减少等差数列求和时带来的除法计算次数，常数更小。

更进一步的，在整除分块时可以把右半部分当成关于 $v$ 的多项式，能做到 $O(mc\log m+nmc+Tn^2\sqrt m)$。

代码：

```cpp
#include<bits/stdc++.h>
#define pii pair<int,int>
#define fi first
#define se second
#define mk make_pair
#define ll long long
#define ull unsigned long long
using namespace std;
const int N=1e5+10,LM=N-5,M=21,LM2=M-3,mod=1e4+7;
int mu[N];vector<int> p;bool isp[N];
void sieve(){
    mu[1]=1;
    for(int i=2;i<=LM;i++){
        if(!isp[i]){
            p.push_back(i);mu[i]=-1;
        }
        for(auto j:p){
            if(i*j>LM) break;
            isp[i*j]=1;mu[i*j]=-mu[i];
            if(i%j==0){mu[i*j]=0;break;}
        }
    }
}
int qp(int a,int b){
    int x=1;
    for(;b;b>>=1,a=1ll*a*a%mod)if(b&1) x=1ll*x*a%mod;
    return x;
}
int inv[M],C[M][N],f[M][N];
vector<int> d[N];
void init(){
    sieve();
    for(int i=0,now=1;i<=LM2;i++,now=now*i%mod) inv[i]=qp(now,mod-2);
    for(int i=1;i<=LM;i++){
        for(int j=0,now=1;j<=LM2;j++,now=now*(mod+i+1-j)%mod) C[j][i]=now*inv[j]%mod;
        for(int j=i;j<=LM;j+=i) d[j].push_back(i);
    }C[0][0]=1;
    for(int i=0;i<=LM2;i++){
        for(int j=1;j<=LM;j++){
            ull res=0;
            for(auto k:d[j]) res+=mod+C[i][k-1]*mu[j/k];
            f[i][j]=res%mod;
        }
    }
}
int n,c,m[M],m2[M];
void slv(){
    cin>>n>>c;
    for(int i=1;i<=n;i++) cin>>m[i];
    int mnvl=1e9;
    for(int i=1;i<=n;i++) mnvl=min(mnvl,m[i]-1),m2[i]=m[i]-1;
    int l=1,r=0;ull ans=0;
    while(l<=mnvl){
        r=mnvl;
        for(int i=1;i<=n;i++){
            m2[i]=(m[i]-1)/l;
            r=min(r,(m[i]-1)/m2[i]);
        }
        ull res=0;
        for(int i=l;i<=r;i++){
            ull now=f[c-2][i];
            for(int j=1;j<=n;j++){
                now=now*(m[j]*2-i-m2[j]*i)*m2[j]/2%mod;
            }res+=now;
        }ans+=res;
        l=r+1;
    }cout<<ans%mod<<'\n';
}
int main(){
    //freopen("1.in","r",stdin);
    //freopen("1.out","w",stdout);
    int t;cin>>t;init();
    while(t--) slv();
    return 0;
}

```
