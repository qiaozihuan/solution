# [P6001](https://www.luogu.com.cn/problem/P6001)          

发现 $S$ 很小，所以令 $dp_i$ 表示分段分到 $i$ 的最小值，做 $S$ 次转移就可以得到所有答案。      

暴力转移一次应该是最好能做到 $O(\frac{n^2m}{\omega})$，考虑优化。转移形如 $g_j=\min(g_j,dp_i+c\times (pre_j-pre_i))$，其中 $c$ 是能通过 $[i+1,j]$ 的测试点的人数。发现固定 $i$，$c$ 随 $j$ 的增长而减小，并且最多有 $n+1$ 种取值，于是维护每个人当前第一个无法通过的测试点位置，然后系数分成 $O(n)$ 段转移，可以表示成区间取 $\min$ 的形式。表示成后缀取 $\min$ 是不优的，不会影响答案，所以这部分可以做到不带 $\log$，不过对于指针的排序需要一个小 $\log$，复杂度 $O(nmS\log n)$。          

代码：        


```cpp
#include<bits/stdc++.h>
#define int long long
using namespace std;
int n,m,S,pre[500003],dp[20003],g[20003],zz[53];
int stk[53];
string a[53];
int mnv[20003][53];
signed main(){
    ios::sync_with_stdio(false);
    cin>>n>>m>>S;
    for(int i=1;i<=m;i++)cin>>pre[i];
    for(int i=1;i<=m;i++)pre[i]+=pre[i-1];
    for(int i=1;i<=n;i++)cin>>a[i];
    for(int i=1;i<=m;i++)dp[i]=2000000000000ll;
    for(int i=1;i<=S;i++){
        for(int j=0;j<=m;j++){
            for(int u=0;u<=n;u++)mnv[j][u]=2000000000000ll;
            g[j]=2000000000000ll;
        }
        for(int j=1;j<=n;j++)zz[j]=1;
        for(int j=0;j<m;j++){
            for(int u=1;u<=n;u++){
                zz[u]=max(zz[u],j+1);
                while(zz[u]<=m&&a[u][zz[u]-1]=='1')zz[u]++;
                stk[u]=zz[u];
            }
            sort(stk+1,stk+n+1);
            stk[0]=j+1;
            for(int u=0;u<=n;u++)mnv[stk[u]][n-u]=min(mnv[stk[u]][n-u],dp[j]-pre[j]*(n-u));
            for(int u=0;u<=n;u++){
                mnv[j+1][u]=min(mnv[j+1][u],mnv[j][u]);
                g[j+1]=min(g[j+1],mnv[j+1][u]+u*pre[j+1]);
            }
        }
        for(int j=0;j<=m;j++)dp[j]=g[j];
        cout<<dp[m]<<'\n';
    }
    return 0;
}
```
