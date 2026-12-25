本蒟蒻很菜，题解写的可能很啰嗦，不想看的跳过吧。

---

## 初步分析

其实题目中对于“有趣”的路线定义提示的很明显。

- 首先是第一条，我们发现路线必须是最短的，也就是去的时候往右上方向走，回来的时候往左下方向走。
- 第二条直接提醒我们要利用 LGV 引理来来计数。（这不是定义吗？）
- 第三条也是一个很常见的约束。

观察到要求一个人一去一回，我们可以将其转化为两个人分别从 $(1,2)$ 和 $(2,1)$ 走到 $(n-1,m)$ 和 $(n,m-1)$。由于我们做过[小海龟](https://www.luogu.com.cn/problem/CF348D)这道题，我们可以利用 DP 来统计路径，而且我们也知道，**肯定**先游览游览 $x+y$ 较小的点。

## 进一步优化

正当你以为这是一道双倍经验时，发现 $n,m \le 10^6$，根本无法常规的枚举。

注意到其实只有那 $k$ 个景点才是重要的，所以我们只需要枚举那些景点。

因为我们是两个人同时走，固然可以设 $dp_{ij}$ 表示第一个人走到了第 $i$ 个景点、第二个人走到了第 $j$ 个景点时的路径方案数。我们又发现其实 $i$ 和 $j$ 是等价的，故我们又可以钦定 $i>j$，减少分类讨论。

转移方程组相信各位大佬已经推出来了：

$$
{{\Delta x_{ji}+\Delta y_{ji}\choose{\Delta x_{ji}}}}dp_{i-1j}\to dp_{i-1i},\quad {{\Delta x_{i-1i}+\Delta y_{i-1i}\choose{\Delta x_{i-1i}}}}dp_{i-1j}\to dp_{ij}
$$

$$
{{\Delta x_{ji}+\Delta y_{ji}\choose{\Delta x_{ji}}}}dp_{ji-1}\to dp_{ii-1},\quad {{\Delta x_{i-1i}+\Delta y_{i-1i}\choose{\Delta x_{i-1i}}}}dp_{ji-1}\to dp_{ji}
$$

由于我们要从 $(1,2)$ 和 $(2,1)$ 走到 $(n-1,m)$ 和 $(n,m-1)$，所以我们不妨添加这些点进入特殊点的集合里面，方便我们统计。

## 输出答案及代码

显而易见的，根据 LGV 引理的定义，我们要分别处理出从 $(1,2)$ 和从 $(2,1)$ 走时到最后面的特殊点的路径，然后相减除去冗余路径。因为两个人的位置可以交换，所以答案还要乘 2。

以下是我~~丑陋~~的代码：

```cpp
#include<bits/stdc++.h>
#define int long long
using namespace std;

constexpr int N=2e6+5,K=3e3+5,mod=1e9+7;
int n,m,k,x,y;
int sum[N],inv[N];
int dp[K][K];
class landscape{
public:
    int x,y;
    bool operator < (const landscape &l) const{ return x+y<l.x+l.y;}
}a[K];//优雅的结构体

int fastpow(int a,int b){
    if(b==0) return 1;
    int tmp=fastpow(a,b>>1);
    if(b&1) return tmp*tmp%mod*a%mod;
    else return tmp*tmp%mod;
}

void prework(){
    sum[0]=1;
    for(int i=1;i<N;i++) sum[i]=(sum[i-1]*i)%mod;
    inv[N-1]=fastpow(sum[N-1],mod-2);
    for(int i=N-1;i>0;i--) inv[i-1]=(inv[i]*i)%mod;
}

int C(int n,int k){ return n<0||k<0||k>n?0:sum[n]*inv[k]%mod*inv[n-k]%mod;}
//预处理组合数

int solve(int stx,int sty){
    memset(dp,0,sizeof(dp)); dp[stx][sty]=1;
    for(int i=3;i<=k;i++){
        for(int j=1;j<=i-2;j++){
            int dx1=a[i].x-a[j].x,dy1=a[i].y-a[j].y;
            int dx2=a[i].x-a[i-1].x,dy2=a[i].y-a[i-1].y;
            int val1=C(dx1+dy1,dx1),val2=C(dx2+dy2,dx2);
            dp[i-1][i]=(dp[i-1][i]+dp[i-1][j]*val1%mod)%mod;
            dp[i][j]=(dp[i][j]+dp[i-1][j]*val2%mod)%mod;
            dp[i][i-1]=(dp[i][i-1]+dp[j][i-1]*val1%mod)%mod;
            dp[j][i]=(dp[j][i]+dp[j][i-1]*val2%mod)%mod;
        }
    }
    return dp[k-1][k];
}
//求DP

signed main(){
    ios::sync_with_stdio(false);
    cin.tie(0); cout.tie(0);
    prework();
    cin>>n>>m>>k;
    int tot=0;
    a[++tot]={1,2},a[++tot]={2,1};
    for(int i=1;i<=k;i++){
        cin>>x>>y;
        if((x==1&&y==1)||(x==n&&y==m)) continue;//重要点此时无疑是无用的
        a[++tot]={x,y};
    }//这里感谢一下题解区大哥，必须要这样写，不然可能破坏起始点和结尾点排序后的顺序，导致WA 19pts
    a[++tot]={n-1,m},a[++tot]={n,m-1};
    sort(a+3,a+tot-1); k=tot;
    cout<<(2*((solve(1,2)-solve(2,1)+mod)%mod))%mod;
}
```
## 结语
这无疑是一道很好的 LGV 引理入门题，让大家灵活使用 LGV 引理与 DP 结合。（这个东西在图论中的计数还是很有用的~）
