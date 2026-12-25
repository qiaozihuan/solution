## 前言

我居然能独立做出来组合计数题。

本场唯一的有用贡献就在这了。

## Solution

考虑走直线，显然没有限制。

考虑拐个弯，你会发现你的下一步必须往回走一直到起点旁边一格。

抽象一下这个操作，你会发现每轮可以决策的就只有给当前的矩形行数加一，或者给列数加一。

不难发现起点是不重要的，因为你可以时间倒流，对于每一种策略都有唯一对应一个起点。

---

行数加一列数加一，总共 $n-1$ 次和 $m-1$ 次。

诶？这个东西是不是 $\binom{n+m-2}{n-1}$ 啊？

算一下会发现恰好少四倍，因为你还要决策第一次加行或者列的时候往具体的哪个方向走。尽管所在位置不影响扩展矩形，但是仍然会影响方案。

---

还得特判一下 $n=1$ 和 $m=1$，因为这种情况没有上面的第一次加行或者加列。

其余情况的答案是 $4\binom{n+m-2}{n-1}$。

## Code

贴个代码吧。

:::success[代码]
```cpp
#include<bits/stdc++.h>
#define inf 0x3f3f3f3f
#define infll 0x3f3f3f3f3f3f3f3fll
#define uint unsigned int
#define ulong unsigned long
using namespace std;

static const unsigned long long mod=1e9+7;
struct modint{
    // modint...
};

modint fac[1000010],fac_inv[1000010];
modint C(int n,int m){return n<0||m<0||n-m<0?0:fac[n]*fac_inv[m]*fac_inv[n-m];}
void fac_init(int n){
    fac[0]=1;
    for(int i=1;i<=n;i++) fac[i]=fac[i-1]*i;
    fac_inv[n]=fac[n].getinv();
    for(int i=n;i>=1;i--) fac_inv[i-1]=fac_inv[i]*i;
}

int main(){
    cin.tie(0)->sync_with_stdio(false);

    fac_init(1000000);
    
    int T;cin>>T;
    while(T--){
        int n,m;cin>>n>>m;
        if(n==1||m==1){
            if(n==1&&m==1) cout<<"1\n";
            else cout<<"2\n";
        }else cout<<C(n+m-2,m-1)*4<<"\n";
    }
    
    # ifdef KarmaticEnding
    cerr<<"\n\033[1;38;2;234;200;225mUsed time: "<<clock()*1.0/CLOCKS_PER_SEC<<"s.\033[0m\n";
    # endif
    return 0;
}
```
:::
