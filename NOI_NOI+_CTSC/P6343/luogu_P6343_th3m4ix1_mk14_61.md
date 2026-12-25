模拟赛 T1 放紫，哈哈我又破防了。

## 思路

添加不好做，考虑将添加转化为删除。

可以将问题转换为给定点对 $(n, m)$，每次可以进行四种操作中的一种：

1. $n \gets n - 2m$
2. $n \gets n - \frac{m}{2}$
3. $m \gets m - 2n$
4. $m \gets m - \frac{n}{2}$

要求 $n, m$ 任意时刻非负且为整数，求将 $m = 0$ 或 $n = 0$ 的最小操作次数。

转换的正确性显然。

可以令任意时刻满足 $n \le m$，此时操作 $1$ 一定不合法。

手模后发现贪心不了，于是考虑记搜，每次暴力枚举使用哪个操作。

当然，时间复杂度是假飞的，考虑 `2 100000000` 这组数据，时间复杂度肯定爆炸。

考虑列出每个操作合法的充要条件。

1. 不合法
2. $2 \mid m,n \ge \frac{m}{2}$
3. $2n \le m$
4. $2 \mid n$

此时我们惊喜的发现，在 $m > 4n$ 时，操作后仍然满足只有操作 $3,4$ 是合法的，与操作 $2$ 无关。而且它们对于答案的更新是简单的：

- 令 $t$ 为满足 $m - 2 \times n \times t > 2 \times n$ 的最小值
- 若 $2 \nmid n$，此时仅有操作 $3$ 合法，对于答案的贡献是 $(t, t)$。
- 否则可以使用 $4$ 次操作 $4$ 来代替一次操作 $3$，对答案的贡献是 $(t, 4t)$。

这题就结束了，本质上是记搜套一个剪枝。

时间复杂度：学长说在 $\mathcal{O}(n)$ 左右（具体记不清了），但题解区是 $\mathcal{O}(\min(n, m)^{0.8})$，我不到啊，不会算。

## code

```c++
#include <bits/stdc++.h>
#define pii pair<int, int>
#define st first
#define nd second
using namespace std;
const int INF = 2e9;
int n, m;
struct hash{
    inline int operator()(pair<int,int>x)const{
        return x.first * 200000000 + x.second;
    }
};

unordered_map<pii, pii, hash> mp;//模拟赛的n是2e8级别，这里用了unordered_map卡常
pii dfs(int n, int m) {
    if (n > m)
        swap(n, m);//约定n <= m
    if (n < 0)
        return {INF, -INF};
    if (n == 0)
        return {0, 0};
    if (mp[{n, m}].st)
        return mp[{n, m}];
    if (n==1 && m==2)
        return {1, 1};
    
    if (m > 4 * n) {//剪枝
        int t = m / (2 * n);
        while (m - 2 * n * t <= 2 * n)//找到最小满足条件的 t
            t --;
        pii res = dfs(n, m - 2 * n * t);
        res.st += t;
        if (n % 2 == 0)
            res.nd += 4 * t;
        else
            res.nd += t;
        return mp[{n, m}] = res;
    }
    pii res1 = {INF, -INF}, res2 = {INF, -INF}, res3 = {INF, -INF};
    if (n % 2 == 0 && m >= (n / 2))
        res1 = dfs(n, m - (n / 2));//操作4
    if (m % 2 == 0 && n >= (m / 2))
        res3 = dfs(n - (m / 2), m);//操作2
    res2 = dfs(n, m - (n * 2));//操作3
    int mn = min({res1.st, res2.st, res3.st});
    int mx = max({res1.nd, res2.nd, res3.nd});
    return mp[{n, m}] = {mn + 1, mx + 1};
}
int main() {
	ios::sync_with_stdio(0);
	cin.tie(0);
    cin >> n >> m;
    pii ans = dfs(n, m);
    cout << ans.st << ' ' << ans.nd;
    return 0;
}
//模拟赛放4道紫破防了
```
