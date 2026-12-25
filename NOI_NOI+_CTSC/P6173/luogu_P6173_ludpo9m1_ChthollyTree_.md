先考虑如果是序列应该怎么做。

设 $f_{i,j}$ 为前 $i$ 个数，选 $j$ 个入口，最后一个设在 $j$ 位置的最小距离和。

则状态转移方程为：$f_{i,j}=\min_{k<i}{f_{k,j-1}+\sum_{l=k+1}^{i}{(i-l)r_l}}$。

设 ${s1}_{i}=\sum_{j=1}^{i} r_j$，$s2_{i}=\sum_{j=1}^{i} ir_i$。

则状态转移方程为 $f_{i,j}=\min_{k<i}{f_{k,j-1}+i(s1_i-s1_k)-s2_i+s2_k}$。

即对于最优决策点 $k'$，$f_{k',j-1}+s2_{k'}=is1_{k'}+f_{i,j}-is1_i+s2_i$。

然后就是经典的斜率优化 DP 的套路，维护所有点 $(s1_{i},f_{i,j-1}+s2_{i})$ 构成的下凸包即可，因为横坐标递增，直接用单调队列维护即可。

本题断环成链然后枚举断点 DP $n$ 次即可，时间复杂度 $O(n^2k)$。

为了实现方便，我的代码使用了大量 vector 和 lambda 表达式，整体码风可能比较丑陋。

update on 8.14 修复了一下公式中的笔误。

```cpp
#include <unordered_map>
#include <algorithm>
#include <iostream>
#include <utility>
#include <cstring>
#include <iomanip>
#include <vector>
#include <bitset>
#include <string>
#include <stack>
#include <queue>
#include <cmath>
#include <list>
#include <map>
#include <set>

#define c1(x) __builtin_popcount(x)
#define Code ios::sync_with_stdio(0);
#define by cin.tie(0);
#define lfy_syx_172 cout.tie(0);
#define ri register
#define il inline
#define uint unsigned long long
#define lowbit(x) x&-x
#define int long long
#define i128 __int128
#define pb push_back
#define db double

using namespace std;

typedef pair<int,int> pii;
typedef pair<db,db> pdd;

const int N=2e3+10;
int n,k,r[N],q[N],h,t;

int dp(int st)
{
    vector<int> s1(n+1,0),s2(n+1,0);
    for(int i=1;i<=n;i++) s1[i]=s1[i-1]+r[st+i-1];
    for(int i=1;i<=n;i++) s2[i]=s2[i-1]+i*r[st+i-1];
    vector<vector<int>> f(n+1,vector<int>(k+1,1e18));
    f[0][0]=0;
    for(int i=1;i<=k;i++)
    {
        auto X=[&](int p)->int{
            return s1[p];
        };
        auto Y=[&](int p)->int{
            return f[p][i-1]+s2[p];
        };
        auto slope=[&](int a,int b)->db
        {
            return (Y(a)-Y(b))*1.0/(X(a)-X(b));
        };
        h=t=1;
        q[1]=0;
        for(int j=1;j<=n;j++)
        {
            while(h<t&&slope(q[h],q[h+1])<j) h++;
            int kk=q[h];
            f[j][i]=f[kk][i-1]+j*(s1[j]-s1[kk])-s2[j]+s2[kk];
            while(h<t&&slope(q[t-1],q[t])>slope(q[t],j)) t--;
            q[++t]=j;
        }
    }
    return f[n][k];
}

signed main()
{
    Code by lfy_syx_172
    cin>>n>>k;
    for(int i=1;i<=n;i++) cin>>r[i];
    reverse(r+1,r+1+n);
    for(int i=1;i<=n;i++) r[i+n]=r[i];
    int ans=1e18;
    for(int i=1;i<=n;i++) ans=min(ans,dp(i));
    cout<<ans;
    return 0;
}
```
