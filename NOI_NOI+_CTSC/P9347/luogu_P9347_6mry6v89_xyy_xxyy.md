题解：P9347 似曾相识燕归来

联考 T2，场上想到正解了，但是鉴于出题人优质的大样例导致挂了，十分愤怒，遂写题解。

考虑到后面的分讨的困难程度，我们可以先把 $n \le 3$ 都讨出来，在此不多赘述。

**以下内容保证 $n \geq 4$，用 $a_i$ 来表示题目中的 $p_i$，$t_i$ 为 $i$ 在第几个位置出现。**

首先 $a_n=1$ 肯定是没有解的，因为无论怎么操作 $1$ 永远在最后面，这个可以判掉。

之后不难想到如果 $a_1=1$，对于每一个后面的 $i$，都可以进行 $(1,i,j)$ 操作来把 $j$ 放在位置 $i$ 实现归位，因此我们考虑尽量的用少的次数来将 $1$ 归位。

对于存在 $t_1<i\le n$ 使得 $a_i<a_1$ 的情况，也就是 $1$ 后面有一个数小于 $a_i$，直接进行 $(1,t_1,i)$ 操作就可以把 $1$ 换到最前面，这样次数最多有把 $1$ 归位的 $1$ 次加上后面归位的 $n-2$ 次，总共只有 $n-1$ 次，符合条件。

那不存在怎么办呢？这里又要开始分讨了😵，别急喵，先考虑 $a_1 \geq 3$ 的情况。$2$ 一定在 $1$ 的左边（不然就变成上面的情况了），既然后面没有可以操作的，那就可以把 $2$ 移过去。考虑操作 $1,t_2,n$，这样就可以把 $2$ 移到最右边了，成功转换成上面的情况，最多 $1+1+n-2=n$ 次。

接下来就是 $a_1=2$ 的情况，感觉这个有点不好做，可以对于一些特殊的位置分讨找到一些规律。

先考虑比较特殊的 $a_2=1$，如果存在 $3\le i<n$ 使 $a_i>a_{i+1}$，就做 $(1,2,i),(1,2,i),(1,i,i+1)$。这三步的效果其实只是把位置 $1,2$ 上的 $2,1$ 对调，其余位置原封不动。可以自己手摸一下，之后 $a_1=1,a_2=2$。总操作次数就是 $3+n-3$ 最多 $n$ 次。

那如果找不到呢？找不到的排列的后面一定是单调递增的，按 $3$ 到 $n$ 依次排列，这个你会发现可以通过暴力或者手摸可以再只动前 $4$ 个数和 $5$ 次操作来实现，具体操作是 $(1,2,3),(1,2,3),(1,2,4),(1,3,4),(1,2,4)$，这样就可以得到答案了，但是在 $n=4,L=4$ 且排列为 $2,1,3,4$ 时是无解的，需要判掉。

接下来就是 $a_2 \neq 1$ 的情况了，若 $a_2=n$，两步就能归位：先 $(1,2,t_1)$，因为 $a_1=2>a_{t_1}=1$，交换的是位置 $1,2$，于是 $n$ 到位置 $1$、$2$ 到位置 $2$；再 $(1,t_1,n)$，此时 $a_1=n>a_n$（$a_n\ne1$ 且 $n$ 不在末尾），交换位置 $1,t_1$，$1$ 归位。若 $t_n>2$，则 $a_2\ne n$，第一步 $(1,2,t_1)$ 后位置 $1$ 上不是 $n$，第二步就凑不出 $a_1=n>a_n$ 的条件，所以先用 $(1,2,t_n)$ 把 $n$ 换到位置 $2$，把局面变成和上面一样，再走那两步。

