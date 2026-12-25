# 类欧几里得算法
## 转化
由于小数难以直接计算，故考虑转化成分数，那么问题就转化成了，求最小的整数 $ p $ 满足存在整数 $ q $ 使得 $ \frac{a}{b}\leq\frac{q}{p}<\frac{c}{d} $  。
## 观测
当 $ p $ 取得最小值时，可以取得 $ q $ 的最小值，所以我们可以同时考虑让 $ q $ 最小和 $ p $ 最小。
## 分类讨论（假设先不考虑等号）
1. 当 $ \frac{a}{b} $ 和 $ \frac{c}{d} $  之间存在可以取得的整数时，选取那个最小的整数最优。
2. 当 $ a=0 $ 时， $ q $ 取 $ 1 $ 时最优，计算出 $ p $ 。
3. 当 $ a<b $ 时，原式等价于 $ \frac{d}{c}<\frac{p}{q}<\frac{b}{a} $ 。
4. 当 $ a\geq{b} $ 时,令 $ t =\lfloor{\frac{a}{b}}\rfloor $ 原式等价于 $ \frac{a\bmod b}{b}<\frac{q-p*t}{p}<\frac{c-d*t}{d} $ 。
## 求解
按照上述思路递归求解即可，考虑到取等，故需注意边界。
## 备注
在转化成分数的时候，要注意分数在 $ 0 $ 到 $ 1 $ 之间
```cpp
#include<iostream>
#include<cstdio>
#define ll long long
using namespace std;
void js(ll a,ll b,ll c,ll d,ll &p,ll &q,ll flag)
{
    ll m1=flag?a/b+1:(a-1)/b+1,m2=flag?c/d:(c-1)/d;
    if(m1<=m2)
    {
        p=m1;
        q=1;
        return;
    }
    if(a==0)
    {
        p=1;
        q=(d+c)/c;
        return;
    }
    if(a<b)
    {
        js(d,c,b,a,q,p,flag^1);
        return;
    }
    ll u,v;
    ll t=a/b;
    js(a%b,b,c-t*d,d,u,v,flag);
    p=u+t*v;
    q=v;
}
ll gcd(ll a,ll b)
{
    return b?gcd(b,a%b):a;
}
int n;
void solve()
{
    ll a=0,b=0,c=0,d=0;
    b=d=1;
    while(true)
    {
        char ch;
        ch=getchar();
        if(ch=='.')break;
    }
    for(int i=1;i<=n;i++)
    {
        char ch;
        ch=getchar();
        int md=ch-'0';
        a*=10;
        a+=md;
        b*=10;
        c*=10;
        c+=md;
        d*=10;
    }
    a*=10;
    a-=5;
    b*=10;
    c*=10;
    c+=5;
    d*=10;
    a=max(0ll,a);
    ll md=gcd(a,b);
    a/=md,b/=md;
    c=min(c,d);
    md=gcd(c,d);
    c/=md,d/=md;//以上是读数环节
    ll p,q;
    js(a,b,c,d,p,q,0);
    md=gcd(p,q);
    p/=md;
    q/=md;
    printf("%lld\n",q);
}
int main()
{
    long long p,q;
    js(0,1,2,3,p,q,0);
    cout<<p<<" "<<q;
    while(cin>>n)solve();
    return 0;
}


```
