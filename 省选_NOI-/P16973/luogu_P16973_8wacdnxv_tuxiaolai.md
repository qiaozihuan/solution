题意比较好理解，我就不过多赘述了。

首先我们考虑正难则反，合并通常比分割更简单，那么问题就转化成了将数列合并尽量多次。不难发现连续的相同数是可以直接合并的，毕竟拆开并没有意义，我们直接将它们缩成一个点。  
接下来考虑几个数可以合并成一段的条件：
- 一段中的数一定是连续的（离散化后），不然中间缺失的数无法插入进来。
- 一段中除了左右两端，中间的数必须是完整的，及相同的合并后这个数只在此处出现过一次，不然其他位置的这个数无法插入进来。
- 每种数最多只能作为一段的最左端和左右端各一次，但单独一个数一段的不计入。同样是为了防止无法插入。
这几个条件都是比较好理解的，读者可以自己细品一下。

到此位置，我开始了漫长的思考，我最开始的想法是用二分图最大匹配或是网络流卡过去，然而想不到合适的建图方法，如果有大佬有正确的建图方法可以分享一下，即使时间复杂度无法通过。

我们用一种简单的建图方式，如果一个数等于它右边数减一，那么将它们连一条边。  
这样我们的建的图满足以下几种优美的特性：  
- 整幅图是由若干条链组成。
- 每条链在序列中的下标是连续的一段。
- 每条链中点所对应的值是连续的一段。
代入前面说的合并条件，就是要选出最多的边，使得每个点的总度数 $\le 1$，每种颜色的总出度和入度分别 $\le 1$，同时为了解决整个数列只有一个的数可以防止一段的中间，我们将这一块拆开来分别向两边连边，这样就可以完美符合要求。

让我们来尝试做一组样例理解一下：  
```in
12
1 2 2 3 3 1 2 3 4 1 2 3
```
将它连续段合并并做一些拆分后：
```in
1 2 3 1 2 3 4 4 1 2 3
```
建图，这里我们将链按照数字一层层排好，更容易理解：
```
1===2---3
1---2---3===4
			4
1---2===3
```
我们显然可以选择图中 `===` 的边来符合要求。这就意味着我们最多可以合并 3 次。  
再用相同合并后（还没有将单个的拆开时）的个数 10 减一（即所有除了连续相同段以外都分开）再减去最多合并次数 3 就是最终的答案 6。

这样的图很显然是要 DP 了。

我们定义 $dp_i$ 表示必须选择 $i-1$ 向 $i$ 的连边时最大的合并次数，当然只考虑 $i$ 以前的情况。  
不难发现能否选择 $i$ 就取决于有没有选择 $i-1$，但是我们要如何确定不选择 $i-1$ 时的最大值呢？不难想到我们只要维护前面的 $dp$ 最大值 $fi$ 和次大值 $se$ 即可。若 $dp_{i-1} = fi$，则 $dp_i = se + 1$；否则 $dp_i=fi + 1$。由于不能从同一层转移（否则会导致每层的中入度 $> 1$），因此 $fi$ 和 $se$ 要在一层结束后更新。

最后奉上丑陋的代码：
```cpp
// ^_~ Accepted  
// All-Kill Automaton   RP++  
// [AC] WA CE RE TLE MLE...  
  
#include <bits/stdc++.h>  
using namespace std;  
using ll = long long;  
  
const int N = 1e6 + 10;  
  
int n;  
int h[N];  
  
int lsh[N], len;  
  
int cnt[N];  
  
int v[N << 1], siz;  
  
vector<int> y[N];  
  
int dp[N];  
  
int main() {  
    ios_base::sync_with_stdio(false);  
    cin.tie(nullptr);  
    cout.tie(nullptr);  
  
    cin >> n;  
    for (int i = 1; i <= n; i++) {  
        cin >> h[i];  
        lsh[i] = h[i];  
    }  
  
    sort(lsh + 1, lsh + 1 + n);  
    len = unique(lsh + 1, lsh + 1 + n) - lsh - 1;  
  
    int yyy = n - 1;  
  
    for (int i = 1; i <= n; i++) {  
        h[i] = lower_bound(lsh + 1, lsh + 1 + len, h[i]) - lsh;  
        cnt[h[i]]++;  
    }  
  
    int cnt1 = 0;  
  
    for (int i = 1; i <= n; i++) {  
        if (!siz || v[siz] != h[i]) {  
            if (cnt1 == cnt[v[siz]]) {  
                int tmp = v[siz];  
                v[++siz] = tmp;  
            }  
            v[++siz] = h[i];  
            cnt1 = 1;  
        } else {  
            yyy--;  
            cnt1++;  
        }  
    }  
  
    for (int i = 1; i <= siz; i++) {  
        y[v[i]].push_back(i);  
    }  
  
    int fi = 0, se = 0;  
  
    for (int i = 2; i <= len; i++) {  
        int yfi = 0, yse = 0;  
        for (int u: y[i]) {  
            if (v[u] != v[u - 1] + 1) {  
                continue;  
            }  
            if (dp[u - 1] == fi) {  
                dp[u] = se + 1;  
            } else {  
                dp[u] = fi + 1;  
            }  
            if (dp[u] >= yfi) {  
                yse = yfi;  
                yfi = dp[u];  
            } else {  
                yse = max(yse, dp[u]);  
            }  
        }  
        if (yse >= fi) {  
            fi = yfi, se = yse;  
        } else if (yfi >= fi) {  
            se = max(fi, yse);  
            fi = yfi;  
        } else {  
            se = max(se, yfi);  
        }  
    }  
  
    cout << yyy - fi << endl;  
  
    return 0;  
}
```
事实上，建图完全只是为了方便理解，让这个 DP 的过程变得可视化，能过感受到转移的过程，在代码中并无实际体现。
