什么叫 $O(n \log n)$ 但 $n = 500$。

为了方便，定义溶液的配比为液体 A 的体积 $a$ 比上液体 B 的体积 $b$，并把这样的溶液称为 $(a, b)$。

考虑一种配比的溶液能被配出来的充分条件是，它在给出溶液配比中最大的和最小的配比之间，但是这是不够的，比如考虑 $(2, 6), (6, 2)$ 不能被 $(1, 3), (4, 4), (3, 1)$ 配制出来。

我们进一步发现，对于给定配比，我们一定有一个能配制出的溶液总体积的上界，比如 $(1, 3), (4, 4), (3, 1)$，$\frac{1}{3}$ 这个配比就最多能配出体积为 $4$ 的溶液。

假设当前需配制的溶液**配比是最小的**，考虑如何找到这个上界，发现取到上界时一定是贪心从小往大选，直到达到配比为止。

于是我们考虑从小往大这样配制，每次先按当前配比把到达体积上界的溶液配出来，再取出我们需要的溶液就可以了。

但是这样做会有浮点误差，考虑一个比较等效的定义是，我们依次检查 $(c_1, d_1), (c_1 + c_2, d_1 + d_2), \dots, (\sum_{i = 1}^m c_i, \sum_{i = 1}^m d_i)$，看是否能配制出来。首先不满足这个条件一定不合法，然后我们容易归纳证明一定能配制出来，于是双指针检查就可以了，瓶颈在于排序。

```cpp
#include <bits/stdc++.h>
#define ll __int128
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
const int N = 505;
int n, m;
struct tNode {
    ll x, y;
    tNode() : x(0), y(0) {}
    friend bool operator <(tNode x, tNode y) { return x.x * y.y < y.x * x.y; }
    friend bool operator <=(tNode x, tNode y) { return x.x * y.y <= y.x * x.y; }
}a[N], b[N];
int main() {
    int i, j = 1; tNode p, q; n = Read(), m = Read();
    for(i = 1; i <= n; i++) a[i].x = Read();
    for(i = 1; i <= n; i++) a[i].y = Read();
    for(i = 1; i <= m; i++) b[i].x = Read();
    for(i = 1; i <= m; i++) b[i].y = Read();
    sort(a + 1, a + n + 1), sort(b + 1, b + m + 1), q = a[1];
    for(i = 1; i <= m; i++) {
        p.x += b[i].x, p.y += b[i].y;
        while(j < n && q <= p) j++, q.x += a[j].x, q.y += a[j].y;
        q.x -= a[j].x, q.y -= a[j].y;
        // t * (a[j].x * p.y - a[j].y * p.x) = q.y * p.x - q.x * p.y
        // (q.x - p.x) * (a[j].x * p.y - a[j].y * p.x) + (q.y * p.x - q.x * p.y) * a[j].x >= 0
        // Write(q.x), putchar(' '), Write(q.y), putchar('\n');
        if((q.x - p.x) * (a[j].x * p.y - a[j].y * p.x) + (q.y * p.x - q.x * p.y) * a[j].x < 0) printf("No\n"), exit(0);
        q.x += a[j].x, q.y += a[j].y;
    }
    printf("Yes\n");
}
```
