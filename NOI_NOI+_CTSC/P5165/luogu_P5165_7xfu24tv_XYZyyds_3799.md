## 题意

见题面。

## 思路

设 $E _ x$ 表示从位置 $x$ 走到 $0$ 的期望步数，容易得出边界条件 $E _ 0 = 0 , E _ n = E _ {n - 1} + 1$。

对于 $0 < x < n$，我们有：

$$E _ x = \frac{p}{q} E _ {x - 1} + \frac{q - p}{q} E _ {x + 1} + 1$$

两边同乘 $q$ 化简得：

$$q E _ x = p E _ {x - 1} + (q - p) E _ {x + 1} + q$$

移项整理，得到递推式：

$$E _ {x + 1} = \frac{q}{q - p} E _ x - \frac{p}{q - p} E _ {x - 1} - \frac{q}{q - p}$$

有了递推式，就可以 $O(n)$ 递推出 $E _ 1$ 与 $E _ n$ 的关系，再回代求出 $E _ m$，拿到 $70$ 分。

考虑优化。

注意到上面的递推式可以表示为**二阶非齐次线性递推**形式：

$$E _ {x + 1} = A \cdot E _ x + B \cdot E _ {x - 1} + C$$ 

其中 $A = \frac{q}{q - p}, B = - \frac{p}{q - p}, C = - \frac{q}{q - p}$。

那么就可以想到使用矩阵加速递推，时间复杂度优化到 $O(\log n)$。

具体实现方式见代码。

## 代码实现

```cpp
#include <iostream>
#include <cstring>
using namespace std;
const int sz=3;
const int mod=1e9+7;
long long n,m,p,q,prb;
struct matrix
{
    long long a[sz][sz];
    matrix(){memset(a,0,sizeof(a));}
    matrix operator+(const matrix& b)//没用的东西
    {
        matrix res;
        for(int i=0;i<sz;i++)
        {
            for(int j=0;j<sz;j++)
            {
                res.a[i][j]=(a[i][j]+b.a[i][j])%mod;
            }
        }
        return res;
    }
    matrix operator-(const matrix& b)//没用的东西
    {
        matrix res;
        for(int i=0;i<sz;i++)
        {
            for(int j=0;j<sz;j++)
            {
                res.a[i][j]=(a[i][j]-b.a[i][j])%mod;
            }
        }
        return res;
    }
    matrix operator*(const matrix& b)//矩阵乘法
    {
        matrix res;
        long long r;
        for(int i=0;i<sz;i++)
        {
            for(int k=0;k<sz;k++)
            {
                r=a[i][k];
                for(int j=0;j<sz;j++)
                {
                    res.a[i][j]=(res.a[i][j]+(__int128)b.a[k][j]*r%mod)%mod;
                }
            }
        }
        return res;
    }
    matrix operator^(long long x)//矩阵快速幂
    {
        matrix res,bas;
        for(int i=0;i<sz;i++)
        {
            res.a[i][i]=1;
        }
        for(int i=0;i<sz;i++)
        {
            for(int j=0;j<sz;j++)
            {
                bas.a[i][j]=a[i][j]%mod;
            }
        }
        while(x)
        {
            if(x&1) res=res*bas;
            bas=bas*bas;
            x>>=1;
        }
        return res;
    }
};
long long qpow(long long a,long long b)//快速幂（求逆元用）
{
    if(b==0) return 1;
    long long ans=1;
    while(b)
    {
        if(b&1) ans=ans*a%mod;
        a=a*a%mod;
        b>>=1;
    }
    return ans;
}
int main()
{
    cin>>n>>m>>p>>q;
    long long inv=qpow(q-p,mod-2);
    long long A=q*inv%mod;
    long long B=(mod-p)*inv%mod;
    long long C=(mod-q)*inv%mod;
    matrix T;//构造转移方程
    T.a[0][0]=A;T.a[0][1]=B;T.a[0][2]=C;
    T.a[1][0]=1;T.a[1][1]=0;T.a[1][2]=0;
    T.a[2][0]=0;T.a[2][1]=0;T.a[2][2]=1;
    matrix T1=T^(n-1);
    long long a1=T1.a[0][0];
    long long c1=T1.a[0][2];
    matrix T2=T^(n-2);
    long long a2=T2.a[0][0];
    long long c2=T2.a[0][2];
    //解方程 E[n]=E[n-1]+1，求出 E[1]
    long long k1=(a1-a2+mod)%mod;
    long long k2=(c2+1-c1+mod)%mod;
    long long E1=k2*qpow(k1,mod-2)%mod;
    T=T^(m-1);//求出E[m]
    cout<<(T.a[0][0]*E1%mod+T.a[0][2])%mod<<endl;
    return 0;
}
```
