本文下标均从 $1$ 开始。

注意到 $n$ 很小，考虑状压 dp。


设 $dp_{k,i,st}$ 表示当前路径集合为 $st$，当前节点为 $i$，$w_i \bmod 2=k$ 的方案数。

用 $cnt_{i,j}$ 表示 $i$，$j$ 间的边数，当 $i$ 从 $j$ 转移过来（即经过从 $i$ 到 $j$ 的一条边）时，用 $bst$，$bk$ 表示转移前的 $st$ 和 $k$，有：

$$
dp_{i,k,st}=\sum_{j\in A} dp_{j,bk,bst}\times cnt_{j,i}
$$

$bst$ 即从 $A$ 中去除 $i$ 所对应的状态，有 $bst=st\oplus(2^{j-1})$。

由：

$$$k=(bk+i\times \mathrm{sum}(bst))\bmod 2$$$

可得：

$$$bk=k\oplus ((i\times \mathrm{sum}(bst))\bmod 2)$$$

预处理所有 $\mathrm{sum}(A)$ 即可。


初始值：$dp_{0,1,1}=1$。

答案即为：

$$
\sum_{st=1}^{2^n-1} dp_{c,n,st}\times cnt_{j,i}
$$

复杂度 $O(n^22^n)$。

::::info[Code]

```cpp
#include <bits/stdc++.h>
using namespace std;

//快读略
using namespace fastIO;

#define int long long
#define rep(i,b,e) for(int i=(b);i<=(e);i++)
const int N=19;
const int M=19260817;
int n,k;
int dp[2][N][(1<<18)+5];//dp_k,i,st 到i，经过st，当前处于k态方案
int g[N][N];
int sum[(1<<18)+5];
signed main(){
	n=in(),k=in();
    rep(i,1,k){
        int u=in(),v=in();
        g[u][v]++,g[v][u]++;
    }
    rep(i,1,(1<<n)-1)rep(j,1,n)if(i&(1<<(j-1)))
        sum[i]+=j;
    dp[0][1][1]=1;
    rep(st,1,(1<<n)-1){
        rep(k,0,1)rep(i,1,n)if(st&(1<<(i-1))){
            rep(j,1,n)if(i!=j&&(st&(1<<(j-1)))&&g[i][j]){
                //j->i
                int bst=st^(1<<(i-1));
                int bk=k^((i*sum[bst])&1);
                dp[k][i][st]+=dp[bk][j][bst]*g[j][i]%M;
                dp[k][i][st]%=M;
            }
        }
    }
    int ans=0,c=in();
    rep(st,0,(1<<n)-1)if(st&(1<<(n-1)))
        ans+=dp[c][n][st],ans%=M;
    vout(ans);
    return 0;
}

```

::::
