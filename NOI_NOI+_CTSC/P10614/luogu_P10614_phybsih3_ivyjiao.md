三倍经验：[P4590 [TJOI2018] 游园会](https://www.luogu.com.cn/problem/P4590)、[P10614 BZOJ3864 Hero meet devil](https://www.luogu.com.cn/problem/P10614)、[AT_abc391_g [ABC391G] Many LCS](https://www.luogu.com.cn/problem/AT_abc391_g)。

---

DP of DP 题目。

这道题的内层 DP 是 LCS，回忆 LCS 的 DP 方程：

设此时 $S$ 为第 $i$ 位，$T$ 为第 $j$ 位，则有：

$dp_{i,j}= \begin{cases}
  dp_{i-1,j-1}+1 & S_i=T_j \\
  \max(dp_{i-1,j},dp_{i,j-1}) & S_i\neq T_j
\end{cases}$

我们考虑状压 dp，预处理出每个 LCS 状态 $A$ 后面接每个字母与 $S$ 的 LCS 的状态是什么，容易发现这个操作与原串无关，等价于在 LCS 数组下面加一个 $x$，我们只需要匹配新加进来的这一位就能得出答案。记为 $nxt_{A,x}$，$x$ 为后面接的东西。

状压过程就是长为 $n$ 的字符串，对于每一位，$0$ 是不在 $S$ 与 $T$ 的 LCS 中，$1$ 是在，详见代码。

设 $f_{i,A}$ 为考虑 $T$ 的前 $i$ 位，与 $S$ 的 LCS 为 $A$ 的方案数。

对于每个 $x$，每次转移从 $f_{i,A}$ 转移到 $f_{i+1,nxt_{A,x}}$。

初值就是 $f_{0,0}=1$。

时间复杂度 $O(Tmk\times 2^n)$，此题 $k=4$。

代码：

```cpp
#include<bits/stdc++.h>
using namespace std;
const int p=1e9+7;
int t,n,m,dp[1001][1<<15],g[16],h[16],nxt[1<<15][5],a[16],ans[16];
char s[16];
int get(int S,int c){
    int ans=0;
    for(int i=1;i<=n;i++) g[i]=g[i-1]+((S>>(i-1))&1);
    for(int i=1;i<=n;i++){
        if(a[i]==c) h[i]=g[i-1]+1;
        else h[i]=max(h[i-1],g[i]);
    }
    for(int i=1;i<=n;i++) ans+=(1<<(i-1))*(h[i]-h[i-1]);
    return ans;
}
int main(){
    cin>>t;
    while(t--){
        memset(ans,0,sizeof ans);
        memset(dp,0,sizeof dp);
        scanf("%s",s+1);
        cin>>m;
        n=strlen(s+1);
        for(int i=1;i<=n;i++){
            if(s[i]=='A') a[i]=1;
            if(s[i]=='T') a[i]=2;
            if(s[i]=='G') a[i]=3;
            if(s[i]=='C') a[i]=4;
        }
        for(int S=0;S<(1<<n);S++){
            nxt[S][1]=get(S,1);
            nxt[S][2]=get(S,2);
            nxt[S][3]=get(S,3);
            nxt[S][4]=get(S,4);
        }
        dp[0][0]=1;
        for(int i=0;i<m;i++){
	        for(int S=0;S<(1<<n);S++){
                (dp[i+1][nxt[S][1]]+=dp[i][S])%=p;
                (dp[i+1][nxt[S][2]]+=dp[i][S])%=p;
                (dp[i+1][nxt[S][3]]+=dp[i][S])%=p;
                (dp[i+1][nxt[S][4]]+=dp[i][S])%=p;
            }
        }
        for(int S=0;S<(1<<n);S++) (ans[__builtin_popcount(S)]+=dp[m][S])%=p;
        for(int i=0;i<=n;i++) cout<<ans[i]<<endl;
    }
}
```
