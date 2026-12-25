考虑 dp。

我们发现带一个一般的状态难以支持最长公共子序列的转移。所以考虑先设计最长公共子序列的 dp。

设计 $f_{i,j}$ 表示考虑两个串 $[1,i]$ 与 $[1,j]$ 这两个前缀的最长公共子序列。

有：

1. 假若 $s_{i} = t_{j}$ 有 $f_{i,j} = f_{i-1,j-1} + 1$。

2. 否则 $f_{i,j} = \max(f_{i,j-1},f-{i-1,j})$。

考虑对于最长公共子序列的一个性质，$f_{i,j-1} \leq f_{i,j} \leq f_{i,j-1} + 1$。

而且 $j \leq 15$，这提示我们把对于所有 $i$ 相同且 $j$ 不同的 $f_{i,j}$ 的差分数组状压下来，然后使用 dp 套 dp 的方式去转移。

具体来说，再设计状态 $dp_{i,S,t}$ 表示考虑到兑奖串第 $i$ 位，并且所有 $f_{i,j}$ 的差分数组状态为 $S$，此时末尾与串 $\texttt{NOI}$ 的匹配位数为 $t$ 的方案树数。

采取填表法转移，每次先将 $f_{i,j}$ 还原出来，然后枚举下一位填什么，按 **内层求解最长公共子序列的动态规划** 求出 $f_{i+1,j}$ 再差分后状压起来作贡献。

那么复杂度是 $O(nk \times 2^k)$ 将空状态剪枝后可以通过。

```cpp
#include<bits/stdc++.h>
#define int long long
using namespace std;
const int mod = 1e9+7;
const int maxk = 16;
const int maxn = 1145;
int dp[1<<maxk][3];
int f[1<<maxk][3];
int n,k;
char T[maxk];
int lcs[maxk];
int nxt[maxk];
void to1(int v){
    for(int i=1;i<=k;i++)
        if((1<<(i-1))&v) lcs[i]=1;
        else lcs[i]=0;
    for(int i=1;i<=k;i++) lcs[i]+=lcs[i-1];
}
int to2(){
    int v=0;
    for(int i=1;i<=k;i++) if(nxt[i]-nxt[i-1]==1) v+=(1<<(i-1));
    return v;
}
int ans[maxk+1];
signed main(){
    cin>>n>>k;
    for(int i=1;i<=k;i++) cin>>T[i];
    dp[0][0]=1;
    for(int i=0;i<n;i++){
        for(int j=0;j<(1<<k);j++){
            for(int t=0;t<3;t++){
                if(dp[j][t]==0) continue;
                //N
                to1(j);
                for(int h=1;h<=k;h++){
                    if(T[h]=='N') nxt[h]=lcs[h-1]+1;
                    else nxt[h]=max(nxt[h-1],lcs[h]);
                }
                f[to2()][1]=(f[to2()][1]+dp[j][t])%mod;
                //O
                to1(j);
                for(int h=1;h<=k;h++){
                    if(T[h]=='O') nxt[h]=lcs[h-1]+1;
                    else nxt[h]=max(nxt[h-1],lcs[h]);
                }
                if(t!=1){
                    f[to2()][0]=(f[to2()][0]+dp[j][t])%mod;
                }else{
                    f[to2()][2]=(f[to2()][2]+dp[j][t])%mod;
                }
                //I
                if(t!=2){
                    to1(j);
                    for(int h=1;h<=k;h++){
                        if(T[h]=='I') nxt[h]=lcs[h-1]+1;
                        else nxt[h]=max(nxt[h-1],lcs[h]);
                    }
                    f[to2()][0]=(f[to2()][0]+dp[j][t])%mod;
                }
            }
        }
        for(int j=0;j<(1<<k);j++)
            for(int t=0;t<3;t++) dp[j][t]=f[j][t],f[j][t]=0;
    }
    for(int j=0;j<(1<<k);j++){
        for(int t=0;t<3;t++){
            to1(j);
            ans[lcs[k]]=(ans[lcs[k]]+dp[j][t])%mod;
        }
    }
    for(int i=0;i<=k;i++) cout<<ans[i]<<'\n';
    return 0;
}

```
