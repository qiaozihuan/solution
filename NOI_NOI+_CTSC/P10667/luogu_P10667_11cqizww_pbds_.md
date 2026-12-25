先考虑如何求解形如 $\frac{a}{b}<\frac{p}{q}<\frac{c}{d}$ 的不等式的最小的 $q$（[P5179](https://www.luogu.com.cn/problem/P5179)）。

1. $a<b$ 且 $c>d$。此时显然 $p=q=1$ 符合条件。
2. $a=0$。此时显然可以取 $p=1$，根据 $\frac{c}{d}$ 取一个最小的 $q$ 即可。
3. $a<b$ 且 $c\le d$。此时可以对所有分数取倒数，等价于 $\frac{d}{c}<\frac{q}{p}<\frac{b}{a}$。
4. $a\ge b$ 且 $c\ge d$。考虑把所有分数都减去一个整数，直到 $a<b$。此时一定是前两种情况之一，递归求解即可，回溯的时候倒推出 $\frac{p}{q}$。

本题可以转化为一个形如 $\frac{a}{b}\le\frac{p}{q}<\frac{c}{d}$ 的不等式，求最小的 $q$（因为是四舍五入，所以左边是小于等于号，右边是小于号，例如第一组样例即可转化为 $\frac{13}{40}\le\frac{p}{q}<\frac{67}{200}$）。先求解 $\frac{a}{b}<\frac{p}{q}<\frac{c}{d}$，然后输出 $\min(q,b)$ 即可（因为左端点可以取到）。如果直接输出 $q$ 可能出现错误，例如下面这组数据：

```plain
2 0.13
```

此时不等式为 $\frac{1}{8}\le\frac{p}{q}<\frac{27}{200}$，直接使用 $\frac{a}{b}<\frac{p}{q}<\frac{c}{d}$ 求解则答案为 $\frac{2}{15}$，但实际上可以取 $\frac{1}{8}$。

代码非常短。

```cpp
#include<bits/stdc++.h>
using namespace std;
using ll=long long;
ll t[1005];
void solve(ll a,ll b,ll c,ll d,ll&p,ll&q){
    if(a<b&&c>d){
        p=q=1;
        return;
    }
    solve(d%c,c,b-d/c*a,a,q,p);
    q+=d/c*p;
}
int main(){
    t[0]=2;
    for(int i=1;i<=15;i++)t[i]=t[i-1]*10;
    ll n,x;
    char y,z;
    while(cin>>n>>y>>z>>x){
        ll a=(x==0?0:x*2-1),b=t[n],c=x*2+1,p,q;
        solve(a,b,c,b,p,q);
        cout<<min(q,b/__gcd(a,b))<<'\n';
    }
}
```
