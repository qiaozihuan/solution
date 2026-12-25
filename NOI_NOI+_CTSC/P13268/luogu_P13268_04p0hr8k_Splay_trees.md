## 题意简述

有 $N$ 种食物，其中一种会让你过敏。你每次可以选一些食物吃下去然后等待，$A$ 天后会得知是否含有过敏源。如果过敏，则需要继续等到吃下 $B$ 天后才能继续实验，反之此时可以直接开始下一次实验。求在最优策略最差情况下确定过敏源所需的天数。

## 转为判定

直接对从 $n$ 个食物中确定过敏源的最少天数来做 DP 最好只能做到 $O(Tn)$，看起来并不优秀，此处不赘述。由于答案是一个最优化最差值问题，考虑借助二分转为判定性。此时我们的 DP 需要换维为 $f_i$ 表示 $i$ 天能够完成确定过敏源的最多食物数。下文记当前检查的值为 $d$。

## 状态转移

讨论最后一次测试是否阳性。如果阳性，剩余时间内最多检验 $f_{i-B}$ 个元素，反之最多检验 $f_{i-A}$ 个元素。于是我们得到转移 $f_i=f_{i-A}+f_{i-B}$。当天数不足 $A$ 天时无法得知实验结果，最多在一种食品中确定，此时 $f_i=1$；当天数在 $[A,B)$ 中时如果阳性，除非吃下的食物只有一种，否则无法确定，此时 $f_i=f_{i-A}+1$。

完整的转移是：

$$f_i = \begin{cases} 1 & 0\le i<A \\ f_{i-A}+1 & A\le i<B \\ f_{i-A}+f_{i-B} & i\ge B \end{cases}$$

## 组合优化

此处的转移形式简单，且比较稀疏。稀疏指的是，对于 $f_d$ 的求解，我们需要的所有 $f_i$ 一定满足 $i=d-pA-qB$ 的形式。而通过构造二分的策略，可以得到答案不会超过 $B\log n$ 量级。所以，$q$ 的范围是 $\log n$ 量级的，因此可以枚举 $q$ 分阶段计算当前检查的天数 $d$ 对应的 $f_d$。

确定了当前的 $q$ 之后，相当于执行了 $q$ 次 $-B$ 转移。直接分析贡献的来源，假设继续确定执行了 $p$ 次 $-A$ 转移后到达上面所述的任意一种边界情况，则会产生 $1$ 的贡献，而每种不同的转移序列都会产生一次贡献。（不需要担心第二种边界情况的 $f_{i-A}$ 分支，它对应的是 $p$ 更大的情况。）所以，此时的贡献是 $\binom{p+q}{q}$。下指标 $q$ 不超过 $\log n$ 所以可以直接算。

解不等式 $0\le d-pA-qB<B$ 可以解出 $p$ 的范围是 $(\frac{d-(q+1)B}{A},\frac{d-qB}{A}]$，问题转化为组合数上指标求和。这可以使用朱世杰恒等式变形解决。这里定义下指标不合法时的组合数为 $0$。

即：

$$\sum\limits_{i=k}^{n}\binom{i}{k}=\binom{n+1}{k+1}$$

组合意义的理解：左侧相当于枚举全集大小选择 $k$ 元子集，如果在 $i+1$ 的位置也强制选中一个元素，计数的就是右侧。也可以观察杨辉三角，发现每一个右上到左下的斜行都是其左上方一个斜行的前缀和。因此也得名曲棍球恒等式。

最后是高精度的问题，虽然中间结果可能超过 `long long` 但是答案不会超过 `long long`，故可以使用 [HakureiReimu_cjrljpx](https://www.luogu.com.cn/user/765859) 总结的双模哈希法。取两个超过答案上限的大素数作为模数，如果最后结果不相等，可以认为答案超过了二者的较小值，反之认为答案落在较小的模数之内。注意模数设置时的舍入问题，需要预处理逆元。如下的写法可以通过。

题解区也有中间结果超出范围但没有爆 `long long` 就设为极大值不继续计算的写法，更优秀一些。

```cpp
#include <bits/stdc++.h>
using namespace std;
typedef long long ll;
typedef __int128 lll;
constexpr lll m1=1000000000000000031,m2=1000000000000000079;
// typedef long long lll;
// constexpr lll m1=1e9+7,m2=998244353;


lll inv1(lll x){
    lll y=m1-2,r=1;
    while(y){
        if(y&1) r=r*x%m1;
        x=x*x%m1,y>>=1;
    }
    return r;
}

lll inv2(lll x){
    lll y=m2-2,r=1;
    while(y){
        if(y&1) r=r*x%m2;
        x=x*x%m2,y>>=1;
    }
    return r;
}

struct pii{
    lll h1,h2;
    pii(){}
    ~pii(){}
    pii(lll x){
        h1=h2=x;
    }
    void operator=(ll x){
        h1=h2=x;
    }
};

pii operator+(pii x,pii y){
    x.h1=(x.h1+y.h1)%m1;
    x.h2=(x.h2+y.h2)%m2;
    return x;
}
pii operator-(pii x,pii y){
    x.h1=(x.h1-y.h1+m1)%m1;
    x.h2=(x.h2-y.h2+m2)%m2;
    return x;
}
pii operator*(pii x,pii y){
    x.h1=(x.h1*y.h1)%m1;
    x.h2=(x.h2*y.h2)%m2;
    return x;
}
pii operator/(pii x,pii y){
    x.h1=(x.h1*inv1(y.h1))%m1;
    x.h2=(x.h2*inv2(y.h2))%m2;
    return x;
}

ll n,a,b;

void write(lll x){
    if(!x) return;
    write(x/10);
    putchar(x%10+48);
}
pii inv[64];
pii C(lll x,lll y){
    if(y<0 || y>x) return pii(0);
    pii r(1);
    if(y>x-y) y=x-y;
    for(lll i=x,j=1;i>x-y;i--,j++){
        r=r*pii(i);
        r=r*inv[j];
    }
    return r;
}

bool check(lll d){
    pii cnt(0);
    for(lll k=0;k<=60 && k<=d/(lll)b+1;k++){
        lll mx=(d-k*(lll)b)/a,mn=(d-k*(lll)b-(lll)b)/a+1;
        cnt=cnt+C(mx+k+1,k+1)-C(mn+k+1-1,k+1);
        if(cnt.h1!=cnt.h2) return 1;
    }
    return cnt.h1>=n;
}

void solve(){
    cin>>n>>a>>b;
    lll l=0,r=60000000000000000ll,ans=0;
    while(l<=r){
        lll mid=l+(r-l)/2;
        if(check(mid))
            ans=mid,r=mid-1;
        else
            l=mid+1;
    }
    if(ans==0) cout<<0;
    else write(ans);
    cout<<'\n';
}

int main(){
    for(int i=1;i<=60;i++){
        inv[i]=pii(1)/pii(i);
    }
    int T;
    cin>>T;
    for(int id=1;id<=T;id++){
        cout<<"Case #"<<id<<": ";
        solve();
    }
}
```
