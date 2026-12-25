## 题意
给定一个长度为 $n$ 的序列 $t$ 和正整数 $A,B$，对于 $A,B$ 中的一个数 $X$，你可以选择任意一个数 $C$，让后花费 $|X- C|$ 的代价，使 $X \leftarrow C$。求**依次**使 $A,B$ 中的至少一个数为 $t_i$ 的最小总代价。
## 思路
首先我们将 $t_i,A,B$ 离散化，用 $Get(X)$ 表示 $X$ 在其中的排名，离散化后有 $m$ 个数。注意到任务 $t_i$ 完成时另一人一定在 $t_j$ 或 $A,B$，其中 $j \in [1, i]$，不妨设 $dp_{i,Get(j)}$ 表示一人在 $t_i$，另一人在 $j$ 时的最小总代价。对于 $i=1$，有
$$dp_{1,Get(A)}=|t_1-B|,dp_{1,Get(B)}=|t_1-A|$$
而对于 $i \in [2, n]$，有转移
$$dp_{i,Get(j)} = dp_{i-1,Get(j)}+|t_i-t_{i-1}|,j \in [0,m-1]$$
且
$$dp_{i,Get(t_{i-1})} = \min_{j=0}^{m-1} dp_{i-1,Get(j)}+|t_i-j|$$
发现第一个转移将第一维滚掉，不难写出时间复杂度为 $O(nm)$、空间复杂度为 $O(n)$ 的代码：
```cpp
#include<bits/stdc++.h>
using namespace std;
#define int long long
const int N=300005;
int n,m,A,B,ans=1e18,t[N],h[N],dp[N],cnt;
int Abs(int x) {return (x>0)?(x):(-x);}
int Get(int x) {return lower_bound(h,h+m,x)-h;}
signed main()
{
    cin>>n>>A>>B;
    h[cnt++]=A,h[cnt++]=B;
    for(int i=1;i<=n;i++) cin>>t[i],h[cnt++]=t[i];
    sort(h,h+cnt);
    m=unique(h,h+cnt)-h;
    memset(dp,0x3f,sizeof(dp));
    dp[Get(A)]=Abs(B-t[1]);
    dp[Get(B)]=Abs(A-t[1]);
    for(int i=2;i<=n;i++)
    {
        int Fix=1e18;
        for(int j=0;j<m;j++)
            Fix=min(Fix,dp[j]+Abs(h[j]-t[i])),dp[j]+=Abs(t[i]-t[i-1]);
        dp[Get(t[i-1])]=min(dp[Get(t[i-1])],Fix);
    }
    for(int i=0;i<m;i++) ans=min(ans,dp[i]);
    cout<<ans;
}
```
考虑优化。发现该代码的瓶颈在于
```cpp
    for(int j=0;j<m;j++)
          Fix=min(Fix,dp[j]+Abs(h[j]-t[i])),dp[j]+=Abs(t[i]-t[i-1]);
```
考虑将第二个式子中增加的定值提出，用一个全局变量维护。对于第一个式子，将绝对值拆开，有：
$$
\begin{cases}
dp_j+h_j-k_i & h_j \ge k_i\\
dp_j-h_j+k_i & h_j < k_i\\
\end{cases}
$$
那么我们开两颗线段树，分别维护 $dp_j+h_j$ 和 $dp_j-h_j$，加上 $-k_i$ 与 $k_i$ 即可。时间复杂度 $O(n \log n)$。代码：
```cpp
#include<bits/stdc++.h>
using namespace std;
#define int long long
const int N=300005;
int n,m,A,B,ans=1e18,t[N],h[N],val[N],dp[N],Add,cnt;
int Abs(int x) {return (x>0)?(x):(-x);}
int Get(int x) {return lower_bound(h,h+m,x)-h;}
int Min1[N*4],Min2[N*4];
//Min1:dp[j]-h[j],t[i]>h[j] (+t[i])
//Min2:dp[j]+h[j],t[i]<=h[j] (-t[i])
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
    cin>>n>>A>>B;
    h[cnt++]=A;
    h[cnt++]=B;
    for(int i=1;i<=n;i++) cin>>t[i],h[i+1]=t[i],cnt++;
    sort(h,h+cnt);
    m=unique(h,h+cnt)-h;
    for(int i=1;i<=n;i++) val[i]=Get(t[i]);
    memset(Min1,0x3f,sizeof(Min1));
    memset(Min2,0x3f,sizeof(Min2));
    Fix(1,0,m-1,Get(A),Abs(B-t[1]));
    Fix(1,0,m-1,Get(B),Abs(A-t[1]));
    ans=min(Abs(A-t[1]),Abs(B-t[1]));
    for(int i=2;i<=n;i++)
    {
        int Pr=Pre(1,0,m-1,0,val[i])+t[i];
        int Su=Suf(1,0,m-1,val[i]+1,m-1)-t[i];
        int New=min(Pr,Su);
        Fix(1,0,m-1,val[i-1],New-Abs(t[i]-t[i-1]));
        ans=min(ans,New-Abs(t[i]-t[i-1]));
        Add+=Abs(t[i]-t[i-1]);
    }
    cout<<ans+Add;
}
```
