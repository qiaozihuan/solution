结束前 5 min 极限通过所有大样例。

$$n \le 10$$ 和 AB 性质都是简单的。A 性质显然是 $1$，B 性质是组合数。所以直接考虑 C 性质做法。

我们发现，题目中 $0,1,2,3$ 的限制都可以用有向图来刻画：如果 $x > y$，就连一条有向边 $x \rightarrow y$。连出环显然是无解的，这等价于出现一个 $3$ 在 $1$ 前面或者一个 $2$ 在 $0$ 前面。

然后要做的事情等价于拓扑序计数。这个是 NP 的，所以考虑发现一些图的性质。

发现有很多边都是没有用的，比方说 $x \rightarrow y \rightarrow z$ 时，$x \rightarrow z$ 就是不必要的。

经过充分长时间的手玩后，我们发现，这个东西可以看成是由 $op_i=0$ 的 $i$ 组成的链和由 $op_i=3$ 的 $i$ 组成的链作为图的骨架，$3$ 链上的点有一些指向 $0$ 链上的边，问这个图的拓扑序个数。

举个例子：对于 $[0,3,0,3,3,0,0,3,0,3]$，这张图长成这个样子：（有一条 $4 \rightarrow 6$ 的边未画出）

![](https://cdn.luogu.com.cn/upload/image_hosting/329k92r6.png)

给 $3$ 链上的点定义一个 $M_i$ 表示 $3$ 链上从下往上数第 $i$ 个点指向的最高的 $0$ 链上的点是哪个。

考虑 DP。令 $f_{i,j}$ 表示我们将 $[1,i+j]$ 填入 $0$ 链上最低的 $i$ 个点，$3$ 链上最低的 $j$ 个点的方案书。

转移是明显的：

+ $dp_{i,j} \rightarrow dp_{i+1,j}$

+ $dp_{i,j} \rightarrow dp_{i,j+1} (i \ge M_{j+1})$

可以 $n^2$。

我们获得了 $60$ 分。

考虑正解，发现正解的图长成这个样子：

![](https://cdn.luogu.com.cn/upload/image_hosting/fqm8ey5t.png)

用与 C 性质做法类似的 DP 转移即可。

时间复杂度 $\mathcal{O}(n^2)$。

赛时代码，略显简陋，如阅读不便请见谅。

```cpp
#include<bits/stdc++.h>
#define int long long
using namespace std;
const int N=5007,mod=998244353;
int n,op[N];
int dp[N][N];
int C0,C1,C2,C3;
int Mat01[N],Mat23[N];
signed main(){
    #ifndef ONLINE_JUDGE
    freopen("permutation.in","r",stdin);
    freopen("permutation.ans","w",stdout);
    #endif
    cin>>n;
    for(int i=1;i<=n;i++){
        cin>>op[i];
        if(op[i]==0)C0++;
        if(op[i]==1)C1++;
        if(op[i]==2)C2++;
        if(op[i]==3)C3++;
    }
    for(int i=1;i<=n;i++){
        for(int j=i+1;j<=n;j++){
            if(op[i]==3&&op[j]==1){
                cout<<0<<endl;
                return 0;
            }
            if(op[i]==2&&op[j]==0){
                cout<<0<<endl;
                return 0;
            }
        }
    }
    int lst=0;
    int c2=0,c1=0;
    for(int i=1;i<=n;i++){
        if(op[i]==0||op[i]==3)continue;
        if(op[i]==2)c2++;
        else c1++,Mat01[C0+c1]=c2;
    }
    lst=0;
    int c3=0,c0=0;
    for(int i=n;i>=1;i--){
        if(op[i]==1||op[i]==2)continue;
        if(op[i]==0)c0++;
        else c3++,Mat23[C2+c3]=c0;
    }
    dp[0][0]=1;
    for(int i=0;i<=C0+C1;i++){
        for(int j=0;j<=C2+C3;j++){
            if(j<C2+C3){
                if(i>=Mat23[j+1])(dp[i][j+1]+=dp[i][j])%=mod;
            }
            if(i<C0+C1){
                if(j>=Mat01[i+1])(dp[i+1][j]+=dp[i][j])%=mod;
            }
        }
    }
    cout<<dp[C0+C1][C2+C3]<<endl;
    return 0;
}
```
