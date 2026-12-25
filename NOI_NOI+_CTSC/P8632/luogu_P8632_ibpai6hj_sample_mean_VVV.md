## 前言
这道题其实跟**锯木厂选址**很像（题目链接[锯木厂选址](https://www.luogu.com.cn/problem/P4360)）没做可以先去做一下。

## 通用想法：
和其他斜率 dp 的经典例题一样，这道题也有较为固定的思路：
1. 首先还是设定 dp 状态，由于有三个选址（第四个已经固定）所以可以给 dp 状态增加一维：设 $dp[i][j]$ 为选第 $i$ 户家庭为第 $j$ 个集会举办地时前 $j$ 个家庭的总开销和。
2. 接下来思考如何转移状态，可以发现 $dp[i][j]$ 的状态可以从 $dp[1][j-1]$ 到  $dp[i][j-1]$ 的状态进行转移，（**注意这里四个举办地可以在同一个地方！**）所以可以写出转移方程：

$$
dp[i][j]=\min_{1 \le k \le i} dp[k][j-1]+\sum_{f=j+1}^i(d[i]-d[f])*p[f]
$$ 

3. 然后我们可以用前缀和优化为：

$$
dp[i][j]=\min_{1 \le k \le i} dp[k][j-1]+d[i]*\sum_{f=j+1}^i p[f]-\sum_{f=j+1}^i d[f]*p[f]
$$ 

4. 注意这里我们可以看到我们把 $d[i]$ 放在了其自身所在的式子的前面，因为它并不会变化，是个常量，我们可以在输入数据时就把它求出来。

5. 接下来可以通过前缀和将两个求和公式转化，（~~至少我看着并不舒服~~）我们设：

$$ 
P[i]=\sum_{j=1}^i p[j]
$$ 
$$ 
C[i]=\sum_{j=1}^i d[j]*p[j]
$$ 

6. 把 $\min$ 去掉后将式子转化为一个让人舒适的样子：

$$ 
dp[i][j]=dp[k][j-1]+d[i]*(P[i]-P[k])-C[i]+C[k]=S[k][j-1]
$$ 

7. 最后我们使出代数法，设 $k_2>k_1$ 且  $S[k_2][j-1] \le S[k_1][j-1]$，那么：

$$ 
dp[k_2][j-1]+d[i]*(P[i]-P[k_2])-C[i]+C[k_2] \le dp[k_1][j-1]+d[i]*(P[i]-P[k_1])-C[i]+C[k_1]
$$ 

8. 去掉公共项后，我们再将还有与 $i$ 有关的式子移到符号一边，剩下的移到另一边：

$$
dp[k_2][j-1]+C[k_2]-dp[k_1][j-1]-C[k_1] \le d[i](P[k_2]-P[k_1])
$$ 

9. 再将 $(P[k_2]-P[k_1])$ 除到左边，我们就可以发现我们 $k_1 k_2$ 的斜率式：

$$
\frac{dp[k_2][j-1]+C[k_2]-dp[k_1][j-1]-C[k_1]}{P[k_2]-P[k_1]}\le d[i]
$$ 

10. 所以当 $k_2$ 与 $k_1$ 的该式的值小于等于 $d[i]$ 时，我们可以说 $k_2$ 比 $k_1$ 更优。（前提是 $k_2>k_1$）

## 题干分析
好像很久才是分析题干，但在草稿纸上上述步骤很快就可以求出。接下来我们可以意识到：
- 我们发现需要求三个集会地，且斜率式与 x 满足单调性，可以用单调队列维护。

- 由于三个集会地位置也单调不减，我们可以先求出来每个家庭作为第一个集会地的开销和。

- 我们发现这是维护下凸包，所以队列是单调递增的

我的思路可能有些独特，（~~奇葩~~）只求到第三个集会点的开销和，这时统计从该点到公路终点这段以公路终点为集会地的开销和。（但这样就会发现第二遍和第三遍步骤有区别，再加上本来写循环就只求这两遍，所以直接分开来写了）

直接看代码吧（码风丑，骂轻点）

```
//Just Sayori
#include <bits/stdc++.h>
using namespace std;
#define ll long long
inline ll read()//快读。
{
    ll x = 0, f = 1;
    char ch = getchar();
    while (ch < '0' || ch > '9') {
        if (ch == '-') f = -1;
        ch = getchar();
    }
    while (ch >= '0' && ch <= '9') {
        x = (x << 3) + (x << 1) + ch - 48;
        ch = getchar();
    }
    return x * f;
}
ll n, L, t;
ll dp[100005][4], d[100005], p[100005], c[100005];//十年OI一场空，___________。
int q[50005];//手写单调队列。
inline ll y(int n)
{
    return dp[n][t - 1] + c[n];//记住是 t-1。
}
inline ll x(int n)
{
    return p[n];
}
inline long double get_num(int a, int b)//保障精度用 double。
{
    return (long double)(y(b) - y(a)) / (x(b) - x(a));
}
int main()
{
    n = read(), L = read();
    ll ans = 0x3f3f3f3f3f3f3f3f;//记得初始化
    for (int i = 1; i <= n; i++)
    {
        d[i] = read(), p[i] = read();
        dp[i][1] = dp[i - 1][1] + p[i - 1] * (d[i] - d[i - 1]);//求前缀和。
        c[i] = c[i - 1] + d[i] * p[i];
        p[i] += p[i - 1];//这个时候再加，不然上几行会出事。
    }
    int l = 1, r = 1;//清空队列。
    q[1] = 0;//重点。
    t = 2;
    for (int i = 1; i <= n; i++)
    {
        while (l < r && get_num(q[r - 1], q[r]) >= get_num(q[r - 1], i)) r--;//重点：由于可以都选同一个点所以先加入队列再求值。
        q[++r] = i;
        while (l < r && get_num(q[l], q[l + 1]) <= d[i]) l++;//先去尾后删头，不然会 WA 三个点。
        int j = q[l];
        dp[i][t] = dp[j][t - 1] + d[i] * (p[i] - p[j]) - c[i] + c[j];
    }
    l = 1, r = 1;
    q[1] = 0;
    t = 3;
    for (int i = 1; i <= n; i++)
    {
        while (l < r && get_num(q[r - 1], q[r]) >= get_num(q[r - 1], i)) r--;
        q[++r] = i;
        while (l < r && get_num(q[l], q[l + 1]) <= d[i]) l++;
        int j = q[l];
        dp[i][t] = dp[j][t - 1] + d[i] * (p[i] - p[j]) + c[j] + L * (p[n] - p[i]) - c[n];//这里要包括公路末尾的值。
        ans = min(ans, dp[i][t]);//求最小值。
    }
    cout << ans;//朴实无华的输出。
    return 0;
}

```
**感谢您的观看！**
