## 题目描述

每个城市有个数字，从 $i$ 只能去 $i^2+1 \bmod N$。从任意城市出发，把经过的数字连成无限小数，找最大的那个，输出前 $N$ 位。

## 思路

这图每个点只有一条出路，所以最优起点肯定在环上，因为树上那段前缀反而可能拖后腿。但就算只看环，环也可能很大，照样比不过来。

所以可以用是倍增，我们慢慢比较整个无限串：

先看长度最短的：每个起点的排名就是它自己的数字。

然后长度翻倍用前半排名和后半排名这个二元组来比较，排个序就能得到新排名。

继续翻倍知道结束。

每轮都重新排名，排名越高说明这个起点的串越大。最后谁排名最高，谁就是最优起点，从它开始走 $N$ 步输出完事。

## 代码

```cpp
#include <bits/stdc++.h>
using namespace std;

const int N = 150000 + 5;
const int L = 20;

int n;
string s;
int jp[L][N], rk[L][N], tp[N];

void sol(int cs) {
    cin >> n >> s;
    for (int i = 0; i < n; i++) {
        rk[0][i] = s[i] - '0';
        jp[0][i] = (1LL * i * i + 1) % n;
    }
    for (int k = 1; k < L; k++) {
        vector<pair<pair<int,int>, int>> v(n);
        for (int i = 0; i < n; i++) {
            int m = jp[k-1][i];
            v[i] = {{rk[k-1][i], rk[k-1][m]}, i};
        }
        sort(v.begin(), v.end());
        int id = 0;
        for (int i = 0; i < n; i++) {
            if (i > 0 && v[i].first != v[i-1].first) id++;
            rk[k][v[i].second] = id;
        }
        for (int i = 0; i < n; i++) {
            jp[k][i] = jp[k-1][jp[k-1][i]];
        }
    }
    int b = 0;
    for (int i = 1; i < n; i++) {
        if (rk[L-1][i] > rk[L-1][b]) b = i;
    }
    cout << "Case #" << cs << ": ";
    int c = b;
    for (int i = 0; i < n; i++) {
        cout << s[c];
        c = jp[0][c];
    }
    cout << "\n";
}

int main() {
    ios::sync_with_stdio(false);
    cin.tie(nullptr);
    int t;
    cin >> t;
    for (int i = 1; i <= t; i++) sol(i);
    return 0;
}
```
