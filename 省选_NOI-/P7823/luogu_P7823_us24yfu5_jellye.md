## 题意
给定长度为 $n$ 的序列 $k$，初始有变量 $x = y = 0$，每次操作可以选择一个数 $p$，花费 $|p - q|$ 的代价使 $p \leftarrow q$，求**依次**使 $x , y$ 中至少有一个为 $k_i$ 的最小总代价。
## 思路
### 部分分 $40$ 分
不妨记 $k_0 = 0$。注意到一个变量为 $k_i$ 时，另一个变量一定是 $k_0 , k_1 , ... , k_{i-1}$ 中的一个。因此我们设 $dp_{i,j}$ 表示变量分别为 $k_i , k_j$ 时的最小代价和。

那么，初始条件为：
$$
dp_{i , j} = 
\begin{cases}
0 & i = j = 0\\
\mathrm{INF} & otherwise\\
\end{cases}
$$
答案为：
$$\min_{i=0}^{n} dp_{n , i}$$
考虑转移。对于一个在 $k_{i-1}$，一个在 $k_j$ 的状态，有两种情况：

- 从 $k_j$ 到 $k_i$。此时有
$$dp_{i,i-1} \leftarrow \min(dp_{i,i-1},dp_{i-1,j}+|k_i-k_j|)$$
- 从 $k_{i-1}$ 到 $k_i$。此时有
$$dp_{i,j} \leftarrow \min(dp_{i,j},dp_{i-1,j}+|k_i-k_{i-1}|)$$
所以我们可以写出部分分代码：
```cpp
#include<bits/stdc++.h>
using namespace std;
#define int long long
const int N=1005;
int n,ans=1e18,k[N],dp[N][N];
int Abs(int x) {return (x>0)?(x):(-x);}
signed main()
{
    cin>>n;
    for(int i=1;i<=n;i++) cin>>k[i];
    memset(dp,0x3f,sizeof(dp));
    dp[0][0]=0LL;
    for(int i=1;i<=n;i++)
        for(int j=0;j<=i;j++)
            dp[i][i-1]=min(dp[i][i-1],dp[i-1][j]+Abs(k[j]-k[i])),
            dp[i][j]=min(dp[i][j],dp[i-1][j]+Abs(k[i]-k[i-1]));
    for(int i=0;i<=n;i++) ans=min(ans,dp[n][i]);
    cout<<ans;
}
```
当然，这份代码的时间复杂度与空间复杂度均为 $O(n^2)$，不能通过此题，预期得分 $40$ 分。
### 部分分 $70$ 分
注意到题目给的特殊性质有 $k_i \le 100$，考虑更改 $dp_{i,j}$ 的定义：一个变量在 $k_i$，另一个在 $j$ 时的最小总代价。这里我采用了离散化将 $k$ 数组映射到 $[0, m - 1]$ 中（$m$ 为 $k$ 中不同元素个数），并且将 $dp$ 滚掉了一维，便于优化。转移同理。

代码的空间复杂度为 $O(n)$，时间复杂度为 $O(n m)$，期望得分 $70$ 分。

代码：
```cpp
#include<bits/stdc++.h>
using namespace std;
#define int long long
const int N=100005;
int n,m,ans=1e18,k[N],h[N],dp[N];
int Abs(int x) {return (x>0)?(x):(-x);}
int Get(int x) {return lower_bound(h,h+m,x)-h;}
signed main()
{
    cin>>n;
    for(int i=1;i<=n;i++) cin>>k[i],h[i]=k[i];
    sort(h,h+n+1);
    m=unique(h,h+n+1)-h;
    memset(dp,0x3f,sizeof(dp));
    dp[0]=0LL;
    for(int i=1;i<=n;i++)
    {
        int Fix=1e18;
        for(int j=0;j<m;j++)
            Fix=min(Fix,dp[j]+Abs(h[j]-k[i])),dp[j]+=Abs(k[i]-k[i-1]);
        dp[Get(k[i-1])]=min(dp[Get(k[i-1])],Fix);
    }
    for(int i=0;i<m;i++) ans=min(ans,dp[i]);
    cout<<ans;
}
```
### 正解
我们发现上述代码的瓶颈在于这段语句：
```cpp
for(int j=0;j<m;j++)
            Fix=min(Fix,dp[j]+Abs(h[j]-k[i])),dp[j]+=Abs(k[i]-k[i-1]);
```
容易发现 $|k_i - k_{i-1}|$ 为定值，所以循环中第二条语句等价于一次全局加操作，可以提出来用一个全局变量维护。

