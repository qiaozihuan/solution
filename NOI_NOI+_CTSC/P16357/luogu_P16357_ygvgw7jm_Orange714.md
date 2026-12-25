构造好题！（激昂地拍手

### $n$ 为偶数

这种情况下，中心位置的坐标是小数（且小数部分为 $0.5$），若一个颜色的出现次数为奇数，那么在最后计算出现的平均位置时，坐标和为整数，除以一个奇数怎么都算不出来小数部分为 $0.5$。所以得到结论：$n$ 为偶数时仅当**所有出现颜色的出现次数都为偶数**才有解。直接对着中心回文地构造即可。

### $n$ 为奇数

这个是难点。

首先考虑一个颜色出现次数为 $1$ 时，其出现位置就是其平均位置，所以只能将其放在中心位置才能使之平衡。若出现不止一个出现次数为 $1$ 的颜色时，显然无解。

对于出现次数为偶数的颜色，直接拉到两边对称地构造即可，简单。

对于出现次数为奇数而不止一次的颜色，我们将考虑将其中 $3$ 个拉出来构造一个平衡，剩下的偶数个直接和之前一样拉到最两边对称地构造处理即可。

另外，如果没有出现颜色的出现次数为 $1$，那直接随便找一个出现次数为奇数的颜色拆成 `1 + 偶数`就好了。

现在问题转换为给定 $m$ 个颜色，每个颜色出现 $3$ 次，围绕中心构造平衡。

后面的构造手玩一下之后就比较自然但是纯人类智慧了。

![](https://cdn.luogu.com.cn/upload/image_hosting/tj8z5r0q.png)

把左右平均分成三块，每块长度设为 $len$。我们做这件事的动机是我们显然需要将这 $m$ 个颜色一半左一右二，一半左二右一地去构造。

考虑 $len$ 的奇偶性，由于 $n$ 是奇数，那么整个序列中出现次数为奇数的颜色应当有奇数个。但是其中有一个被我们抓去放到中间位置了，所以还剩 $len$ 为偶数个。

我们称呼 $L_i$ 为在中心位置左边，距离中心位置距离为 $i$ 的位置，$R_i$ 同理。

对于 $i\in[1, len]\cup\mathbb Z$，左一右二的平衡位置：

- $R_{i}$ 和 $R_{len + i}$ 和 $L_{len + 2i}$。

这时候右边的靠近中心的两块都用完了，左边的第二三块隔一个用了一个。

剩下的用来构造左二右一，那就很好想了：

- $L_{len + 2i - 1}$ 和 $L_{len - i + 1}$ 和 $R_{2len + i}$。

然后就做完了。

代码还是很好写的。

```cpp
#include <iostream>
#include <vector>

using namespace std;

constexpr int N = 2e5 + 5;
int n, k, col[N], tong[N];
struct Work {
    int col, sum;
} w[N]; int cnt;
int L[N], R[N], len;

vector <int> deal, output;
inline void solve1 () {
    for (int i = 1; i <= cnt; ++ i) {
        if (w[i].sum % 2 == 1) return cout << "NO\n", void();
    }
    output.clear();
    for (int i = 1; i <= cnt; ++ i) {
        for (int j = 1; j <= w[i].sum / 2; ++ j) output.push_back(w[i].col);
    }
    cout << "YES\n";
    for (int i = 0; i < output.size(); ++ i)
        cout << output[i] << ' ';
    for (int i = output.size() - 1; i >= 0; -- i)
        cout << output[i] << ' ';
    cout << '\n';
}
inline void solve2 () {
    deal.clear(), output.clear();
    int one = -1;
    for (int i = 1; i <= cnt; ++ i) {
        if (w[i].sum == 1) {
            if (~one) return cout << "NO\n", void();
            one = w[i].col;
            w[i].sum --;
        }
    }
    for (int i = 1; i <= cnt; ++ i) {
        if (!w[i].sum) continue;
        if (w[i].sum % 2 == 1) {
            if (!~one) {
                one = w[i].col;
                w[i].sum --;
                for (int j = 1; j <= w[i].sum / 2; ++ j)
                    output.push_back(w[i].col);
            } else {
                deal.push_back(w[i].col);
                w[i].sum -= 3;
                for (int j = 1; j <= w[i].sum / 2; ++ j)
                    output.push_back(w[i].col);
            }
        } else {
            for (int j = 1; j <= w[i].sum / 2; ++ j)
                output.push_back(w[i].col);
        }
    }
    len = deal.size() / 2;
    int cur = -1;
    for (int i = 1; i <= len; ++ i) {
        R[i] = R[len + i] = L[len + 2 * i] = deal[++ cur];
        L[len + 2 * i - 1] = L[len - i + 1] = R[2 * len + i] = deal[++ cur];
    }
    cout << "YES\n";
    for (int i = 0; i < output.size(); ++ i)
        cout << output[i] << ' ';
    for (int i = 3 * len; i; -- i)
        cout << L[i] << ' ';
    cout << one << ' ';
    for (int i = 1; i <= len * 3; ++ i)
        cout << R[i] << ' ';
    for (int i = output.size() - 1; i >= 0; -- i)
        cout << output[i] << ' ';
    cout << '\n';
}

inline void solve () {
    cin >> n >> k;
    for (int i = 1; i <= k; ++ i) tong[i] = 0;
    for (int i = 1; i <= n; ++ i) cin >> col[i], tong[col[i]] ++;
    cnt = 0;
    for (int i = 1; i <= k; ++ i) if (tong[i]) w[++ cnt] = (Work){i, tong[i]};
    if (n % 2 == 0) solve1();
    else solve2();
}

int main () {
    int T; cin >> T;
    while (T --) solve();
    return 0;
}
```
