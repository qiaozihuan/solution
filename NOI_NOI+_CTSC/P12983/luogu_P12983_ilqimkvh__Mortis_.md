[P12983 [GCJ 2022 Qualification] Twisty Little Passages
](https://www.luogu.com.cn/problem/P12983)

设点数为 $ n $，边数为 $ m $，$ d_u $ 为 $ u $ 的度数，$ N(u) $ 为与 $ u $ 相邻的点集，$ E $ 为边集。

如果每次随机选点，估算图的度数之和，在图随机的情况下是对的，但是会被菊花图卡掉（度数大的点很难被选到，导致估算值偏小，碰巧选到了，会使估算值偏大）。

考虑随机一个点 $ u $，再从 $ u $ 随机走到 $ v $。我们可以设计一个函数 $ f(u,v) $（用 $ d_u $ 和 $ d_v $ 表示），使得 $ f(u,v) $ 的期望是 $ m $ 与一些常数的表达式。这样我们就能通过多次询问估算出 $ \mathbb{E}[f] $，然后反推出 $ m $ 的值。

推一下式子：$ \mathbb{E}[f] = \frac{1}{n} \sum\limits_u \sum\limits_{v\in N(u)} \frac{1}{d_u} f(u,v) = \sum\limits_{\{u,v\}\in E,u<v} \frac{1}{n} (\frac{1}{d_u}+\frac{1}{d_v})f(u,v)$。

令 $ f(u,v) = \frac{d_ud_v}{d_u+d_v} $，则 $ \mathbb{E}[f] = \frac{m}{n} $。


代码巨短。

```cpp line-numbers
#include<bits/stdc++.h>
using namespace std;
typedef long long ll;
mt19937 rd(time(NULL));
int T,n,k,x,y,_;
double ans;
int main(){
    for(cin>>T;T--;){
        cin>>n>>k>>_>>_;
        ans=0;
        for(int i=1;i<=k/2;i++){
            cout<<"T "<<rd()%n+1<<endl;
            cin>>_>>x;
            cout<<"W"<<endl;
            cin>>_>>y;
            ans+=2.0*n*x*y/(x+y)/k;
        }
        cout<<"E "<<ll(ans)<<endl;
    }
    return 0;
}
```
