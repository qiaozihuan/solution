一道模拟赛题，涨 trick 了，写篇题解加深理解。

### 赛时思路

先分析题目，要求 $n$ 种方案，使得没有任意走法使得没有平局。观察样例，第一时间想到两种方案如果**本质不同**（即排序后仍然不相同），则方案没有平局。拍一下发现这是错误的（因为题目允许不同顺序，那就可以先去两种不同的洞在去相同的）。没想出其他结论，只能打暴力了……

# 思路

分析暴力代码，发现生成方案的复杂度极高。~~看了一下其他题解~~，竟然是 trick：为优化生成方案的复杂度，先考虑 dp 建维护方案所需的若干互不相同的类。设 $dp_i$ 为选 $i$ 种方案最少要几个怪兽，$dir_i$ 为此时的分类情况。分析一下转移方程，考虑建 $k$ 个长度都为 $j$ 的类，此时其可以维护 $C_k^j$ 种方案，但是要花费 $k\times(12/j)$。方程记为：

$$
dp_{i}=dp_{i-C_k^j}+k\times(12/j)
$$

，$dir_i$ 为 $dir_{i-C_k^j}$ 再加上 $j,k$。转移后就可以维护方案了（代码有注释）。

## 代码

```cpp
#include <bits/stdc++.h>
#define int long long
#define U unsigned
using namespace std;
int n,C[105][105],dp[55],tot,ans[55][55],ch[55],cnt;
vector<pair<int,int>> dir[55];
vector<int>S[55];
void dfs(int id,int n,int m,int la){
    if(id==m+1){
        ++cnt;
        for(int i=1,k=0;i<=m;i++){
            for(int j:S[ch[i]]){
                ans[cnt][++k]=j;
            }
        }
        return;
    }
    for(int i=la+1;i<=n;i++){
        ch[id]=i;
        dfs(id+1,n,m,i);
    }
}// dfs
bool vis[50];
void work(int x,int y){
    tot=0;
    for(int i=1;i<=y;i++){
        S[i].clear();
        for(int j=1;j<=(12/x);j++){
            while(vis[tot])tot++;
            S[i].push_back(tot);
            vis[tot]=1;
        }// 按照 dp 生成维护 x 种方案的类
    }
    dfs(1,y,x,0);
}
signed main() {
	cin.tie(0)->sync_with_stdio(0);
    cin>>n;
    C[0][0]=1;
    for(int i=1;i<=50;i++){
        C[i][0]=1;
        for(int j=1;j<=i;j++)
            C[i][j]=C[i-1][j]+C[i-1][j-1];
    }// 维护组合数
    memset(dp,0x3f,sizeof dp);
    dp[0]=0;
    for(int i=1;i<=n;i++){
        for(int j=1;j<=12;j++){
            if(12%j)continue;
            for(int k=j;C[k][j]>i && k<=50;k++){
                if(dp[i]>dp[i-C[k][j]]+k*(12/j)){
                    dp[i]=dp[i-C[k][j]]+k*(12/j);
                    dir[i].clear();
                    dir[i]=dir[i-C[k][j]];
                    dir[i].push_back({j,k});
                }
            }
        }
    }// dp 转移
    for(pair<int,int> i:dir[n])work(i.first,i.second);// 维护方案
    for(int i=1;i<=n;i++){
        for(int j=1;j<=12;j++)cout<<ans[i][j]<<' ';
        cout<<'\n';
    }// 输出
	return 0;
}
```

完结撒花！