因为代码是考试完后改的，所以可能会和思路稍有出入，不过问题不大。为了方便大家调试，我叫大肥鱼写了一个 [spj](https://www.luogu.com.cn/paste/kl24w4rj) 和 [数据生成器](https://www.luogu.com.cn/paste/gx4ky6qp)，有需要可以自取。

```cpp
#include <bits/stdc++.h>
#define int long long
using namespace std;
const int N = 1e6 + 5;
struct node {
    int x, y, z;
};
int a[N], t[N];
void xiugai(int x, int y) {
    swap(t[a[x]], t[a[y]]);
    swap(a[x], a[y]);
}
signed main() {
    ios::sync_with_stdio(0);
    cin.tie(0);
    cout.tie(0);
    // freopen("koron.in", "r", stdin);
    // freopen("koron.out", "w", stdout);
    int T = 1;
    cin >> T;
    while (T--) {
        vector<node> ans;
        int n, k;
        cin >> n >> k;
        for (int i = 1; i <= n; i++) {
            cin >> a[i];
            t[a[i]] = i;
        }
        if (n == 1) {
            cout << "0\n";
            continue;
        }
        if (n == 2) {
            if (a[1] == 1) {
                cout << "0\n";
                continue;
            }
            cout << "-1\n";
            continue;
        }
        if (n == 3) {
            if (a[1] == 1 && a[2] == 2 && a[3] == 3) {
                cout << "0\n";
                continue;
            }
            if (a[1] == 1 && a[2] == 3 && a[3] == 2) {
                cout << "1\n1 2 3\n";
                continue;
            }
            if (a[1] == 3 && a[2] == 1 && a[3] == 2) {
                cout << "2\n1 2 3\n1 2 3\n";
                continue;
            }
            cout << "-1\n";
            continue;
        }
        if (n == 4 && k == 4 && a[1] == 2 && a[2] == 1 && a[3] == 3 && a[4] == 4) {
            cout << "-1\n";
            continue;
        }
        if (a[n] == 1) {
            cout << "-1\n";
            continue;
        }
        if (a[1] == 2) {
            if (a[2] == 1) {
                int kkk = -1;
                for (int i = 3; i < n; i++) {
                    if (a[i] > a[i + 1]) {
                        kkk = i;
                        break;
                    }
                }
                // cout << kkk << '\n';
                // return 0;
                if (kkk != -1) {
                    ans.push_back({1, 2, kkk});
                    xiugai(2, kkk);
                    // return 0;
                    ans.push_back({1, 2, kkk});
                    xiugai(1, 2);
                    // return 0;
                    ans.push_back({1, kkk, kkk + 1});
                    xiugai(1, kkk);
                } else {
                    ans.push_back({1, 2, 3});
                    xiugai(2, 3); 
                    // return 0;
                    ans.push_back({1, 2, 3});
                    xiugai(1, 2);
                    // return 0;
                    ans.push_back({1, 2, 4});
                    xiugai(2, 4);
                    ans.push_back({1, 3, 4});
                    xiugai(1, 3);
                    // return 0;
                    ans.push_back({1, 2, 4});
                    xiugai(2, 4);
                }
                // return 0;
                // for (int i = 1; i <= n; i++) {
                //     cout << a[i] << ' ';
                // }
                // return 0;
            } else if (t[n] == 2) {
                ans.push_back({1, 2, t[1]});
                xiugai(1, 2);
                ans.push_back({1, t[1], n});
                xiugai(1, t[1]);
            } else {
                ans.push_back({1, 2, t[n]});
                xiugai(2, t[n]);
                ans.push_back({1, 2, t[1]});
                xiugai(1, 2);
                ans.push_back({1, t[1], n});
                xiugai(1, t[1]);
            }
        }
        // for (int i = 1; i <= n; i++) {
        //     cout << a[i] << ' ';
        // }
        // cout << '\n';
        // cout << "????????\n";
        if (a[1] >= 3) {
            // cout << "????????\n";
            int minx = LONG_LONG_MAX;
            for (int i = t[1] + 1; i <= n; i++) {
                minx = min(minx, a[i]);
            }
            if (minx > a[1]) {
                ans.push_back({1, t[2], t[minx]});
                xiugai(t[2], t[minx]);
                // for (int i = 1; i <= n; i++) {
                //     cout << a[i] << ' ';
                // }
                // cout << '\n';
                ans.push_back({1, t[1], t[2]});
                xiugai(1, t[1]);
            } else {
                // for (int i = 1; i <= n; i++) {
                //     cout << a[i] << ' ';
                // }
                // cout << '\n';
                ans.push_back({1, t[1], t[minx]});
                xiugai(1, t[1]);
            }
        }
        for (int i = 2; i <= n; i++) {
            if (a[i] != i) {
                ans.push_back({1, i, t[i]});
                a[t[i]] = a[i];
                t[a[i]] = t[i];
                a[i] = i;
                t[i] = i;
            }
        }
        // return 0;
        // for (int i = 1; i <= n; i++) {
        //     cout << a[i] << ' ';
        // }
        // cout << '\n';
        // for (int i = 1; i <= n; i++) {
        //     cout << t[i] << ' ';
        // }
        // cout << '\n';
        cout << ans.size() << '\n';
        // return 0;
        for (node i : ans) {
            cout << i.x << ' ' << i.y << ' ' << i.z << '\n';
            // return 0;
        }
    }
    return 0;
}
/*
2 3 4 1 5 6 7
2 3 4 5 1 6 7
2 3 5 4 1 6 7
2 3 5 4 6 1 7

*/
```