考虑优化第一条语句。将绝对值拆开，有
$$
\begin{cases}
dp_j+h_j-k_i & h_j \ge k_i\\
dp_j-h_j+k_i & h_j < k_i\\
\end{cases}
$$
那么，用两棵线段树分别维护 $dp_j+h_j,dp_j-h_j$，支持单点改、区间查询最小值即可。具体地，用 $val_i$ 表示 $k_i$ 离散化后的下标，记
$$Pre=\min_{j=0}^{val_i}dp_j-h_j,Suf=\min_{j=val_i+1}^{m-1}dp_j+h_j$$
则
$$Fix=\min(Pre+k_i,Suf-k_i)$$
这样，时间复杂度就变为了 $O(n \log n )$，可以通过此题。

代码：
```cpp
#include<bits/stdc++.h>
using namespace std;
#define int long long
const int N=100005;
int n,m,ans=1e18,k[N],h[N],val[N],Add;
int Abs(int x) {return (x>0)?(x):(-x);}
int Get(int x) {return lower_bound(h,h+m,x)-h;}
int Min1[N*4],Min2[N*4];
//Min1:dp[j]-h[j],k[i]>=h[j] (+k[i])
//Min2:dp[j]+h[j],k[i]<h[j] (-k[i])
void pushup(int u)
{
    Min1[u]=min(Min1[u*2],Min1[u*2+1]);
    Min2[u]=min(Min2[u*2],Min2[u*2+1]);
}
void Fix(int u,int l,int r,int idx,int num)
{
    if(l==r)
    {
        Min1[u]=min(Min1[u],num-h[idx]);
        Min2[u]=min(Min2[u],num+h[idx]);
        return;
    }
    int mid=(l+r)/2;
    if(idx<=mid) Fix(u*2,l,mid,idx,num);
    else Fix(u*2+1,mid+1,r,idx,num);
    pushup(u);
}
int Pre(int u,int l,int r,int ql,int qr)
{
    if(l>r) return 1e18;
    if(ql<=l&&r<=qr) return Min1[u];
    else if(l>qr||ql>r) return 1e18;
    else
    {
        int mid=(l+r)/2;
        return min(Pre(u*2,l,mid,ql,qr),Pre(u*2+1,mid+1,r,ql,qr));
    }
}
int Suf(int u,int l,int r,int ql,int qr)
{
    if(l>r) return 1e18;
    if(ql<=l&&r<=qr) return Min2[u];
    else if(l>qr||ql>r) return 1e18;
    else
    {
        int mid=(l+r)/2;
        return min(Suf(u*2,l,mid,ql,qr),Suf(u*2+1,mid+1,r,ql,qr));
    }
}
signed main()
{
    cin>>n;
    for(int i=1;i<=n;i++) cin>>k[i],h[i]=k[i];
    sort(h,h+n+1);
    m=unique(h,h+n+1)-h;
    for(int i=1;i<=n;i++) val[i]=Get(k[i]);
    memset(Min1,0x3f,sizeof(Min1));
    memset(Min2,0x3f,sizeof(Min2));
    Fix(1,0,m-1,0,0);
    for(int i=1;i<=n;i++)
    {
        int Pr=Pre(1,0,m-1,0,val[i])+k[i];
        int Su=Suf(1,0,m-1,val[i]+1,m-1)-k[i];
        int New=min(Pr,Su);
        Fix(1,0,m-1,val[i-1],New-Abs(k[i]-k[i-1]));
        ans=min(ans,New-Abs(k[i]-k[i-1]));
        Add+=Abs(k[i]-k[i-1]);
        //for(int j=0;j<m;j++) Fix=min(Fix,dp[j]+Abs(h[j]-k[i]));
        //dp[val[i-1]]=min(dp[val[i-1]],Fix-Abs(k[i]-k[i-1]));
    }
    //for(int i=0;i<m;i++) ans=min(ans,dp[i]);
    cout<<ans+Add;
}
```
