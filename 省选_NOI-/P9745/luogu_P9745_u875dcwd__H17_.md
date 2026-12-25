## 题目分析

一开始我们有一个树形 DP 的想法。状态时 $f_{u,i}$ 表示 $u$ 子树决策好了，$u$ 在一个大小是 $i$ 的连通块中的权值之和。为了方便这里权值**不计入** $u$ 所在连通块。

但是值域会爆炸，所以考虑异或的性质，尝试拆位。我们考虑两个连通块的异或和分别是 $a,b$（$a_i$ 后面可能表示 $a$ 的第 $i$ 位）贡献是 $a\times b=(\sum a_i\times 2^i)\times (\sum b_i\times 2^i)$。我们拆成 $\sum ((a_i\times 2^i)\times (\sum b_j\times 2^j))$ 这样。于是状态时 $f_{u,i,j}$ 表示 $u$ 为根的子树中第 $i$ 位是 $j$ 时的贡献。这里“贡献”指的是上面那个拆式子形式第 $i$ 项。

时间复杂度 $O(n\log V)$。

## 代码

```cpp
#include<bits/stdc++.h>
using namespace std;
constexpr int N=5e5+1,p=998244353;
int n,fa[N],f[N][63][2],lst[63][2],g[N];
long long a[N];
vector<int>e[N];
void dp(int u){
    for(int i=0;i<63;i++)
        f[u][i][(a[u]>>i)&1]=1;
    for(auto v:e[u]){
        if(v==fa[u])
            continue;
        dp(v);
        for(int i=0;i<63;i++)
            for(int j=0;j<=1;j++)
                lst[i][j]=f[u][i][j],f[u][i][j]=0;
        for(int i=0;i<63;i++)
            for(int j=0;j<=1;j++){
                (f[u][i][j]+=(1ll*lst[i][j]*g[v])%p)%=p;
                for(int k=0;k<=1;k++)
                    (f[u][i][j]+=(1ll*lst[i][j^k]*f[v][i][k])%p)%=p;
            }
    }
    for(int i=0;i<63;i++)
        (g[u]+=((1ll<<i)%p)*f[u][i][1]%p)%=p;
    return;
}
string program(){
    cin>>n;
    for(int i=1;i<=n;i++)
        cin>>a[i];
    for(int i=2;i<=n;i++){
        cin>>fa[i];
        e[fa[i]].push_back(i),e[i].push_back(fa[i]);
    }
    dp(1);
    print("{}",g[1]);
    return"H17";
}
string H17=program();
int main(){
    return 0;
}
```
