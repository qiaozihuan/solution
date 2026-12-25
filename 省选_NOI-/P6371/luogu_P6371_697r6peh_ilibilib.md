## 分析：

数位 DP 的板子，不过需要对于不同范围的 $x$  特殊处理一下。

$x\le 10^6$ 时：

让 $DP_{i,j}$ 表示枚举到第 $i$ 位时模数为 $j$ 的答案，然后就是标准的记忆化搜索数位 DP。复杂度为 $O(x\times \lg AB)$。

不过需要注意的是，前导 $0$ 一定是可放的，然而 $0$ 这个数字在中间不一定是可放的，所以要加个变量记录当前是不是还没开始放数。

$x\geq 10^6$ 时：

枚举即可。

## code：

```cpp
#include<bits/stdc++.h>
#define int long long
using namespace std;
const int N=1e6+10,lim=1e6;
int dp[20][N][2],mx[N];
int x;
bool f[20],vis[20][N][2];
inline int dfs(int len,int sum,bool lim,bool bg)
{
    if(!len) return (sum==0);
    if(!lim)
    {
        if(vis[len][sum][bg]) return dp[len][sum][bg];
        vis[len][sum][bg]=true;
        for(int i=0;i<=9;++i) if(f[i]||(i==0&&!bg)) dp[len][sum][bg]+=dfs(len-1,(sum*10+i)%x,0,max((long long)bg,i));
        return dp[len][sum][bg];
    }
    else
    {
        int ans=0;
        for(int i=0;i<mx[len];++i) if(f[i]||(i==0&&!bg)) ans+=dfs(len-1,(sum*10+i)%x,0,max((long long)bg,i));
        if(f[mx[len]]) ans+=dfs(len-1,(sum*10+mx[len])%x,1,1);
        return ans;
    }
}
int solve(int n)
{
    int len=0,ans=0;
    for(;n;n/=10) mx[++len]=n%10;
    return dfs(len,0,1,0);
}
bool check(int n)
{
    for(;n;n/=10) if(!f[n%10]) return false;
    return true;
}
signed main()
{
    int l,r;string s;
    cin>>x>>l>>r;
    cin>>s;for(int i=0;s[i];++i) f[s[i]-'0']=true;
    if(x<=lim) cout<<solve(r)-solve(l-1);
    else
    {
        int ans=0;
        for(int i=(l/x)*x;i<=r;i+=x) if(i>=l&&i<=r) ans+=check(i);
        cout<<ans;
    }
    return 0;
}
```
