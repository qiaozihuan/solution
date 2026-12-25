你们这些做法也太困难了，来点随机化做法。

朴素的 $\mathcal{O}(n^2)$ check 无法通过，需要一些更加厉害的 check。

考虑优化 check 至 $\mathcal{O}(n)$，但是发现直接搞太难了，所以可以考虑让他有点性质。

考虑每次放一个长 $a$ 宽 $b$ 左上角坐标 $(x,y)$ 的矩阵，即我们只需要 check 是否有 $(P_i,S_i)$ 满足 $P_i\in [2x,2x+2a-2]$ 且 $S_i\in[2y,2y+2b-2]$ 即可。

我在代码里加了 $4$ 种方式，一种是 $a=1,b=n$，一种是 $a=n,b=1$，一种是 $a=b=\sqrt n$，一种是 $a$ 随机，$b=\lceil \frac{n}{a}\rceil$。左上角都随机。

时间复杂度 $\mathcal{O}(Tn)$，$T$ 为随机化尝试次数。

至于失败概率我是真不会算了，AI 算的是 $0.5$ 左右，因为我做了 $1000$ 次所以几乎为滚木。

```cpp
#include<bits/stdc++.h>
using namespace std;
#define int long long
bool has[20005][20005];
int P[10005],S[10005];
signed main()
{
    int n;
    cin>>n;
    for(int i=1;i<=n;i++)
    {
        int p,s;
        cin>>p>>s;
        has[p][s]=1;
    }
    int sq=sqrt(n);
    for(int oo=1;oo<=1000;oo++)
    {
        int a,b,t=oo%4;
        if(t==0)a=1,b=n;
        else if(t==1)a=n,b=1;
        else if(t==2)a=sq,b=(n+sq-1)/sq;
        else a=rand()%n+1,b=(n+a-1)/a;
        int x0=rand()%(n-a+1)+1,y0=rand()%(n-b+1)+1;
        int Lx=2*x0,Rx=2*x0+2*a-2,Ly=2*y0,Ry=2*y0+2*b-2;
        int cnt=0;
        for(int i=Lx;i<=Rx;i++)for(int j=Ly;j<=Ry;j++)if(has[i][j])goto part;
        cout<<"YES\n";
        for(int i=0;i<a&&cnt<n;i++)for(int j=0;j<b&&cnt<n;j++)cout<<x0+i<<" "<<y0+j<<'\n',cnt++;
        return 0;
        part:;
    }
    cout<<"NO";
}
```
