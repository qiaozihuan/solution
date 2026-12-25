# 题解：P16415 【MX-X28-T4】「FAOI-R12」落花雨

怎么会有这么难的蓝题啊。

## 性质

1. 单次操作是删除两个相邻的数，然后再在**原位置**插入一个数。所以一个合法的序列的每个**字符**都对应着原序列的一个**区间**，区间之间按顺序依次“首尾相接”。
2. 对于任意一个长度大于等于 $4$ 的区间都存在一种操作方案使得这个区间变成 $0$ 或 $1$。证明是简单的。

## 思路

考虑 dp。

这是又一道合法序列计数题，而一个合法序列可以通过 dp 判断出来，所以这题可以理解成 DP of DP。

### 内层 dp

我们称一个字符串是合法的，当且仅当它可以由原字符串 $s$ 进行若干次操作得到。

假设我们已知一个字符串 $t$ ，现在我们如何快速判断它是否合法。

首先我们可以写出一个 `check(s,c)` 函数表示一个字符串 $s$ 可不可以操作成一个字符 $c$。结合性质 $2$，$\vert s \vert \le 3$ 时可以打表，否者直接返回 `true`。所以调用一次是 $O(1)$ 的。

通过性质 $1$，我们其实可以发现这是一个划分 dp。

一个朴素的实现是：$f_{i,j}$ 表示 $s$ 的前 $i$ 个字符可否操作成 $t$ 的前 $j$ 个字符。

转移则是：

$$f_{i,j} = \bigvee_{k=1}^{i-1} \bigl( f_{k,j-1} \land \operatorname{check}(s[k+1,i],t_j) \bigr)$$

但是很明显，我们并没有利用好性质 $2$。相信你也一定想到了可以优化，但是我们声称可以优化到 $O(1)$ 时间单次转移和只用 $3$ 个变量的额外空间。

也就是说 dp“退化”成了贪心。

以一次转移为例。已知字符串 $s$ 和当前 dp 到的字符 $c$。还有 $3$ 个变量 $i,j,k$。其中 $i$ 是 `int`，$j,k$ 是 `bool`。

具体来说，我们考虑用 $i$ 来表示**最小**的一个 $i$ 使得 $s[1,i]$ 可以操作成当前字符串。而 $j$ 表示 $s[1,i+1]$ 能否操作成当前字符串，$k$ 则表示 $s[1,i+2]$ 能否操作成当前字符串。

:::warning{open}
这里与题解区其他题解对于 $j$ 和 $k$ 的理解看似不同，但实质意义与转移方程是相同的，笔者认为这样理解更简单一点。具体原因详见下文 $j',k'$ 的转移方程。
:::

转移则是枚举 $c$ 对应的区间的终点和起点利用 `check()` 判断是否可行，$i+1$ 肯定能作为起点肯定可以，若 $j = \mathrm{true}$ 则 $i+2$ 也能作为起点，若 $k = \mathrm{true}$ 则 $i+3$ 也能作为起点。若前几种都不存在区间长度小于等于 $3$ 的区间，那么区间就是 $[i+1,i+4]$，这个一定可以。

:::success[全局正确性证明]

假设有一个字符 $t$ 是合法的，即它存在一组匹配如下图。

