模拟赛 T2，好多人场上打了 $80$ 分的暴力，于是又垫底了。

回到本题，首先考虑把所有的 $i$ 归位，我们来分析一下一次操作可以给我们带来什么。

举个例子，假设原序列是 `1 2 3 4 5 6 7`，我们对它进行一次操作可以得到 `2 4 6 1 3 5 7`，我们发现这个操作可以对于一个任意的 $i$，都可以把它位移最多 $\frac{n} {2}$ 位，于是 $O(n\log{n})$ 做法直接出来了。

但是 $O(n\log{n})$ 的做法还是不优，我们考虑人类智慧：对逆排列进行排序，然后倒序输出操作序列。这样通过奇怪的数学推导可以证明期望大致是 $2n$ 的。

可恶心出题人并没有就此停手，就连上面的做法也被数据创飞了。我们继续发扬人类智慧，考虑对原序列进行一些随机扰动（就是随便对一个区间操作），因为出题人也不知道自己的数据经过随机扰动之后会怎么样，所以完全可以认为这是随机的，可以达到期望。

说句题外话，把这种人类智慧题放在考试之中就是惨无人性，尽考些犄角旮瘩的东西，生怕有人做出来了。。。

```cpp
#include <bits/stdc++.h>
#define int long long
using namespace std;
constexpr int N = 3005;
int n, a[N], b[N], t[N];
signed main() {
    // mt19937_64 rnd(time(0));
    mt19937 rnd(chrono::steady_clock::now().time_since_epoch().count());
    ios::sync_with_stdio(0);
    cin.tie(0);
    cout.tie(0);
	// freopen("thousand.in", "r", stdin);
	// freopen("thousand.out", "w", stdout);
	int T = 1;
    // cin >> T;
    while (T--) {
        int n;
        cin >> n;
        if (n == 1) {
            cout << 0;
            return 0;
        }
        for (int i = 1; i <= n; i++) {
            cin >> a[i];
        }
        // return 0;
        for (int i = 1; i <= n; i++) {
            t[a[i]] = i;
        }
        for (int i = 1; i <= n; i++) {
            swap(t[i], a[i]);
            b[i] = a[i];
        }
        for (int i = 1; i <= n; i++) {
            a[i] = b[i];
        }
        for (int i = 1; i <= n; i++) {
            t[a[i]] = i;
        }
        // return 0;
        vector<pair<int, int> > ans;
        int qwq = 10;
        while (qwq--) {
            int l = rnd() % (n - 1) + 1, r = rnd() % (n - l) + 1 + l;
            // cout << l << ' ' << r << '\n';
            // return 0;
            ans.push_back({l, r});
            int mid = (l + r - 1) >> 1, cnt = 0;
            for (int i = l, j = mid + 1; cnt < r - l + 1;) {
                if (cnt & 1) {
                    b[cnt] = a[i++];
                    cnt++;
                } else {
                    b[cnt] = a[j++];
                    cnt++;
                }
            }
            for (int i = l; i <= r; i++) {
                a[i] = b[i - l];
            }
            for (int i = 1; i <= n; i++) {
                t[a[i]] = i;
            }
        }
        // return 0;
        for (int i = n; i >= 1; i--) {
            if (t[i] != i) {
                int l = t[i], r = i;
                while (l * 2 < r) {
                    ans.push_back({1, l * 2});
                    int mid = l, cnt = 0;
                    for (int i = 1, j = mid + 1; cnt < r;) {
                        if (cnt % 2 == 1) {
                            b[cnt] = a[i++];
                            cnt++;
                        } else {
                            b[cnt] = a[j++];
                            cnt++;
                        }
                    }
                    for (int i = 1; i <= l * 2; i++) {
                        a[i] = b[i - 1];
                    }
                    for(int i = 1; i <= n; i++) {
                        t[a[i]] = i;
                    }
                    l *= 2;
                }
                l = 2 * l - r + 1;
                ans.push_back({l, r});
                int mid = (l + r - 1) >> 1, cnt = 0;
                for (int i = l, j = mid + 1; cnt < r - l + 1;) {
                    if (cnt & 1) {
                        b[cnt] = a[i++];
                        cnt++;
                    } else {
                        b[cnt] = a[j++];
                        cnt++;
                    }
                }
                for (int i = l; i <= r; i++) {
                    a[i] = b[i - l];
                }
                for (int i = 1; i <= n; i++) {
                    t[a[i]] = i;
                }
            }
        }
        cout << ans.size() << '\n';
        reverse(ans.begin(), ans.end());
        for (pair<int, int> i : ans) {
            cout << i.first << ' ' << i.second << '\n';
        }
    }
    return 0;
}
```
