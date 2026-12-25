# 题解：P8967 追寻 | Pursuit of Dream

## 简要题意

在 $n$ 维空间中，你从原点 $(0,\dots,0)$ 出发，每一步随机选一个正方向走一个单位（坐标只增不减）；且每走一步有 $p=\sum_i p_i$ 的概率"散入天际"，并以概率 $p_i$ 从地点 $a_i$ 重新开始。求期望需要多少步才能走到梦想点 $d$。

## 思路

设 $f(x)$ 为从点 $x$ 出发到达 $d$ 的期望步数，$R=\sum_{i=1}^{k}p_i f(a_i)$。一步之内要么走到某个邻点，要么重启，故：

$$f(x)=1+\frac{1-p}{n}\sum_{h=1}^{n}f(x+e_h)+R\qquad(x\neq d)$$

注意到坐标只增不减，一旦某维越过 $d_h$ 便再也回不到 $d$，只能等重启。所以"越界区域"（存在某维 $>d_h$）整体是一个状态，记其值为 $g$。在越界点，下一步要么继续越界（概率 $1-p$）要么重启（概率 $p$），于是：

$$g=1+(1-p)g+R\implies g=\frac{1+R}{p}$$

令 $c=1+R$，$f(x)=c\,\phi(x)$，则 $\phi$ 满足 $\phi(d)=0$ 且越界处 $\phi=\dfrac1p$，解这个线性递推得：

$$\phi(x)=\frac1p\Big(1-\binom{|d-x|}{d-x}\,q^{|d-x|}\Big),\qquad q=\frac{1-p}{n},\quad |d-x|=\sum_{h}(d_h-x_h)$$

其中 $\binom{|d-x|}{d-x}$ 为多重组合数。再代回 $R=c\sum_i p_i\phi(a_i)$ 与 $c=1+R$ 联立：

$$f(0)=\frac{\ 1-\binom{D}{d_1,\dots,d_n}q^{D}\ }{\displaystyle\sum_{a_i\le d}p_i\binom{|d-a_i|}{d-a_i}q^{|d-a_i|}},\qquad D=\sum_{h=1}^{n}d_h$$

求和只对满足 $a_i\le d$（逐维）的重启点进行。多重组合数 $\binom{m}{v_1,\dots,v_n}=\dfrac{m!}{\prod_h v_h!}$，预处理阶乘与逆元后 $O(1)$ 求出。时间复杂度 $\mathcal O(D+kn)$，其中 $D\le10^7$。

## Code

```c++
#include<iostream>
#include<vector>
#define IOS ios::sync_with_stdio(false),cin.tie(0),cout.tie(0)
using namespace std;
const int MOD=998244353;
const int N=1e7+5;
int n,k,D;
int fac[N],ifac[N];
int qpow(int a,int b)
{
    int r=1;
    while(b)
    {
        if(b&1) r=1ll*r*a%MOD;
        a=1ll*a*a%MOD;
        b>>=1;
    }
    return r;
}
void Init(int n)
{
    fac[0]=1;
    for(int i=1;i<=n;i++)
        fac[i]=1ll*fac[i-1]*i%MOD;
    ifac[n]=qpow(fac[n],MOD-2);
    for(int i=n;i>=1;i--)
        ifac[i-1]=1ll*ifac[i]*i%MOD;
}
int main()
{
    IOS;
    cin>>n>>k;
    vector<int>d(n);
    D=0;
    for(int i=0;i<n;i++)
        cin>>d[i],D+=d[i];
    Init(D);
    vector<vector<int>>a(k,vector<int>(n));
    vector<int>x(k);
    for(int i=0;i<k;i++)
    {
        for(int j=0;j<n;j++)
            cin>>a[i][j];
        cin>>x[i];
    }
    int inv1e8=qpow(100000000,MOD-2),invn=qpow(n,MOD-2);
    long long P=0;
    for(int i=0;i<k;i++)
        P=(P+x[i])%MOD;
    P=P*inv1e8%MOD;
    int q=(1-P+MOD)%MOD*invn%MOD;
    int R0=fac[D];
    for(int j=0;j<n;j++)
        R0=1ll*R0*ifac[d[j]]%MOD;
    R0=1ll*R0*qpow(q,D)%MOD;
    long long Sigma=0;
    for(int i=0;i<k;i++)
    {
        bool ok=true;
        for(int j=0;j<n;j++)
            if(a[i][j]>d[j]){ok=false;break;}
        if(!ok) continue;
        int m=0;
        for(int j=0;j<n;j++)
            m+=d[j]-a[i][j];
        int Ra=fac[m];
        for(int j=0;j<n;j++)
            Ra=1ll*Ra*ifac[d[j]-a[i][j]]%MOD;
        Ra=1ll*Ra*qpow(q,m)%MOD;
        int p_i=1ll*x[i]%MOD*inv1e8%MOD;
        Sigma=(Sigma+1ll*p_i*Ra)%MOD;
    }

    int ans=1ll*(1-R0+MOD)%MOD*qpow(Sigma,MOD-2)%MOD;
    cout<<ans<<'\n';
    return 0;
}
```
“遇到自己喜欢的人或事情的时候，千万不要放弃”

“要一直追寻下去…”

“因为即使成功希望渺茫，也有可能”

哪怕一次次散入天际，也终会抵达那片星辰。
