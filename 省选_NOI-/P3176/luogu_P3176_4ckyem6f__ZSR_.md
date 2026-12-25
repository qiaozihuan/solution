### [P3176 [HAOI2015] 数字串拆分](https://www.luogu.com.cn/problem/P3176)

$f$ 很好求，$f_{i}=\sum_{j=1}^{m} f_{i-j}$。观察到 $m$ 很小，大概率是要用到矩阵优化，这也很简单，跟斐波那契数列的矩阵加速是一样的，无非就是从两个的和变成了最多五个的和。重点考虑 $g$ 怎么求。

先想这样一个问题：如果没有这个 $f$，我们要求一个大数把它按位分成若干个数后的所有情况的和怎么求。很简单，令 $dp_{i}$ 表示考虑划分这个数的从高到低的前 $i$ 位的所有情况的和。转移就是 $dp_{i}=\sum_{j=1}^{i-1} dp_{j}+num_{j+1 \sim i}$。求 $num$ 很简单，只要每次加上最高位就可以了，但是我们怎么求 $f$ 呢？令 $f$ 的转移矩阵为 $fac$，那么有 $f(A+B)=fac^{A+B}$，根据矩阵的结合率，$fac^{A+B}=fac^A \times fac^B$，所以 $f(A+B)=f(A) \times f(B)$。那么这样我们就可以求了，只要每次不断乘上最高位的 $f$。但是 $s$ 最多有 $500$ 位，直接每次算快速幂肯定不行，并且我们只会用到 $10$ 的倍数次幂，因此我们要预处理 $fac$ 的 $10$ 的倍数次方。

这样的话就可以通过这道题了。

code
```
#include <bits/stdc++.h>
using namespace std;
const int N=510,mod=998244353;
int n,m;
char str[N];
struct Matrix{
    int c[6][6];
    Matrix() {memset(c,0,sizeof c);}
    Matrix operator* (const Matrix &t) const
    {
        Matrix res;
        for (int i=1;i<=m;++i)
        {
            for (int k=1;k<=m;++k)
            {
                int tmp=c[i][k];
                for (int j=1;j<=m;++j)
                {
                    res.c[i][j]=(res.c[i][j]+1ll*tmp*t.c[k][j]%mod)%mod;
                }
            }
        }
        return res;
    }
    Matrix operator+ (const Matrix &t) const
    {
        Matrix res;
        for (int i=1;i<=m;++i)
        {
            for (int j=1;j<=m;++j)
            {
                res.c[i][j]=(c[i][j]+t.c[i][j])%mod;
            }
        }
        return res;
    }
}fac[N],dp[N];
inline Matrix ksm(Matrix a,int b)
{
    Matrix res;
    for (int i=1;i<=m;++i) res.c[i][i]=1;
    while (b)
    {
        if (b&1) res=res*a;
        a=a*a;
        b>>=1;
    }
    return res;
}
int main()
{
    ios::sync_with_stdio(false);
    cin.tie(0);
    cin>>str+1>>m;
    n=strlen(str+1);
    for (int i=1;i<=m;++i) fac[0].c[i][1]=1;
    for (int i=2;i<=m;++i) fac[0].c[i-1][i]=1;
    for (int i=1;i<=n;++i) fac[i]=ksm(fac[i-1],10);
    for (int i=1;i<=n;++i)
    {
        Matrix cur=ksm(fac[0],str[i]-'0');
        for (int j=i-1;j;--j)
        {
            dp[i]=dp[i]+dp[j]*cur;
            cur=cur*ksm(fac[i-j],str[j]-'0');
        }
        dp[i]=dp[i]+cur;
    }
    cout<<dp[n].c[1][1]<<endl;
    return 0;
}
```
