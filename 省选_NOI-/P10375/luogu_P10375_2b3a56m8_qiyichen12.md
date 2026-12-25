# 分析
第一眼看到此题就知道是 dp 题，考虑建立 dp 数组。因为求种类数，自然设 $dp_i$ 为 $i$ 个糖果的可吃种类。

仔细分析会发现，$dp_{i+1}$ 不仅与 $dp_i$ 有关还和前面序列的状况有关。~毕竟蓝题的 dp 怎么可能只有一维呢。~

手“吃”几次会发现只要前方有一段“可吃序列” $[1,r]$ 则第 $i+1$ 位只要与第 $r+1$ 相同便可使序列“可吃”。

所以考虑增加一维，用 $dp_{i,j}$ 中的 $j$ 表示有几种分段可以使 $[1,r]$ “可吃”。同时因为还要考虑“不可吃”的情况，所以改用 $dtp_{i,j}$ 和 $dfp_{i,j}$ 分别描述“可吃”与“不可吃”种数。

转移代码：

```cpp
dfp[i+1][j] += dfp[i][j]*(m-j);
dtp[i+1][j] += dfp[i][j]*j；
dtp[i+1][j] += dtp[i][j]*j；
dfp[i+1][j+1] += dtp[i][j]*(m-j)；
```
因为一个长度的糖果序列永“不可吃”，所以初始 $dfp_{1,1} = m$ 。最终答案即为 $∑dtp_{n,i}$。

# AC Code

```cpp
#include<bits/stdc++.h>
using namespace std;
#define For(l,r,i) for(int i = l;i <= r;i++)
long long dtp[3007][3007],dfp[3007][3007];
const int mod = 1e9+7;
int main()
{
    int n,m;
    long long sum = 0;
    cin >> n >> m;
    dfp[1][1] = m;
    For(1,n-1,i) //到n-1即可，因为处理的是 i+1
    {
        For(1,i,j)
        {
            dfp[i+1][j] += dfp[i][j]*(m-j),dfp[i+1][j] %= mod;
			dtp[i+1][j] += dfp[i][j]*j,dtp[i+1][j] %= mod;
            dtp[i+1][j] += dtp[i][j]*j,dtp[i+1][j] %= mod;
            dfp[i+1][j+1] += dtp[i][j]*(m-j),dfp[i+1][j+1] %= mod;
        }
    }
    For(1,n,i) sum += dtp[n][i],sum %= mod;
    cout << int(sum % mod);
}
```
