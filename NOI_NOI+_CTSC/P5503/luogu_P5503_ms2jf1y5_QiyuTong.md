本题是离线的，所以我们可以使用 SMAWK 算法。

SMAWK 处理决策单调性最值问题思路是这样的：

- 先把决策点数量压到 $\le$ 状态数。因为每个状态最多对应一个决策点，所以一定是可以这么做的。
- 然后，把所有编号为偶数的状态拿出来，和过滤完成的决策点一起递归计算。得到偶数行的答案。
- 最后，奇数行的答案一定夹在两个偶数行答案之间，而偶数行的答案是单调的（决策单调性），因此我们只需要维护一个指针即可，复杂度 $O(n)$。

由于每次只递归一半，每一层都只和当前层大小相关，因此复杂度是线性的，由级数求和可证。

然后可以发现最难的是第一步，这里采用的是栈的写法。

首先发现我们只需要结果包含所有有效决策点，且个数 $\le$ 状态数即可，不需要双向包含。栈的写法就是这种放缩的思路。

维护一个决策点栈。拿到一个新决策点，看它和栈顶在第栈大小个状态上谁更优（$1-$based）。

如果新点更优，就弹栈。弹到新点更劣，若栈大小 $<$ 状态数，则将新点压栈，否则它在最后一个状态都无法战胜先前决策，直接丢弃即可。

容易发现个数是有保证的，考虑弹栈的正确性。

因为我们当前维护了栈，每个决策点最少也要承包 $1$ 个状态，那么栈顶最早开始管理第栈大小及之后的状态。

我们拿这个点去比，如果这个点上栈顶都更弱，那它一定就没有价值了，可以被新点直接平替。

码量细节也不多。就 90 行，和二分队列体量相等。

不足之处就是常数略大，在 $10^5$ 的数据上发挥不出威力，但是 $5\times10^5$ 就卡到 2026.7.18 最优解同数据一半。

```cpp
#include<bits/stdc++.h>
using namespace std;
using ll = long long;
constexpr int N = 1e5 + 5;
constexpr ll INF = 1e16;
int n, h[N], ans1[N], ans2[N];
inline long double calc(int i, int j) { // 第 i 行第 j 列
    return (j <= i) ? (h[j] + sqrt(i - j)) : -INF;
}
inline bool better(int i, int j, int pos) { // 在位置 pos，决策点 i 是否比 j 优
    const int r1 = calc(pos, i), r2 = calc(pos, j);
    return r1 >= r2;
}
inline int row(int i, int interval) {
    return i << interval;
}
void process(int* ans, vector<int> decisions, int interval = 0) {
    // 实际可以不需要这个数组，但是写起来方便
    vector<int> rows;
    for (int i = 0; row(i, interval) < n; ++i) {
        rows.emplace_back(row(i, interval));
    }
    // 过滤无用决策点，压缩个数
    vector<int> effectives;
    for (int i = 0; i < decisions.size(); ++i) {
        bool flag = true;
        const int now = decisions[i];
        while (!effectives.empty() && flag) {
            const int back = decisions[effectives.back()];
            if (better(now, back, rows[effectives.size() - 1])) { // 注意这里下标是 0-based 所以要 -1
                flag = true;
                effectives.pop_back();
            }
            else {
                flag = false;
            }
        }
        effectives.emplace_back(i);
        while (effectives.size() > rows.size()) effectives.pop_back();
    }
    
    // 我们之前存的是编号，转换成行号
    for (int i = 0; i < effectives.size(); ++i) effectives[i] = decisions[effectives[i]];

    // 如果只剩一行了，那么经过过滤决策点也必然只剩 1 个
    if (rows.size() == 1) {
    	ans[rows[0]] = effectives[0];
    	return;
    }

    // 递归 
    process(ans, effectives, interval + 1);

    // 插值奇数状态
    int k = 0; // 这个是指针
	for (int i = 1; i < rows.size(); i += 2) {
		while (effectives[k] < ans[rows[i - 1]]) ++k;
		ans[rows[i]] = effectives[k]; 
		for (; k < effectives.size() && (i + 1 >= rows.size() || effectives[k] < ans[rows[i + 1]]); ++k) { // 在 ans[rows[i-1]] 和 ans[rows[i+1]] 之间选
    		if (calc(rows[i], effectives[k]) > calc(rows[i], ans[rows[i]])) {
    			ans[rows[i]] = effectives[k];
			}
		}
		if (calc(rows[i], effectives[k]) > calc(rows[i], ans[rows[i]])) { // 因为决策不是严格单调，所以我们拆一个循环出来，最后不 ++k
			ans[rows[i]] = effectives[k];
		}
	}
}
void SMAWK(int* ans) {
    // SMAWK 算法
    vector<int> decisions;
    for (int i = 0; i < n; ++i) {
        decisions.emplace_back(i); // 初始决策点是 1 ~ n
    }
    process(ans, decisions);
}
int main() {
    cin >> n;
    for (int i = 0; i < n; ++i) {
        cin >> h[i];
    }
    SMAWK(ans1);
    reverse(h, h + n); // 反转再做一遍（因为本题有绝对值）
    SMAWK(ans2);
    reverse(h, h + n);
    reverse(ans2, ans2 + n);
    for (int i = 0; i < n; ++i) ans2[i] = n - 1 - ans2[i]; // ans2 的坐标是反转过的，先转换
    for (int i = 0; i < n; ++i) {
        const double other = max(calc(i, ans1[i]), (long double)sqrt(abs(ans2[i] - i)) + h[ans2[i]]);
        cout << max(int(ceil(other - h[i])), 0) << '\n';
    }
    return 0;
}
```
