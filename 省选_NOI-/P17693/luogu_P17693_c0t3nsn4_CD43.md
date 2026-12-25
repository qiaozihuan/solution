DP 好题。

------------

[P17693 砕月](https://www.luogu.com.cn/problem/P17693)

## 题目分析

读题，感觉非常变态，有不同的填入顺序，对应不同的结果，让人不知道怎么做。

首先，我们关心结果数，所以 DP 必然围绕结果总数展开。

我们尝试钦定一些东西来化简，一个自然的想法是从大到小决策。我们发现我们没法确定哪里是空的，就非常完蛋。

然后我们会注意到一个有用的东西，即如果钦定大的数 $v$，钦定位置 $i$，如果 $i \ne x_v$，那么位置 $1 - i$ 之间是要放满后这个大的数才会起作用。

于是想到从前往后放。

我们一步一步考虑。

首先，位置 $1$ 一定只能被 $x_v = 1$ 的选，于是我们可以确定前方的最大值。

考虑我们关心什么，事实上，我们只关心放到哪了和前方的最大值，因为二者决定一个数是否能被放。不难发现，我们可以用数学语言严谨证明这是对的，考虑足够的。

于是我们定义 $f_{i,j}$，其中 $i$ 表示处理到第 $i$ 位了，$j$ 表示目前前面的最大值。$cnt$ 表示有多少个可以被选的数字。

不难发现有两种转移，一种是前面的最大数字比当前小的，这种直接把他们的值累加起来即可，还有一种是保持最大值不变的，这个直接乘上剩余的可选数字数更新一位即可。

于是我们获得两个式子：
$$ cnt = \sum _{k = 1} ^{j - 1} [y_k \le j \text{ or } x_k \le i]$$
$$f_{i , j} = \sum _{k = (x_j \le i \text{ ? }1\text{ : }y_j)} ^{j - 1} f_{i - 1 , k} + (cnt - (i - 2)) \cdot f_{i - 1 , j}$$

不难发现，$cnt$ 可以用堆快速维护，递推式子第一项可以用前缀和快速维护。

于是这道题就结束了，我们获得了一个 $\text{O}(n ^ 2 \log n)$ 的做法，由于题目保证的性质，第二个 $$\log$$ 实际上跑的时候可以当做一个极小的常数。

## 代码
```
#include<bits/stdc++.h>
#define int long long
#define endl '\n'
using namespace std;
const long long inf = 1e18;
const long long mod = 998244353;
const long long N = 5e3 + 5;
int n , m;
int f[N][N];
int x[N] , y[N];
int s[N];
priority_queue<int , vector<int> , greater<int> >q;
signed main()
{
    ios::sync_with_stdio(0);
    cin.tie(0) , cout.tie(0);
    int ___;
    cin >> ___;
    while(___--)
    {
        cin >> n;
        for(int i = 1 ; i <= n ; i++)cin >> x[i] , x[i] == 1 ? f[1][i] = 1 : f[1][i] = 0;
        for(int j = 1 ; j <= n ; j++)cin >> y[j];
        int cnt = 0;
        for(int i = 2 ; i <= n ; i++)
        {
            while(!q.empty())q.pop();
            cnt = 0;
            for(int j = 1 ; j <= n ; j++)
            {
                f[i][j] = 0;
                while(!q.empty() && q.top() <= j)cnt++ , q.pop();
                cnt %= mod;
                f[i][j] = max((s[j - 1] - s[min(((x[j] <= i) ? 1 : y[j]) - 1 , j - 1)] + mod) % mod , 0ll) + (cnt - (i - 2)) * f[i - 1][j];
				if(x[j] > i && y[j] >= j)f[i][j] = 0;
                s[j] = (s[j - 1] + f[i - 1][j]) % mod;
                f[i][j] %= mod;
                if(x[j] <= i)++cnt;
                else if(y[j] <= j + 1)++cnt;
                else q.push(y[j]);
            }
        }
        int ans = 0;
        cout << f[n][n] << endl;
    }
    return 0;
}

```
