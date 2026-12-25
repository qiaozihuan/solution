其实我自己都没想到我赛时能过这题。

首先观察到平均数，想到经典做法就是二分答案，但是这题你二分答案得到的是小数，但是输出是分数，就死了，所以不能这样做。

那么对于平均数还有一种做法就是用斜率刻画。设第 $i$ 个点为 $P_i(i,s_i)$，其中 $s_i$ 表示前缀和。那么区间 $(l,r]$ 的平均数就是 $P_l$ 和 $P_r$ 连线的斜率。

但是如果直接做要一系列诡异的动态凸包，口胡了一下可能要可持久化之类的？反正不太可做，于是考虑动态变静态，用 cdq 分治。假设分治区间为 $[L,R]$，中点是 $mid$，考虑所有跨过中点的区间的贡献。我们可以双指针，这样子就只需要向凸包加点了，找斜率最大的一个点就是凸包上二分。如果 $i\in[L,mid]$，那么就是维护 $P_r$ 的上凸包，如果 $i \in(mid,R]$，那么就是维护 $P_l$ 的下凸包，其实都可以用叉积大于 $0$ 来表示。

```cpp
#include <bits/stdc++.h>
using namespace std;
#define int long long
#define ll __int128
#define il inline
#define N 200005
il int rd(){
    int s = 0, w = 1;
    char ch = getchar();
    for (;ch < '0' || ch > '9'; ch = getchar()) if (ch == '-') w = -1;
    for (;ch >= '0' && ch <= '9'; ch = getchar()) s = ((s << 1) + (s << 3) + ch - '0');
    return s * w;
}
const int INF = 1e9;
int n, k, a[N], s[N], stk[N], top;
struct vec{
    int x, y;
    vec(int x = 0, int y = 0) : x(x), y(y) {}
}p[N], val[N];
il vec operator +(const vec &a, const vec &b){ return vec(a.x + b.x, a.y + b.y); }
il vec operator -(const vec &a, const vec &b){ return vec(a.x - b.x, a.y - b.y); }
il ll operator *(const vec &a, const vec &b){ return (ll)a.x * b.y - (ll)a.y * b.x; }
void solve(int l, int r){
    if (l == r) return ;
    int mid = (l + r) >> 1;
    solve(l, mid), solve(mid + 1, r);
    top = 0;
    for (int i = mid + 1; i <= r && i < l + k - 1; i++){
        while (top > 1 && (p[stk[top]] - p[stk[top - 1]]) * (p[i] - p[stk[top]]) > 0) top--;
        stk[++top] = i;
    }
    vec mx(1, -INF);
    for (int i = max(l - 1, mid - k + 1); i < mid; i++){
        if (i + k <= r){
            while (top > 1 && (p[stk[top]] - p[stk[top - 1]]) * (p[i + k] - p[stk[top]]) > 0) top--;
            stk[++top] = i + k;
        }
        int l = 2, r = top, ans = 1;
        while (l <= r){
            int mid = (l + r) >> 1;
            if ((p[stk[mid]] - p[i]) * (p[stk[mid]] - p[stk[mid - 1]]) > 0) l = mid + 1, ans = mid;
            else r = mid - 1;
        }
        if (mx * (p[stk[ans]] - p[i]) > 0) mx = p[stk[ans]] - p[i];
        if (val[i + 1] * mx > 0) val[i + 1] = mx;
    }
    top = 0;
    for (int i = mid; i >= l - 1 && i > r - k; i--){
        while (top > 1 && (p[stk[top]] - p[stk[top - 1]]) * (p[i] - p[stk[top]]) > 0) top--;
        stk[++top] = i;
    }
    mx = vec(1, -INF);
    for (int i = min(r, mid + k - 1); i > mid; i--){
        if (i - k + 1 >= l){
            while (top > 1 && (p[stk[top]] - p[stk[top - 1]]) * (p[i - k] - p[stk[top]]) > 0) top--;
            stk[++top] = i - k;
        }
        int l = 2, r = top, ans = 1;
        while (l <= r){
            int mid = (l + r) >> 1;
            if ((p[stk[mid]] - p[i]) * (p[stk[mid]] - p[stk[mid - 1]]) > 0) l = mid + 1, ans = mid;
            else r = mid - 1;
        }
        if (mx * (p[i] - p[stk[ans]]) > 0) mx = p[i] - p[stk[ans]];
        if (val[i] * mx > 0) val[i] = mx;
    }
}
il int gcd(int a, int b){ return !b ? a : gcd(b, a % b); }
signed main(){
    n = rd(), k = rd();
    for (int i = 1; i <= n; i++) a[i] = rd(), s[i] = s[i - 1] + a[i], p[i] = vec(i, s[i]), val[i] = vec(1, a[i]);
    solve(1, n);
    for (int i = 1; i <= n; i++){
        int g = abs(gcd(val[i].x, val[i].y));
        printf ("%lld/%lld\n", val[i].y / g, val[i].x / g);
    }
    return 0;
}
/*

g++ .cpp -o t -std=gnu++14 -O2 -static -Wall

*/
```

值得注意的是，赛时我双指针边界考虑错了，吃了一发罚时。
