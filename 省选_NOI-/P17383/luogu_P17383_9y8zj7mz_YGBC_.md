好神金的题目。

钦定 $\lvert B\rvert\ge\lvert C\rvert$。设 $p=\frac{\lvert B\rvert}{\lvert A\rvert},q=\frac{\lvert C\rvert}{\lvert A\rvert}$。

如果 $p>1$，那么必定不存在，因为线段长度可以发散到 $+\infty$。

如果 $p<1$，那么必定存在，考虑发散的最快情况：三点共线，根据数学知识也有总长度上界 $\frac{1}{1-p}\lvert A\rvert$。

考虑 $p=1$ 的情况。

对于 $q=1$，那么必定不存在。考虑如下情况：

![](https://cdn.luogu.com.cn/upload/image_hosting/so4p9mvm.webp)

最后必然会向外发散。

对于 $q<1$ 有两种情况：

如果 $A,B$ 三点共线，那么必定不行。

否则可行。

对于 $B$ 产生的分支，可以发现它会走一个类多边形的路径，显然不是发散的，就像这样：

![](https://cdn.luogu.com.cn/upload/image_hosting/s7aej0ox.webp)

虽然不是画得很清楚，但是应该能表明什么意思。

那么这个题做完了，代码非常好写。

``` cpp
#include<bits/stdc++.h>
using namespace std;

inline int dis(int a,int b,int c,int d)
{
    return (a-c)*(a-c)+(b-d)*(b-d);
}

inline void solve()
{
    int xa,ya,xb,yb,xc,yc;
    cin>>xa>>ya>>xb>>yb>>xc>>yc;

    int la=dis(xa,ya,0,0);
    int lb=dis(xa,ya,xb,yb);
    int lc=dis(xa,ya,xc,yc);

    if(lb<lc){
        swap(lb,lc), swap(xb,xc), swap(yb,yc);
    } 

    if(lb<la&&lc<la) return cout<<"YES\n", void();
    if(lb==la&&lc<la){
        if(xb==xa<<1&&yb==ya<<1)  return cout<<"NO\n", void();
        else return cout<<"YES\n", void();
    }
    cout<<"NO\n";
}

signed main()
{
    ios::sync_with_stdio(0);
    cin.tie(0); cout.tie(0);

    int t; cin>>t;
    while(t--) solve();
}
```
