好题！

## 分析

考虑最后的序列会是什么样的。

一定是很多块，每一块是原序列的一个连续区间合并的。

于是考虑当前左端点可以在取到那些右端点的情况下合成大小为 1 的块。

## 解决

于是类似一个倍增。定义 $f_{i,j}$ 代表以 $i$ 为右端点，合成了 $j$ 的右端点，转移是这样的 $f_{i,j}=f_{f_{i,j-1}+1,j-1}$，因为必需是连续一段。

最多合成 $\log n$ 次，因为两两合一，每次数量变少一半。

## 答案

于是我们知道了以 $i$ 开头的块可以到哪里，于是，定义 $dp_i$ 代表当前合成到了第 $i$ 个时，最少多少个块。

转移是考虑那些点可以走到 $i$，对所有情况取最小值即可，注意块的大小可以为 1。

## 代码

注意 $f_{i,j}$ 不要用 map 存，常数太大。

```c++
#include<bits/stdc++.h>
using namespace std;
const int N=1e6+10;
const int inf=1e9+10;
vector<int> g[N];
int f[N][40];
int a[N],n,dp[N];
int read(){
    int w=0;char ch=getchar();
    while(!isdigit(ch))ch=getchar();
    while(isdigit(ch)){
        w=(w<<1)+(w<<3)+ch-'0';
        ch=getchar();
    }
    return w;
}
signed main(){
    n=read();
    for(int i=1;i<=n;i++){
        a[i]=read();
        f[i][0]=i;
    }
    g[n+1].push_back(n);
    for(int i=n-1;i>=1;i--){
        // int j=a[i]+1;
        g[i+1].push_back(i);
        for(int j=a[i]+1;;j++){
            int las=f[i][j-1-a[i]]+1;
            if(j<=a[las]||j-1-a[las]>=30)break;
            if(!f[las][j-1-a[las]])break;
            f[i][j-a[i]]=f[las][j-1-a[las]];
            g[f[i][j-a[i]]+1].push_back(i);
        }
    }
    for(int i=1;i<=n+1;i++){
        dp[i]=inf;
    }
    dp[1]=0;
    for(int i=2;i<=n+1;i++){
        for(auto v:g[i])dp[i]=min(dp[i],dp[v]+1);
    }
    cout<<dp[n+1];
}
```
