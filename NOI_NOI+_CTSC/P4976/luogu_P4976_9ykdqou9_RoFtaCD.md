对于这类特征显著且无怪异特点的三角形网格图，我们可以使用一种较为轻松的分析方法。

首先可以看出递推性质，一个大小为 $n$ 的图的答案等同于：

两个大小为 $n-1$ 的子图的答案。

减去一个大小为 $n-2$ 的子图的答案。（蓝框）

再加上新的顶点到其他点的答案。

再加上枚举三角形腰上点到另一条腰的答案。（红框）

![非常的新鲜](https://cdn.luogu.com.cn/upload/image_hosting/eeobjvgp.png)

因为这几个子图实际上在下面，每条边的长度都比原来多 $1$ 或 $2$ 需要加上路径的数量。

于是设计状态 $f_i$ 表示大小为 $i$ 的图的答案，$g_i$ 为所有边长度为 $1$ 的大小为 $i$ 的图的答案。

为了转移 $f_i$ 和 $g_i$ 我们还需要算出这两种情况下顶点（记为 $tf_i,tg_i$）与边（记为 $ef_i,eg_i$）的方案。

转移就是：


$$ f_i = 2(f_{i-1}+g_{i-1})-(f_{i-2}+2g_{i-2})+ef_i+tf_i $$



$$ g_i = 2g_{i-1}-g_{i-2}+eg_i+tg_i $$



对于 $tf$ 与 $tg$ 我们列出最朴素的式子：

$$tf_n = \sum_{i=1}^{n} \sum_{j=1}^{i-1} j = \sum_{i=1}^{n} \frac{i^2(i-1)}{2}$$

$$tg_n = \sum_{i=1}^{n} i(i-1)$$

其实还能继续算下去，但是已经可以做了。

对于 $ef$ 与 $eg$ 我们可以画图分析，列出式子：

$$ef_n = \sum_{i=1}^n (\frac{i(i+1)}{2}+\sum_{j=1}^n \frac{j(j+1)}{2}) = \frac{n^2(n+1)(n+2)}{3}$$

$$eg_n = \sum_{i=1}^n (i+\sum_{j=1}^n j) = n^2(n+1)$$

然后直接转移，就做完了。

代码：

```cpp
#include <bits/stdc++.h>
#define each(i,a,b) for(int i=(a);i<=(b);++i)
#define eachr(i,a,b) for(int i=(a);i>=(b);--i)
typedef long long ll;
using namespace std;
constexpr int M=1e4+5,N=5e6+15,p=998244853;
int T,V=5e6;
int f[4],g[4],tg[4],tf[4],ef,eg,ans[M];
pair<int,int> a[M];

void sol(int n){
    each(i,0,3) f[i]=g[i]=tg[i]=tf[i]=0;
    f[2]=g[2]=4;
    tf[2]=tg[2]=2;
    int j=1;
    while(a[j].first==1) ans[a[j++].second]=0;
    while(a[j].first==2) ans[a[j++].second]=4;
    each(i,3,n){
        int t=i-1;
        eg=1ll*t*t%p*(t+1)%p;
        if(t%3) ef=1ll*(t+1)*(t+2)/3%p*t%p*t%p;
        else ef=1ll*t/3*t%p*(t+1)%p*(t+2)%p;
        tg[i&3] = (tg[(i-1)&3]+1ll*i*(i-1)%p)%p;
        tf[i&3] = (tf[(i-1)&3]+1ll*i*(i-1)/2%p*i%p)%p;
        f[i&3] = ((2ll*(f[(i-1)&3]+g[(i-1)&3])%p-(f[(i-2)&3]+2ll*g[(i-2)&3]%p)%p+p)%p+(tf[i&3]+ef)%p)%p;
        g[i&3] = ((2ll*g[(i-1)&3]%p-g[(i-2)&3]+p)%p+(tg[i&3]+eg)%p)%p;
        while(a[j].first==i) ans[a[j++].second]=f[i&3];
    }
}

int main(){
    scanf("%d",&T);
    each(i,1,T) scanf("%d",&a[i].first),a[i].second=i;
    sort(a+1,a+1+T);sol(V);
    each(i,1,T) printf("%d\n",ans[i]);
    return 0;
}
```
值得注意的是以上公式转移多为多项式递推和求和，容易看出本题答案也应该是是一个多项式。

动态规划时间复杂度 $\mathcal O (n)$ 注意时间，空间限制以及模数。
