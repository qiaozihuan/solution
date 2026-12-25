### 题意：
给定一个长度为 $n$ 的序列 $a$，你可以修改其中的值，耗费代价为 $C$，假设你修改了 $p$ 次，需要求 $\sum_{i=1}^{n-1}{a_i\oplus a_{i+1}}+a_1+a_n$ 的最小值。

### 题目分析：
首先我们不难发现若修改了一段区间内的值那么它们一定是全部相等的，且等于这段区间的前一个值。那么我们可以动态规划，进行分段。由于需要加上开头和结尾我们可以在序列 $a$ 后面加上一个 $0$。我们设 $dp_i$ 表示修改完前 $i$ 个的最小代价，我们可以得到转移方程为：
$$dp_i\leftarrow \min_{j=1}^{i-1}{dp_j+(i-j-1)\times C+(a_i\oplus a_j)}$$
我们发现这个转移是 $O(n^2)$ 的，我们考虑如何优化，我们发现这个 $a$ 的值域是很小的，只有 $2^{18}$，我们注意到 $2^9=512$，且 $512\times 10^5$ 是可以接受的。我们可以将将异或操作分解成高位和低位，从值域上转移，设 $high_i$ 为 $a_i$ 高 $9$ 位，$low_i$ 为 $a_i$ 低 $9$ 位，可以化简：
$$dp_i\leftarrow (i-1)\times C+\min_{i=1}^{j-1}{dp_j-j\times C+(high_i\oplus high_j)\times 2^9+(low_i\oplus low_j)}$$
因为它取的是一段前缀我们可以在边 dp 时，边求出这个前缀最小值，我们用 $g_{i,j}$ 表示当前前缀为 $i$ 后缀为 $j$ 的最小代价，提前算出所有的后缀，求 $dp_i$ 时，固定 $a_i$ 的后缀，枚举前缀计算答案，即可做到 $O(Tn\sqrt V)$。
### 代码：
```cpp
#include<bits/stdc++.h>
using namespace std;
#define ll long long
const int N=5e5+10,M=(1<<9)+10;
const ll INF=1e18;
inline ll read(){
    ll w=0,f=1;
    char ch=getchar();
    while(ch<'0' || '9'<ch){
        if(ch=='-') f=-1;
        ch=getchar();
    }
    while('0'<=ch && ch<='9'){
        w=(w<<3)+(w<<1)+(ch^48);
        ch=getchar();
    }
    return w*f;
}
inline void write(ll x){
    if(x<0){
        putchar('-');
        x=-x;
    }
    if(x>=10) write(x/10);
    putchar(x%10+'0');
}
int c,T,n,C;
ll a[N],dp[N],g[M][M];
signed main(){
    cin.tie(0);cout.tie(0);
    // freopen("xor.in","r",stdin);
    // freopen("xor.out","w",stdout);
    c=read();T=read();
    while(T--){
        n=read();C=read();
        for(int i=1;i<=n;i++) a[i]=read();
        a[++n]=0;
        for(int i=1;i<=n;i++) dp[i]=INF;
        dp[0]=0;
        for(int i=0;i<(1<<9);i++){
            for(int j=0;j<(1<<9);j++) g[i][j]=INF;
        }
        for(int i=0;i<(1<<9);i++) g[0][i]=i;
        for(int i=1;i<=n;i++){
            for(int j=0;j<(1<<9);j++) dp[i]=min(dp[i],(ll)(i-1)*C+g[j][a[i]&((1<<9)-1)]+((j<<9)^(a[i]>>9<<9)));
            for(int j=0;j<(1<<9);j++) g[a[i]>>9][j]=min(g[a[i]>>9][j],dp[i]-(ll)i*C+(j^(a[i]&((1<<9)-1))));
        }
        write(dp[n]);putchar('\n');
    }
    return 0;
}
```
