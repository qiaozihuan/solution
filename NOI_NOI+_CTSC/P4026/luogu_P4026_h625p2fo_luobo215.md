### 题目

[P4026](https://www.luogu.com.cn/problem/P4026)

读完这道题我人都被绕进去了，研究了好长时间才找到思路 qwq，研究懂了之后发现还可以。

### 思路

转化问题：与其让三个人还来还去，不如考虑把三个人所有的钱先放在一起，再让 A 拿走 A 应得的，B 拿走 B 应得的，剩下的的钱保证就是 C 应得的，此时交换次数变成了拿放次数和的一半。

> 例子：A 从桌子上放一张，B 拿起，相当于 A 交给 B。

再考虑 A 应得的由哪几部分组成：

记 $sum_a$ 为 A 所原有的钱数，$now_a$ 为 A 现有的钱数。A 现有的应该是原先的减去欠别人的加上别人欠他的。所以：

A:
$$
now_a = sum_a - x_1 + x_3
$$

B:

$$
now_b = sum_b - x_2 + x_1
$$

C:

$$
now_c = sum_c - x_3 + x_2
$$

现在问题就变成了：一共有一些钱，A 要 $now_a$，B 要 $now_b$，C 取走剩下的，求最少拿取次数。

这是不是就像背包了呢 qwq。

定义 $dp[i][x][y]$ 为前 $i$ 种货币，$a$ 取走 $x$，$b$ 取走 $y$ 的最小拿取次数。

转移方程就显然了：

$$
dp[i][x][y] =
\min(dp[i - 1][x - p \times v[i]][y - q \times v[i]]) + C
$$

其中，$C = |p - a_i| + |q - b_i| + |p + q - a_i - b_i|$。

边界条件：

$$
0 \leq p \leq s_i, 0 \leq q \leq s_i - p
$$

$s_i$ 表示第 $i$ 种钱总张数。

边界 $dp[0][0][0] = 0$。

结果 $dp[6][now_a][now_b]$（别忘除 2）。

实测吸氧能过（逃）。

### code

```cpp
#include<bits/stdc++.h>
using namespace std;
using ll = long long;
using ull = unsigned long long;
using db = double;
using ldb = long double;
using pii = pair<int,int>;
#define CI const int
#define mp make_pair
CI maxn=1005;
CI inf=1e9;
int dp[7][maxn][maxn];
int v[10]={0,100,50,20,10,5,1};
int suma,sumb,sumc,ab,bc,ca;
int a[10],b[10],c[10],s[10];
int main()
{
    ios::sync_with_stdio(false);
    cin.tie(nullptr);
    cin>>ab>>bc>>ca;
    for(int i=1;i<=6;i++)cin>>a[i],suma+=a[i]*v[i];
    for(int i=1;i<=6;i++)cin>>b[i],sumb+=b[i]*v[i];
    for(int i=1;i<=6;i++)cin>>c[i],sumc+=c[i]*v[i];
    for(int i=1;i<=6;i++)s[i]=a[i]+b[i]+c[i];
    suma+=ca-ab,sumb+=ab-bc,sumc+=bc-ca;
    memset(dp,0x3f,sizeof(dp));
    dp[0][0][0]=0;
    for(int i=1;i<=6;i++)
        for(int x=suma;x>=0;x--)
            for(int y=sumb;y>=0;y--)
            {
                for(int p=0;p<=s[i];p++)
                if(x-p*v[i]>=0)
                for(int q=0;q<=s[i]-p;q++)
                if(y-q*v[i]>=0)
                {
                    dp[i][x][y]=min(dp[i][x][y],dp[i-1][x-p*v[i]][y-q*v[i]]+abs(p-a[i])+abs(q-b[i])+abs(p+q-a[i]-b[i]));
                }
            }
    if(dp[6][suma][sumb]==0x3f3f3f3f)cout<<"impossible";
    else cout<<dp[6][suma][sumb]/2;
    return 0;
}

```

当然可以滚动数组。

但是有一篇题解的滚动数组是错误的[证明](https://www.luogu.com.cn/discuss/500103)，感谢 qwq。

滚动数组

```cpp
#include<bits/stdc++.h>
using namespace std;
using ll = long long;
using ull = unsigned long long;
using db = double;
using ldb = long double;
using pii = pair<int, int>;
#define CI const int
#define mp make_pair
CI maxn=1005;
CI inf=1e9;
int dp[2][maxn][maxn];
int v[10]={0,100,50,20,10,5,1};
int suma,sumb,sumc,ab,bc,ca;
int a[10],b[10],c[10],s[10];
int pre=1,now=0;
int main()
{
    ios::sync_with_stdio(false);
    cin.tie(nullptr);
    cin>>ab>>bc>>ca;
    for(int i=1;i<=6;i++)cin>>a[i],suma+=a[i]*v[i];
    for(int i=1;i<=6;i++)cin>>b[i],sumb+=b[i]*v[i];
    for(int i=1;i<=6;i++)cin>>c[i],sumc+=c[i]*v[i];
    for(int i=1;i<=6;i++)s[i]=a[i]+b[i]+c[i];
    suma+=ca-ab,sumb+=ab-bc,sumc+=bc-ca;
    memset(dp,0x3f,sizeof(dp));
    dp[0][0][0]=0;
    for(int i=1;i<=6;i++)
    {
        swap(now,pre);
        memset(dp[now],0x3f,sizeof(dp[now]));
        for(int x=suma;x>=0;x--)
            for(int y=sumb;y>=0;y--)
            {
                for(int p=0;p<=s[i];p++)
                if(x-p*v[i]>=0)
                for(int q=0;q<=s[i]-p;q++)
                if(y-q*v[i]>=0)
                {
                    dp[now][x][y]=min(dp[now][x][y],dp[pre][x-p*v[i]][y-q*v[i]]+abs(p-a[i])+abs(q-b[i])+abs(p+q-a[i]-b[i]));
                }
            }
    }
    if(dp[now][suma][sumb]==0x3f3f3f3f)cout<<"impossible";
    else cout<<dp[now][suma][sumb]/2;
    return 0;
}
```

第一篇题解（审核大大求过）。

> I'm so vegetable QAQ。
