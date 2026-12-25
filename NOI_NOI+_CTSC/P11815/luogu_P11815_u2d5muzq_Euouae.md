考虑贪心。

注意到图面中说每个限制矩阵绝对不是全集，那么一定会有角落不被覆盖，这里选择左上右下，或者右上左下等价。容易发现，对于一个点 $X$ ，假设 $X$ 中有 $x$ 个动物，而对于另一个点 $Y$ ，$Y$ 中有 $y$ 个动物。贡献分别为：
$$f(x)=\frac{x(x-1)}{2},f(y)=\frac{y(y-1)}{2}$$

化简得是二次函数。

考虑这时我们又有 $c$ 个动物需要放且既可以放在 $X$ 又可以放在 $Y$ ，那么我们放在 $X$ 一定最优，因为 $\Delta f(x)$ 随着 $x$ 的增加而增加，而我们求的就是
$$\sum_{i=1}^{X \times Y}f(i)$$

所以我们考虑把动物集中起来。

根据上面的分析，对角是一定可以放的，但是我们不能保证就是只放在角落，样例就有反例。

也就是说，在中间的某个点也会有可能成为集中点，那么有几个呢，答案是 $1$ 个。

如何证明呢。

设 $P$ 是动物数量最多的格子，$Q$ 是另一个格子。

取一个角落 $C$ ，使得 $Q$ 位于 $P$ 和 $C$ 构成的矩形内。

对于 $Q$ 中的任意一种动物：
- 它原来在 $Q$ ，所以它的禁区不包含 $Q$ ；
- $P$ 是最大格子，因此如果这种动物能去 $P$，那么按照前面的交换论证，它应该已经全部放在 $P$ ；
- 所以 $Q$ 中剩下的动物，其禁区一定包含 $P$ 。
现在，禁区是一个矩形。

如果它同时包含 $P$ 和 $C$ ，那么它必然包含 $P$ 、$C$ 之间的整个矩形，也就包含 $Q$ 。

这与它不包含 $Q$ 矛盾。

因此，$Q$ 中的每一种动物都能去 $C$ 。



![](https://cdn.luogu.com.cn/upload/image_hosting/blf6evhd.webp)

而搬到角落一定优，因为会和角落原有的动物累加贡献。

:::info[参考代码]
```cpp
#include<bits/stdc++.h>
using namespace std;

typedef long long ll;

const int N=5005;
const int M=1e5+5;

int x[M],y[M],c[M];

ll ans,sum;

int n,X,Y;
int px[M],py[M];

ll cov[N][N],d[N][N];

ll calc(ll x){
    return x*(x-1)/2;
}

void upd(int sx,int sy,int ex,int ey,int k){
    d[sx][sy]+=k;
    d[ex+1][sy]-=k;
    d[sx][ey+1]-=k;
    d[ex+1][ey+1]+=k;
}

void init(){
    for(int i=1;i<=X;i++){
        for(int j=1;j<=Y;j++){
            d[i][j]+=
                d[i-1][j]+
                d[i][j-1]-
                d[i-1][j-1];
        }
    }
}

int main(){
    ios::sync_with_stdio(false);
    cin.tie(0);

    cin>>n>>X>>Y;

    for(int i=1;i<=n;i++){
        cin>>x[i]>>y[i]>>px[i]>>py[i]>>c[i];
        sum+=c[i];
    }

    for(int i=1;i<=n;i++)
        upd(x[i],y[i],px[i],py[i],c[i]);

    init();

    for(int i=1;i<=X;i++)
        for(int j=1;j<=Y;j++)
            cov[i][j]=d[i][j];

    int cx[4]={1,1,X,X};
    int cy[4]={1,Y,1,Y};

    for(int k=0;k<4;k++){

        memset(d,0,sizeof(d));

        for(int i=1;i<=n;i++){
            if(x[i]<=cx[k] && cx[k]<=px[i] &&
               y[i]<=cy[k] && cy[k]<=py[i]){
                upd(x[i],y[i],px[i],py[i],c[i]);
            }
        }

        init();

        for(int i=1;i<=X;i++){
            for(int j=1;j<=Y;j++){

                ll a=sum-cov[i][j];
                ll b=cov[i][j]-d[i][j];
                ll cc=d[i][j];

                ll res=calc(a)+calc(b)+calc(cc);

                ans=max(ans,res);
            }
        }
    }

    cout<<ans<<'\n';

    return 0;
}

```

:::
