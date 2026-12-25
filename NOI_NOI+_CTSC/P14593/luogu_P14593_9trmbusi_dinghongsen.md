### [题目传送门](https://www.luogu.com.cn/problem/P14593)

~~场切的水贪心~~

### 解题思路

考虑贪心，主要是排序要动点脑筋。

如果有两场比赛，难度和隐藏分分别是 $a_{1},b_{1},a_{2},b_{2}$，因为只能打比当前能力值小的比赛，且能力值会被重置，那么肯定是先打二者中难度和隐藏分最大值最小的一场来打，这样后面可能打的比赛数可能会更多，即选择 $\max(a_{i}, b_{i})$ 更小的一场；如果其值相等，那么先打难度小的比赛（不然能力提升了就打不了了），以确保比赛数最多。

### Code
```cpp
# include <bits/stdc++.h>
using namespace std;
const int N = 1e6 + 10;
struct node {
    long long a, b;
};
node s[N];
bool cmp(node x, node y) {
    if (max(x.a, x.b) == max(y.a, y.b)) {
        return x.a < y.a;
    }
    return max(x.a, x.b) < max(y.a, y.b);
}
int main() {
    int n;
    scanf("%d", &n);
    for (int i = 0; i < n; i++) {
        scanf("%lld%lld", &s[i].a, &s[i].b);
    }
    sort(s, s + n, cmp);
    long long x = 0;
    int cnt = 0;
    for (int i = 0; i < n; i++) {
        if (x > s[i].a) {
            continue;
        }
        x = max(x, s[i].b);
        cnt++;
    }
    printf("%d", cnt);
    return 0;
}
```
