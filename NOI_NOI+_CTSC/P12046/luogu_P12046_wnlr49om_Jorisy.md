下文中，我们定义：
- 「辐边」：和节点 $0$ 相连的边。
- 「辐点」：和节点 $0$ 相连的点。
- 「轮边」：不和节点 $0$ 相连的边。
- 「轮点」：编号大于 $0$ 的节点。
- 「轮径」：相邻两个辐点之间只经过轮边的路径。

考虑如何刻画一棵生成树。

首先考虑钦定所有辐边是否被删。假设有相邻的两条辐边 $(0,u),(0,v)$，那么存在环 $0\to u\to\cdots\to v\to 0$，此时我们必须在 $u\to v$ 的路径上删去**一条**边（因为如果删去两条的话，就会多出来一个连通块，不是一棵生成树）。

设 $f_i$ 为 $i$ 条辐边、$ki$ 个轮点对应的答案。其中辐边 $(0,ki)$ **必选**。

对于一个 $ki$ 个轮点的轮 $G_i$，我们考虑如何从 $kj(j<i)$ 个轮点的轮 $G_j$ 变化过来。我们可以对于 $G_j$ 的一个轮点，断开以它为端点的一条轮径，并插入那些边。如下图：

![](https://cdn.luogu.com.cn/upload/image_hosting/sa360cmb.png)

![](https://cdn.luogu.com.cn/upload/image_hosting/81n1g52o.png)

我们钦定了 $G_i$ 从 $G_j$ 变化而来，那么意味着，我们新添加的辐边**都不会被选**。

那么节点 $ki$ 和节点 $kj$ 之间，我们必须要删去一条边。由于一共有 $(i-j)k$ 条边，所以我们有 $(i-j)k$ 种方案，那么我们从 $G_j$ 过来的方案数就是 $f_j\cdot (i-j)k$。

当然，我们也可能不会从某个 $G_j$ 变化得来，就是说其他辐边都没选，那么我们考虑总的轮边有 $ki$ 条，辐边有 $i$ 条，所以方案数就是乘起来，即 $i^2k$。

综上所述，就有 $f_i=i^2k+\sum\limits_{j=1}^{i-1}f_j\cdot(i-j)k=i^2k+k\sum\limits_{j=1}^{i-1}(i-j)f_j$。

直接算是平方的。

考虑这东西怎么进一步简化。

尝试偏移一下下标：

$$
\begin{aligned}
f_{i-1}&=(i-1)^2k+\boxed{k\sum\limits_{j=1}^{i-2}(i-j-1)f_j}\\
f_i&=i^2k+k\sum\limits_{j=1}^{i-1}(i-j)f_j=i^2k+kf_{i-1}+\boxed{k\sum\limits_{j=1}^{i-2}(i-j)f_j}\\
f_{i+1}&=(i+1)^2k+k\sum\limits_{j=1}^i(i-j+1)f_j=(i+1)^2k+kf_i+2kf_{i-1}+\boxed{k\sum\limits_{j=1}^{i-2}(i-j+1)f_j}\\
\end{aligned}
$$

方框框出来的部分，考虑利用类似等差中项的东西消掉。

$$
\begin{aligned}
&2f_i-f_{i-1}-f_{i+1}\\
=&2i^2k+2kf_{i-1}-(i-1)^2k-(i+1)^2k-kf_i-2kf_{i-1}\\
=&-2k-kf_i
\end{aligned}
$$

于是就有最终的式子：

$$
f_i=(k+2)f_{i-1}-f_{i-2}+2k
$$

然后我们就可以上矩阵快速幂了。

容易得到 $\begin{bmatrix}(k+2)&-1&1\\1&0&0\\0&0&1\end{bmatrix}\times\begin{bmatrix}f_i\\f_{i-1}\\2k\end{bmatrix}=\begin{bmatrix}f_{i+1}\\f_i\\2k\end{bmatrix}$，就做完了。

```cpp
#include<bits/stdc++.h>
#define N 
#define ll long long
#define mod 1000000007
using namespace std;

struct mat{
    ll a[5][5];
    int n=3,m=3;
    ll* operator[](int i){return a[i];}
    void init(int x=3,int y=3)
    {
        n=x;
        m=y;
        for(int i=0;i<n;i++)
        {
            for(int j=0;j<m;j++)
            {
                a[i][j]=0;
            }
        }
    }
    void one(int x=3,int y=3)
    {
        init(x,y);
        for(int i=0;i<min(n,m);i++) a[i][i]=1;
    }
}ans;
mat operator*(mat x,mat y)
{
    mat res;
    res.init();
    int n=x.n,m=x.m,p=y.m;
    for(int k=0;k<m;k++)
    {
        for(int i=0;i<n;i++)
        {
            for(int j=0;j<p;j++)
            {
                (res[i][j]+=x[i][k]*y[k][j])%=mod;
            }
        }
    }
    return res;
}

mat qpow(mat x,ll y)
{
    mat res;
    res.one();
    while(y)
    {
        if(y&1) res=res*x;
        x=x*x;
        y>>=1;
        cerr<<y<<' ';
    }
    return res;
}

int main()
{
    //freopen(".in","r",stdin);
    //freopen(".out","w",stdout);
    ios::sync_with_stdio(0);
    cin.tie(0);
    cout.tie(0);
    ll n,k;
    cin>>n>>k;
    ll m=k%mod;
    mat ans;
    ans.init(1,3);
    ans[0][0]=(m*m+m*4)%mod;
    ans[1][0]=m;
    ans[2][0]=m*2%mod;
    mat a;
    a.init(3,3);
    a[0][0]=(m+2)%mod;
    a[0][1]=mod-1;
    a[0][2]=1;
    a[1][0]=1;
    a[1][1]=0;
    a[1][2]=0;
    a[2][0]=0;
    a[2][1]=0;
    a[2][2]=1;
    if(n==k)
    {
        cout<<m;
        return 0;
    }
    cout<<(qpow(a,n/k-2)*ans)[0][0];
    return 0;
}
```
