人生呐，能不能放过我这一次。

首先，把某个货物移动到另一个位置，然后换一个放在货车上，一定不比直接拿想要的那几个更优。

接着，如果钦定第 $i$ 次往返的路程一定比第 $i+1$ 次要小，那么除了第一次往返以外，其余的往返都需要恰好运送 $w$ 个货物。这基于简单的贪心策略。

然后，可以 dp 了。考虑倒着做这个 dp，设 $dp_{i,j,k}$ 表示只考虑编号为 $i\sim n$ 的货物，运回去了 $j$ 个，且一共走了 $k$ 单位路程，可以获得的最大价值。

转移分为两种，第一种是不选，也就是

$$dp_{i,j,k}=\max(dp_{i,j,k},dp_{i+1,j,k})$$

第二种是选第 $i$ 个货物，也就是

$$dp_{i,j,k}=\max(dp_{i,j,k},dp_{i+1,j-1,k+[j\bmod w=1]\times2(i-1)}+a_i)$$

容易发现，我们并不关心 $j$ 的值，但是关心 $j\bmod w$ 的值。所以把第二维改成其模 $w$ 的值，第二个式子变为

$$dp_{i,j,k}=\max(dp_{i,j,k},dp_{i+1,(j-1)\bmod w,k+[j=1]\times2(i-1)}+a_i)$$

时间复杂度 $\Theta(nwd)$，空间可以滚动数组优化到 $\Theta(wd)$。

还是冲不过去？这个 dp 状态似乎不好优化了，我们需要在别的角度上，看能不能优化这个问题。

这个时候考虑答案的上界是什么，也就是 $d$ 变成无穷大的时候，这个问题的答案是什么。显然就是 $\sum a$。而在一次选 $w$ 个的情况下，路程是 $\frac{n^2}{w}$ 级别。

因此，计算出把所有货物运走需要的路程（不一定要最小，让这个答案在 $\frac{n^2}{w}$ 级别即可），记作 $lim$。那么当 $d\geq lim$ 的时候，答案就是 $\sum a$，否则跑 dp。

你会惊奇地发现，这样在后面跑 dp 的时候，$d$ 也只能到 $\frac{n^2}{w}$ 而不是 $n^2$ 级别。所以时间复杂度就是 $\Theta(nw\cdot\frac{n^2}{w})=\Theta(n^3)$，空间复杂度 $\Theta(n^2)$，足以通过。

```cpp
#include <bits/stdc++.h>
using namespace std;
#define int long long
#define fr first
#define sc second
#define pii pair<int,int>
#define yes cout<<"Yes\n"
#define no cout<<"No\n"
#define fo(i,l,r) for(int i=l;i<=r;i++)
#define ro(i,r,l) for(int i=r;i>=l;i--)
const int N=455;
int n,w,d,a[N];
vector<vector<vector<int> > >dp;
signed main(){
    ios::sync_with_stdio(0);
    cin.tie(0);
    cout.tie(0);
    cin>>n>>w>>d;
    fo(i,2,n)
        cin>>a[i];
    int mxd=0;
    fo(i,2,n)
        mxd+=(i+w-1)/w*2;
    if (d>=mxd){
        int rs=0;
        fo(i,2,n)
            rs+=a[i];
        cout<<rs<<'\n';
        return 0;
    }
    dp.resize(2,vector<vector<int> >(w+5,vector<int>(d+5,-1e18)));
    dp[n&1^1][0][0]=0;
    ro(i,n,2){
        fo(j,0,w-1)
            fo(k,0,d)
                dp[i&1][j][k]=-1e18;
        if (w>1){
            fo(k,0,d){
                dp[i&1][0][k]=max(dp[i&1^1][w-1][k]+a[i],dp[i&1^1][0][k]);
                dp[i&1][1][k]=dp[i&1^1][1][k];
            }
            fo(k,(i-1)*2,d)
                dp[i&1][1][k]=max(dp[i&1^1][0][k-2*(i-1)]+a[i],dp[i&1][1][k]);
            fo(j,2,w-1)
                fo(k,0,d)
                    dp[i&1][j][k]=max(dp[i&1^1][j-1][k]+a[i],dp[i&1^1][j][k]);
        }
        else{
            fo(k,0,d)
                dp[i&1][0][k]=dp[i&1^1][0][k];
            fo(k,(i-1)*2,d)
                dp[i&1][0][k]=max(dp[i&1^1][0][k-2*(i-1)]+a[i],dp[i&1][0][k]);
        }
    }
    int rs=0;
    fo(i,0,w-1)
        fo(j,0,d)
            rs=max(rs,dp[0][i][j]);
    cout<<rs<<'\n';
    return 0;
}
```
