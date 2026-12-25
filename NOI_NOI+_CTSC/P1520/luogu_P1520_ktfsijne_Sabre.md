在复数域中，方程 $$x^n-1=0$$ 的 $$n$$ 个根均匀分布在单位圆上，称为 $$n$$ 次单位根。若某个根的阶恰好为 $$n$$（即不是任何更低次单位根），则称为 $$n$$ 次本原单位根，共有 $$\varphi(n)$$ 个。

以所有 $$n$$ 次本原单位根为根的首一多项式就是 $$n$$ 次分圆多项式 $$\Phi_n(x)$$：
$$
\Phi_n(x)=\prod_{\substack{1\le k\le n\\\gcd(k,n)=1}}(x-\omega_n^k)
$$
可以证明，$$\Phi_n(x)$$ 是整系数多项式，且在有理数域上不可约。

因为每个 $$n$$ 次单位根恰好是某个因子 $$d\mid n$$ 的 $$d$$ 次本原单位根，所以有
$$
x^n-1=\prod_{d\mid n}\Phi_d(x)
$$
这恰好是题目要求的完全因式分解。

那么如何计算呢？

移项可得递推式：
$$
\Phi_n(x)=\frac{x^n-1}{\prod_{d\mid n,\ d<n}\Phi_d(x)}
$$
因此只需从小到大枚举 $$n$$ 的每个因子 $$d$$：
- 初始多项式置为 $$x^d-1$$
- 对于每个真因子 $$c\mid d,\ c<d$$，将当前多项式除以已算出的 $$\Phi_c(x)$$

因为除式都是首一整系数多项式，且整除性由理论保证，直接模拟竖式除法即可。

求出所有 $$\Phi_d(x)\ (d\mid n)$$ 后，按题目规定的字典序排列。

```cpp
#include<bits/stdc++.h>
using namespace std;
using Poly=vector<int>;
Poly div(Poly A,const Poly&B){
    int da=A.size()-1,db=B.size()-1;
    Poly Q(da-db+1);
    for(int i=da;i>=db;--i){
        if(!A[i])continue;
        int q=A[i];
        Q[i-db]=q;
        for(int j=0;j<=db;++j)A[i-db+j]-=q*B[j];
    }
    while(Q.size()>1&&!Q.back())Q.pop_back();
    return Q;
}
void prt(const Poly&f){
    int d=f.size()-1;
    for(int i=d;i>=0;--i){
        int c=f[i];
        if(!c)continue;
        if(i!=d)putchar(c>0?'+':'-');
        else if(c<0)putchar('-');
        int a=abs(c);
        if(!i)printf("%d",a);
        else{
            if(a!=1)printf("%d",a);
            if(i==1)putchar('x');
            else printf("x^%d",i);
        }
    }
}
int main(){
    int n;scanf("%d",&n);
    if(n==1){puts("x-1");return 0;}
    vector<int>fc;
    for(int i=1;i*i<=n;++i)if(n%i==0){
        fc.push_back(i);
        if(i!=n/i)fc.push_back(n/i);
    }
    sort(fc.begin(),fc.end());
    map<int,Poly>p;
    for(int d:fc){
        Poly c(d+1);c[d]=1;c[0]=-1;
        for(int x:fc){
            if(x>=d)break;
            if(d%x==0)c=div(c,p[x]);
        }
        p[d]=c;
    }
    vector<Poly>a;
    for(int d:fc)a.push_back(p[d]);
    sort(a.begin(),a.end(),[](const Poly&u,const Poly&v){
        if(u.size()!=v.size())return u.size()<v.size();
        for(int i=u.size()-1;i>=0;--i)
            if(abs(u[i])!=abs(v[i]))return abs(u[i])<abs(v[i]);
            else if(u[i]!=v[i])return u[i]<v[i];
        return false;
    });
    for(auto&x:a){putchar('(');prt(x);putchar(')');}
}
```