![](https://cdn.luogu.com.cn/upload/image_hosting/hgqx3g31.png)

我们考察最后一个字符匹配时的情况。

第一种情况是最小匹配与其“距离”大于等于 $3$。

![](https://cdn.luogu.com.cn/upload/image_hosting/wcc6vhix.png)

那么这样一定是成立的，因为最后一段长度大于等于 $4$。最后答案统计的时候记上就行。

第二种情况是这样“距离”小于 $3$ 的。

![](https://cdn.luogu.com.cn/upload/image_hosting/jsepd41u.png)

或者是下图。

![](https://cdn.luogu.com.cn/upload/image_hosting/kdcex72m.png)

因为存在图 1 的匹配方法，所以这两幅图的 $j$ 和 $k$ 分别都是 $\mathrm{true}$。会从 $i+2$ 和 $i+3$ 枚举对应的区间起点。也就能枚举到图 1 的匹配。
:::

而关键点来了，你确定了最小的区间终点。那么 $j'$ 和 $k'$ 呢？

这里其实是要枚举所有区间终点都取到最小值的情况，算出对应的 $j'$ 和 $k'$，然后逻辑或起来。

从贪心地角度来看，这样一定是最优的。从定义的角度来看，这样才能满足上文的定义。至于其它题解的定义为什么也可以是因为 $i,j,k$ 三个条件无法限制一个具体的字符串，所以肯定存在一种方案是把 $i+1$ 和 $i+2$ 划分进最后一个区间。

最后说一下我们为什么要优化到空间这么小，只有 $3$ 个变量呢？这是因为内层 dp 可以看做一个自动机，要作为外层 dp 的状态枚举，空间一大，枚举的就多，外层 dp 的时间复杂度就炸了。

### 外层 dp

这很显然了。

$dp_{i,j,k}$ 表示有多少个字符串的内层 dp 状态为 $(i,j,k)$。

转移的话，枚举字符串下一个是 $0$ 还是 $1$，再按照内层 dp 转移就行。

答案就是：

$$\sum_{i,j,k} dp_{i,j,k} \times \bigl( (i = n) \lor (i \le n-3) \lor (i = n-1 \land j) \lor (i = n-2 \land k) \bigr)$$

初始条件是：

$$dp_{0,0,0} = 1$$

然后就做完了，打表部分可以查看其它题解或者是我的代码。

## AC code

```cpp
#include<bits/stdc++.h>
using namespace std;
#define int long long
const int mod = 998244353;
int t,n,dp[200005][2][2];
string s;
unordered_map<string,bool> change[2];
bool check(int st,int ed,int t)
{
    if(st > n || ed > n) return false;
    int len = ed - st + 1;
    if(len <= 0) return false;
    if(len >= 4) return true;
    else return !change[t][s.substr(st-1,len)];
}
bool ok(int i,int j,int k)
{
    if(!i) return false;
    if(i <= n-3) return true;
    if(i == n-2 && k) return true;
    if(i == n-1 && j) return true;
    if(i == n) return true;
    return false;
}
signed main()
{
    change[0]["1"] = change[0]["00"] = change[0]["010"] = true;
    change[1]["0"] = change[1]["01"] = change[1]["10"] = change[1]["11"] = change[1]["000"] = change[1]["101"] = change[1]["111"] = true;
    cin >> t;
    while(t--)
    {
        cin >> n;
        cin >> s;
        int ans = 0;
        for(int i = 0; i <= n; i++)
        {
            for(int j = 0; j <= 1; j++)
            {
                for(int k = 0; k <= 1; k++)
                {
                    dp[i][j][k] = 0;
                }
            }
        }
        dp[0][0][0] = 1;
        for(int i = 0; i <= n; i++)
        {
            for(int j = 0; j <= 1; j++)
            {
                for(int k = 0; k <= 1; k++)
                {
//                    cout << i << " " << j << " " << k << ":" << dp[i][j][k] << endl;
                    for(int t = 0; t <= 1; t++)
                    {
                        int ed = i+1,st = i+1;
                        bool flag = false;
                        for(ed = i+1; ed <= min(n,i+4); ed++)
                        {
                            if(check(i+1,ed,t))
                            {
                                st = i+1;
                                flag = true;
                                break;
                            }
                            if(j && check(i+2,ed,t))
                            {
                                st = i+2;
                                flag = true;
                                break;
                            }
                            if(k && check(i+3,ed,t))
                            {
                                st = i+3;
                                flag = true;
                                break;
                            }
                        }
                        if(!flag) continue;
                        int tj = (check(i+1,ed+1,t) || (j && check(i+2,ed+1,t)) || (k && check(i+3,ed+1,t)));
                        int tk = (check(i+1,ed+2,t) || (j && check(i+2,ed+2,t)) || (k && check(i+3,ed+2,t)));
                        dp[ed][tj][tk] += dp[i][j][k];
                        dp[ed][tj][tk] %= mod;
                    }
                    if(ok(i,j,k))
                    {
                        ans = (ans + dp[i][j][k]) % mod;
                    }
                }
            }
        }
        cout << ans << endl;
    }
    return 0;
}
```
