被自己吓死了，赛后复刻写错了以为考场思路是假的。

---

显然最短路径一定一直向右走。

设 $nx_i$ 表示从 $i$ 开始向右走一步最远位置，$vis_{i,j}$ 表示从 $i$ 开始到 $j$ 的最短路径方案数，$dis_{i,j}$ 则表示最短路径长度，暂不考虑不连通。

考虑分层，有 $vis_{i,j}[dis_{i,k}>dis_{i,j}][nx_j\ge k]\to vis_{i,k}$。这样的问题在于，我们实际上花费了大量时间处理了 $vis>2$ 的情况，考虑简化。

有趣的是，第一层一定是一个 1 连续段，而每层可能产生贡献的也都是相同连续段。所以考虑用连续相同段作为状态，而其余前缀看做 $+\infty$。而进一步的，发现这个连续段实际上除了自身产生贡献以外，向下一层的贡献只有连续段末三位的信息决定，也就意味着，若设 $f/g_{i,j}$ 表示 $[i,i+j]$ 为 1，再往前的部分为 $+\infty$ 的话，全局的 1/2 的个数是多少，那么 $f_{i,j}=f_{i+j-1,1}+j-1,g_{i,j}=g_{i+j-1,1}(j>1)$。因此实际上只有 $O(n)$ 个状态有效。考虑转移。

+ $nx_{i+j}=i+j$：此时只有当前段产生贡献，$f_{i,j}=j+1,g_{i,j}=0$。
+ $j=0$：
  + $nx_i=nx_{i-1}$：此时只有当前段产生贡献，$f_{i,j}=1,g_{i,j}=0$。
  + $nx_i>nx_{i-1}$：此时只有 $(nx_{i-1},nx_i]$ 一段会产生新贡献，而这一段为 1，所以 $f_{i,j}=1+f_{nx_{i-1}+1,nx_i-nx_{i-1}-1},g_{i,j}=g_{nx_{i-1}+1,nx_i-nx_{i-1}-1}$。
+ $j=1$：
  + $nx_{i+1}=nx_{i-1}$：此时只有当前段产生贡献，$f_{i,j}=2,g_{i,j}=0$。
  + $nx_{i+1}=nx_{i}$：此时只有 $(nx_{i-1},nx_{i+1}]$ 一段会产生新贡献，而这一段为 2，$f_{i,j}=2,g_{i,j}=f_{nx_{i-1}+1,nx_{i+1}-nx_{i-1}-1}$。
  + $nx_{i+1}>nx_{i}$：此时只有 $(nx_i,nx_{i+1}]$ 一段会产生新贡献，而这一段为 1，所以 $f_{i,j}=2+f_{nx_i+1,nx_{i+1}-nx_i-1},g_{i,j}=g_{nx_i+1,nx_{i+1}-nx_i-1}$。

时间复杂度 $O(n)$。作者由于场上想写递归但是发现栈空间爆了所以换成了递推，所以代码比较奇异搞笑，请见谅。

```cpp
#include<bits/stdc++.h>
#define ll long long
using namespace std;
const int N=2e6+5;
int c,T,n;
ll d,id[N],ans;
int nx[N],f[N][2],g[N][2],vs[N][2];
inline int fc(int i,int j){
    if(j>1) return f[i+j-1][1]+j-1;
    return f[i][j];
}
inline int gc(int i,int j){
    if(j>1) return g[i+j-1][1];
    return g[i][j];
}
inline void dp(int i,int j){
    if(j>1) return dp(i+j-1,1);
    if(vs[i][j]) return;
    vs[i][j]=1;
    if(nx[i+j]==i+j){
        f[i][j]=j+1,g[i][j]=0;
        return;
    }
    if(!j){
        if(nx[i-1]==nx[i]){
            f[i][j]=1,g[i][j]=0;
            return;
        }
        dp(nx[i-1]+1,nx[i]-nx[i-1]-1);
        f[i][j]=1+fc(nx[i-1]+1,nx[i]-nx[i-1]-1);
        g[i][j]=gc(nx[i-1]+1,nx[i]-nx[i-1]-1);
        return;
    }
    if(nx[i+1]==nx[i-1]){
        f[i][j]=2,g[i][j]=0;
        return;
    }
    if(nx[i+1]==nx[i]){
        dp(nx[i-1]+1,nx[i+1]-nx[i-1]-1);
        f[i][j]=2,g[i][j]=fc(nx[i-1]+1,nx[i+1]-nx[i-1]-1);
        return;
    }
    dp(nx[i]+1,nx[i+1]-nx[i]-1);
    f[i][j]=2+fc(nx[i]+1,nx[i+1]-nx[i]-1);
    g[i][j]=nx[i]-nx[i-1]+gc(nx[i]+1,nx[i+1]-nx[i]-1);
}
inline void solve(){
    cin>>n>>d,ans=0;
    for(int i=1;i<=n;i++){
        cin>>id[i];
        for(int j=0;j<2;j++) vs[i][j]=0;
    }
    nx[n]=n;
    for(int i=n-1,j=n;i;i--){
        while(i<j&&id[j]-id[i]>d) j--;
        nx[i]=j;
    }
    for(int i=n;i;i--){
        dp(i,0);
        if(i<n) dp(i,1);
    }
    for(int i=1;i<=n;i++) if(i!=nx[i])
        ans+=gc(i+1,nx[i]-i-1);
    cout<<ans<<"\n";
}
int main(){
    ios::sync_with_stdio(0);
    cin.tie(0),cout.tie(0);
    cin>>c>>T;
    while(T--) solve();
    return 0;
}
```
