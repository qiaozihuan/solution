首先考虑 $d = m$ 怎么做。此时，我们不需要考虑 $d$ 的限制。

不妨设 $dp_{i, j}$ 表示前 $i$ 次抽卡中连抽 $j$ 次的最大欧气值之和。

则可以得到转移方程：$dp_{i, j} = \max(dp_{i - 1, j} + a_i, dp_{i - c, j - 1} + a_{i - c + 1})$。

输出方案的话，可以额外记录每个状态从谁转移来，然后倒序遍历即可。

这样的时间复杂度是 $\mathcal{O}(sn)$。

---

考虑一般情况。

我们令 $dp_{i, j}$ 表示抽了前 $i$ 个卡，连抽了 $j$ 次，的最大欧气值之和。

则可以得到转移方程：$dp_{i, j} = \max(\{dp_{k, j - 1} + a_{k + 1} + s_i - s_{k + c}\})$。

其中，$k \in [\max(0, i - c - d), i - c]$，$s$ 是前缀和数组。

这样可以直接做，时间复杂度是立方级别的。

---

考虑优化。

观察 $k$ 的范围，容易发现随着 $i$ 的增大，其决策区间左右端点都是递增的。

因此，使用单调队列维护即可。

具体地，把 $s_i$ 拿出来，剩下的只跟 $k$ 有关，单调队列维护即可。

参考代码：

```cpp
#include<bits/stdc++.h>
#define int long long
using namespace std;
inline int read(){
    int x = 0, f = 1;
    char ch = getchar();
    while(!isdigit(ch)){
        if(ch == '-') f = -1;
        ch = getchar();
    }
    while(isdigit(ch)){
        x = (x << 1) + (x << 3) + (ch ^ 48);
        ch = getchar();
    }
    return x * f;
}
inline void write(int x){
    if(x < 0) putchar('-'), x = -x;
    if(x > 9) write(x / 10);
    putchar(x % 10 + '0');
    return;
}
int n, m, c, d, a[200005], s[200005], dp[200005][45], pre[200005][45];
inline int calc(int num, int pre){
    return dp[pre][num - 1] + a[pre + 1] - s[pre + c];
}
signed main(){
    n = read(), m = read(), c = read(), d = read();
    int N = c * n + m;
    for(int i = 1; i <= N; i++) s[i] = s[i - 1] + (a[i] = read());
    memset(dp, 0xcf, sizeof(dp));
    for(int i = 1; i <= d; i++) dp[i][0] = s[i];
    for(int j = 1; j <= n; j++){
        // for(int i = j * c; i <= N; i++){
        //     for(int k = max(0ll, i - c - d); k <= i - c; k++){
        //         if(dp[k][j - 1] + a[k + 1] + s[i] - s[k + c] > dp[i][j]){
        //             dp[i][j] = dp[k][j - 1] + a[k + 1] + s[i] - s[k + c];
        //             pre[i][j] = k;
        //         }
        //     }
        // }
        deque<int> q;
        for(int k = max(0ll, j * c - c - d); k <= j * c - c; k++){
            while(!q.empty() && calc(j, q.back()) <= calc(j, k)) q.pop_back();
            q.push_back(k);
        }
        for(int i = j * c; i <= N; i++){
            while(!q.empty() && q.front() < max(0ll, i - c - d)) q.pop_front();
            dp[i][j] = calc(j, q.front()) + s[i], pre[i][j] = q.front();
            int k = i + 1 - c;
            while(!q.empty() && calc(j, q.back()) <= calc(j, k)) q.pop_back();
            q.push_back(k);
        }
    }
    write(dp[N][n]), putchar('\n');
    int card = N;   
    vector<int> v;
    for(int i = n; i >= 1; i--) v.push_back(card = pre[card][i]);
    reverse(v.begin(), v.end());
    for(auto p : v) write(p + 1), putchar(' ');
    return 0;
}
```
