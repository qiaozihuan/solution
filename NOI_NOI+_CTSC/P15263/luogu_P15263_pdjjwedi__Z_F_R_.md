把牛的匹配看成一条弦。

我们有：最优方案中，不存在不交的两条弦。否则我们可以调整为交叉的两条弦。

::::info[证明]
反证法，我们实际上关心的是：弦对应的劣弧长的最小值。不妨设两段弧长为 $a, b$，其中 $a \le b$，不妨在 $a$ 两边分别再画两条长为 $a$ 的圆弧，那么 $b$ 一定要在两段圆弧的交内部（因为我们假设调整后两条弦对应的劣弧长小于 $a$），而 $2a < c$，所以 $3a < c + b$，于是 $b < a$，矛盾。

![](https://cdn.luogu.com.cn/upload/image_hosting/t9uqvje8.png)
::::

不妨枚举最小距离 $d$，根据结论我们要给优弧和内弧内部的点匹配，而一个点能匹配的点是一个区间，且该区间左右端点都是单调的，所以贪心就可以了。

复杂度 $O(n^3)$ 但是常数极小，可以通过。
```cpp
#include <bits/stdc++.h>
#define ll long long
using namespace std;
inline ll Read() {
    int sig = 1; ll num = 0; char c = getchar();
    while(!isdigit(c)) { if(c == '-') sig = -1; c = getchar(); }
    while(isdigit(c)) num = (num << 3) + (num << 1) + (c ^ 48), c = getchar();
    return num * sig;
}
void Write(ll x) {
    if(x < 0) putchar('-'), x = -x;
    if(x > 9) Write(x / 10);
    putchar((x % 10) ^ 48);
}
const int N = 1005;
int n, c, l[N], ans[N];
inline int Dis(int x, int y) { return y < x ? l[y] + c - l[x] : l[y] - l[x]; }
int main() {
    int i, j, k; n = Read(), c = Read();
    for(i = 1; i <= n; i++) l[i] = Read();
    for(i = 1; i < n; i++) for(j = i + 1; j <= n; j++) if(l[j] - l[i] <= c / 2) {
        int cnt = 1, x = i + 1, d = l[j] - l[i];
        for(k = j % n + 1; k != i; k = k % n + 1) {
            while(x < j && Dis(x, k) > c - d) x++;
            if(x == j) break;
            if(Dis(x, k) >= d) cnt++, x++;
        }
        ans[cnt] = max(ans[cnt], d);
    } 
    else {
        int cnt = 1, x = j % n + 1, d = c - (l[j] - l[i]);
        for(k = i + 1; k < j; k++) {
            while(x != i && Dis(x, k) > c - d) x = x % n + 1;
            if(x == i) break;
            if(Dis(x, k) >= d) cnt++, x = x % n + 1;
        }
        ans[cnt] = max(ans[cnt], d);
    }
    for(i = n / 2 - 1; i; i--) ans[i] = max(ans[i], ans[i + 1]);
    for(i = 1; i <= n / 2; i++) Write(ans[i]), putchar(' ');
}
```
