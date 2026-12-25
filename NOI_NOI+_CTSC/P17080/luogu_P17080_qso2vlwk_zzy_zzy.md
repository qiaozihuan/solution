### 前言
比较冗长的推世子题啊。但这个人赛后补的的 $O(T\log n)$ 由于常数过大没跑过矩乘。

### 解法
看到题目，直接无脑把 $f_i$ 的通项公式求出来，随便用啥都行。以下是一种仅使用初中数学方法的示例：

设存在 $r$ 与 $k$ 满足 $k+r=p$ 且 $kr=-q$，则原递推式可转化为：

$$f_i-kf_{i-1}=r(f_{i-1}-kf_{i-2})$$

又由 $f_1-kf_0=b-ka$，所以容易得到：

$$f_i-kf_{i-1}=(b-ka)r^{i-1}$$

回到那个二元二次方程组，可以使用带入消元解决，得到 $r=\frac{p\pm \sqrt{p^2+4q}}{2},k=\frac{p\mp \sqrt{p^2+4q}}{2}$。我们钦定 $r$ 一定取正号，$k$ 取负号。因为原来的解中还是存在另外一个类似轮换的根的，所以把转化后的类通项公式中的 $r$ 和 $k$ 互换后式子依然成立。将两式相减得、化简得：

$$f_{i-1}=\frac{(b-ka)r^{i-1}-(b-ra)k^{i-1}}{\sqrt{p^2+4q}}$$

也即通项公式：

$$f_i=\frac{(b-ka)r^i-(b-ra)k^i}{\sqrt{p^2+4q}}$$

直接暴力把这个玩意带到算答案的式子中，暴力拆开，令答案（不考虑取模）为 $A$：

$$A=\frac{pq}{p^2+4q}\sum_{i=0}^n\sum_{j=0}^{n-i}(b-ka)^2r^{i+j}+(b-ra)^2k^{i+j}-(b-ka)(b-ra)(r^ik^j+r^jk^i)$$

我们集中精力观察西格玛里面的东西，发现前两项是较好处理的，直接枚举 $i+j$ 的值，就能去除一个西格玛，然后再使用两次错位相减的技巧（用于计算类似 $\sum ir^i$，下同），把所有西格玛都去掉，做到较快处理。

再观察后一项，发现其实 $r^ik^j$ 的总和与 $r^jk^i$ 的总和是相同的，于是你发现本质是要算一个类似这个东西的值：

$$\sum_{i=0}^n\sum_{j=0}^{n-i}r^ik^j$$

套路地，先使用一次等比数列求和把里面的那个西格玛去掉，再使用等比数列求和及两次错位相减技巧去除剩下的西格玛。

这样，我们便做到了 $O(T\log n)$。下面是一些实现上的重要注意点：

1. 由于 $r$ 与 $k$ 都可能是无理数，但它们是共轭的，因此可以写一个实数类来维护这玩意，并维护它们的四则运算以及乘方，具体实现可参考代码。
2. 因为错位相减的公式的分母可能为零，因此需要特殊处理 $r=1$ 及 $k=1$ 的情况（这并不难）。
3. 虽然复杂度看起来绰绰有余，但还需卡常，可以统一计算一些需要重复计算的乘方，以此降低常数。

### 代码
```cpp
#include<bits/stdc++.h>
#define int long long
using namespace std;
const int Mod=998244353;
int aa,bb,p,q,n,sqr;
struct node{
    int x,y;
};
const int ni2=499122177ll;
int Quick_pow(int x,int y){
    int res=1;
    while(y){
        if(y&1)res=res*x%Mod;
        x=x*x%Mod;
        y>>=1;
    }
    return res;
}
node operator+(node a,node b){
    return {(a.x+b.x)%Mod,(a.y+b.y)%Mod};
}
node operator-(node a,node b){
    return {(a.x-b.x)%Mod,(a.y-b.y)%Mod};
}
node operator*(node a,node b){
    return {(a.x*b.x%Mod+a.y*b.y%Mod*sqr%Mod)%Mod,(a.x*b.y%Mod+a.y*b.x%Mod)%Mod};
}
node operator/(node a,node b){
    int ni=Quick_pow((b.x*b.x%Mod-b.y*b.y%Mod*sqr%Mod+Mod)%Mod,Mod-2);
    return {(a.x*b.x%Mod-a.y*b.y%Mod*sqr%Mod)*ni%Mod,(a.y*b.x%Mod-a.x*b.y%Mod)*ni%Mod};
}
node quick_pow(node a,int k){
    node res={1,0};
    while(k){
        if(k&1)res=res*a;
        a=a*a;
        k>>=1;
    }
    return res;
}

signed main(){
    int T;
    cin>>T;
    while(T--){
        cin>>aa>>bb>>p>>q>>n;
        sqr=(p*p+4*q)%Mod;
        node r={ni2*p%Mod,ni2},k={ni2*p%Mod,-ni2};
        node sum={0,0};
        node a={aa,0},b={bb,0};
        node S={0,0};
        node yu1=quick_pow(r,n+1),yu2=quick_pow(k,n+1);
        if((r.x+Mod)%Mod==1&&r.y==0){
            S={(n+2)%Mod*(n+1)%Mod*ni2%Mod,0};
        }
        else{
            node rr=r-(node){1,0};
            S=(((node){n%Mod,0}*yu1)/rr)-((yu1-r)/(rr*rr));
            S=S+(yu1-(node){1,0})/rr;
        }
        sum=sum+S*(b-k*a)*(b-k*a);
        S={0,0};
        if((k.x+Mod)%Mod==1&&k.y==0){
            S={(n+2)%Mod*(n+1)%Mod*ni2%Mod,0};
        }
        else{
            node rr=k-(node){1,0};
            S=(((node){n%Mod,0}*yu2)/rr)-((yu2-k)/(rr*rr));
            S=S+(yu2-(node){1,0})/rr;
        }
        sum=sum+S*(b-r*a)*(b-r*a);
        S={0,0};
        if((k.x+Mod)%Mod==1&&k.y==0){
            node rr=r-(node){1,0};
            S=(node){(n+1)%Mod,0}*((yu1-(node){1,0})/rr);
            S=S-(((node){n%Mod,0}*yu1)/r-((yu1-r)/(rr*rr)));
        }
        else{
            node rr=r-(node){1,0};
            node bi=r/k;
            S=yu2*((quick_pow(bi,n+1)-(node){1,0})/(bi-(node){1,0}));
            S=S-((yu1-(node){1,0})/rr);
            S=S/(k-(node){1,0});
        }
        sum=sum-S*(b-k*a)*(b-r*a)*(node){2,0};
        sum=sum*(node){Quick_pow(sqr,Mod-2),0};
        sum=sum*(node){p*q%Mod,0};
        cout<<(sum.x+Mod)%Mod<<"\n";
    }
    return 0;
}
```
