## 前言

多么困难的一道题啊！

## 题目分析

首先 $m>n,m=n,m=0$ 的情况是简单的，答案分别是 $0,\frac{(n-1)!}{2},1$。

考虑 $1\le m<n$ 的情况，根据点边容斥的基本性质容易发现这个图由 $n-m$ 个链组成。

先考虑一个排列应该如何划分成链，这显然可以直接隔板法。同时给这个值乘上 $n!$ 就可以把单个排列变成所有排列。但是有一个问题，某一个划分的链互相交换顺序也会被算进来，所以需要除去 $(n-m)!$。同时，类似于 $m=n$，每个链反过来也会被算一次，所以需要除去 $2^{n-m}$。

可惜这个是错误的，因为孤立点不会因为反过来被多算。

那考虑枚举孤立点数，首先钦定一些段长度为 $1$，然后对剩下的数做隔板法，$\frac{n!}{(n-m)!}\sum\limits_{i=0}^{n-m-1}\frac{\dbinom{n-m}{i}\dbinom{m-1}{n-m-i-1}}{2^{n-m-i}}$。

时间复杂度 $O(n)$。

## 代码

```cpp
#include<bits/stdc++.h>
#define int long long
using namespace std;
constexpr int N=1e5+1,p=1e9+7;
int T,n,m,fac[N],inv[N],inv2[N],ans;
void init(){
    inv2[0]=1;
    for(int i=1;i<N;i++)
        (inv2[i]=inv2[i-1]*500000004)%=p;
    fac[0]=1;
    for(int i=1;i<N;i++)
        (fac[i]=fac[i-1]*i)%=p;
    inv[N-1]=1;
    for(int a=fac[N-1],b=p-2;b;(a*=a)%=p,b>>=1)
        if(b&1)
            (inv[N-1]*=a)%=p;
    for(int i=N-2;i>=0;i--)
        (inv[i]=inv[i+1]*(i+1))%=p;
    return;
}
void clear(){
    ans=0;
    return;
}
int C(int a,int b){
    if(a<b)
        return 0;
    else
        return fac[a]*(inv[b]*inv[a-b]%p)%p;
}
void task(){
    clear();
    cin>>n>>m;
    if(m>n)
        return println("0");
    else if(m==n)
        return println("{}",fac[n-1]*inv2[1]%p);
    else if(!m)
        return println("1");
    for(int i=0;i<n-m;i++)
        (ans+=(C(n-m,i)*C(m-1,n-m-i-1)%p)*inv2[n-m-i])%=p;
    return println("{}",(fac[n]*inv[n-m]%p)*ans%p);
}
string program(){
    init();
    for(cin>>T;T;T--)
        task();
    return"H17";
}
string H17=program();
signed main(){
    return 0;
}
```
