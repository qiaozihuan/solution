# P8363 [COI2009] PLAHTE
## 序言
这是一篇简化到只有数据结构的题解。 

发现自己的最优解记录被自己的同学超过了，无论怎么加快读都无济于事，也就只是优化到了900毫秒，索性也来发一篇题解。  
## 正文
对于一个矩形，有以下几种基本情况，其他情况都可以由这三种情况拼成：  
![](undefined)
![](undefined)
![](undefined)
![](https://cdn.luogu.com.cn/upload/image_hosting/9itm4nru.png)
![](https://cdn.luogu.com.cn/upload/image_hosting/cdh544t2.png)
![](https://cdn.luogu.com.cn/upload/image_hosting/jr8ne63y.png)  
- 对于第一幅图，可知这个矩形对于所有覆盖到的时间的贡献都是一样的，所以这是一个区间等量修改。

- 对于第二幅图，理同上。

- 对于第三幅图，对每个时间内的贡献值是随着时间的增加而增大的，所以这是一个等差数列式的区间修改。   
综上所述，这需要有一个数据结构支持等差数列式的区间修改，此时我想到了 $\Large{\textit{{线段树}}}$。
  
**那么线段树怎么区间等差数列式修改呢？**

我们可以把懒标记设置成等差数列的基本特征：首项以及公差。  

对于两个等差数列的叠加是满足无先后性的，并且合成后的两个等差数列公差恰好是两者之和，如果它们的首项位置是相同，我们还可以对首项进行叠加合成为新的首项。例如，对于两个等差数列（$x$ 是数列的起始位置）。

- $a_{x}$，$ a_{x}+b$，$ a_{x}+2\times b$ ，. . .
- $c_{x}$，$ c_{x}+d$，$ c_{x}+2\times d$ ，. . .  

合成后的等差数列便是：

- $(c_{x}+a_{x})$，$ (c_{x}+a_{x})+(b+d)$，$ (c_{x}+a_{x})+2\times (b+d)$ ，. . .

根据以往线段树的经验，我们可以根据等差数列公式算出该等差数列对于该区间的贡献值，如果需要下传，我们可以将等差数列截断。于是我们的 $pushdown()$ 函数就写好了。
~~~cpp
inline void pushdown(int l, int r, int p) {
    int mid = (l + r) / 2;
    //左区间
    z[p * 2] += z[p];     //z是每个区间内第一个元素的增量
    st[p * 2] += st[p];   //st是公差
    //右区间
    z[p * 2 + 1] += z[p] + st[p] * (mid - l + 1);
    st[p * 2 + 1] += st[p];
    //等差数列求和公式
    c[p * 2] += (z[p] + z[p] + (mid - l) * st[p]) * (mid - l + 1) / 2;
    c[p * 2 + 1] += (z[p] + (mid - l + 1) * st[p] + z[p] + (r - l) * st[p]) * (r - mid) / 2;
    z[p] = 0;
    st[p] = 0;
}
~~~
下面是我们的 $update()$ 函数：
~~~cpp
void update(int l, int r, int p, int x, int y, long long ls, long long d) {
    if (x <= l && y >= r) {
        c[p] += (ls + d * (l - x) + ls + d * (r - x)) * (r - l + 1) / 2;
        z[p] += ls + d * (l - x);
        st[p] += d;
    }
    else {
        int mid = (l + r) / 2;
        pushdown(l, r, p);
        if (x <= mid) update(l, mid, p * 2, x, y, ls, d);
        if (y > mid) update(mid + 1, r, p * 2 + 1, x, y, ls, d);
        maintain(p);
    }
}
~~~
$query()$ 和 $maintain()$ 函数和正常区间等量修改没有区别，就在下面的代码中展示了。

## 总结

由此可见本代码查询和修改都是 $O(\log{n})$ ,所以总时间复杂度是 $O(n\log{n} + q\log{n})$ 。

## 代码

代码还是很好实现的，几乎和线段树板子题没有区别。
~~~cpp
#include <bits/stdc++.h>
using namespace std;
#define int long long
const int maxt = 1e6 + 10, maxn = 1e5 + 10;
long long c[maxt * 4], z[maxt * 4], st[maxt * 4];
inline void maintain(int p) {
    c[p] = c[p * 2] + c[p * 2 + 1];
}
inline void pushdown(int l, int r, int p) {
    int mid = (l + r) / 2;
    z[p * 2] += z[p];
    st[p * 2] += st[p];

    z[p * 2 + 1] += z[p] + st[p] * (mid - l + 1);
    st[p * 2 + 1] += st[p];

    c[p * 2] += (z[p] + z[p] + (mid - l) * st[p]) * (mid - l + 1) / 2;
    c[p * 2 + 1] += (z[p] + (mid - l + 1) * st[p] + z[p] + (r - l) * st[p]) * (r - mid) / 2;

    z[p] = 0;
    st[p] = 0;
}
void update(int l, int r, int p, int x, int y, long long ls, long long d) {
    if (x <= l && y >= r) {
        c[p] += (ls + d * (l - x) + ls + d * (r - x)) * (r - l + 1) / 2;
        z[p] += ls + d * (l - x);
        st[p] += d;
    }
    else {
        int mid = (l + r) / 2;
        pushdown(l, r, p);
        if (x <= mid) update(l, mid, p * 2, x, y, ls, d);
        if (y > mid) update(mid + 1, r, p * 2 + 1, x, y, ls, d);
        maintain(p);
    }
}
long long query(int l, int r, int p, int x, int y) {
    if (x <= l && y >= r) return c[p];
    else {
        pushdown(l, r, p);
        long long ans = 0;
        int mid = (l + r) / 2;
        if (x <= mid) ans += query(l, mid, p * 2, x, y);
        if (y > mid) ans += query(mid + 1, r, p * 2 + 1, x, y);
        return ans;
    }
}
int sum = 0;
struct Rec{
    long long l, r, top, bottom;
} rec[maxn * 3];
signed main() {
    ios::sync_with_stdio(0);
    int n;
    cin >> n;
    while (n--) {
        long long x1, x2, y1, y2;
        cin >> x1 >> y1 >> x2 >> y2;
        if ((x1 < 0 && x2 > 0) || (x1 > 0 && x2 < 0)) {
            if (x1 > 0) swap(x1, x2);
            rec[++sum] = {x1, -1, y1, y2};
            rec[++sum] = {0, x2, y1, y2};
        } else if ((y1 < 0 && y2 > 0) || (y1 > 0 && y2 < 0)) {
            if (y1 > 0) swap(y1, y2);
            rec[++sum] = {x1, x2, y1, -1};
            rec[++sum] = {x1, x2, 0, y2};
        } else {
            rec[++sum] = {x1, x2, y1, y2};
        }
    }
    do {
        long long &x1 = rec[sum].l, &x2 = rec[sum].r, &y1 = rec[sum].top, &y2 = rec[sum].bottom;
        x1 = abs(x1), x2 = abs(x2), y1 = abs(y1), y2 = abs(y2);
        if (x1 > x2) swap(x1, x2); if (y1 > y2) swap(y1, y2);
        if (x1 < y1) swap(x1, y1), swap(x2, y2);
        if (y2 <= x1) {
            long long d = y2 - y1 + 1;
            update(1, 1e6 + 1, 1, x1, x2, d, 0);
        } else {
            if (x2 == y2) {
                long long mis = x1 - y1 + 1;
                update(1, 1e6 + 1, 1, x1, x2, mis, 2);
            }
            if (x2 < y2) {
                long long mis = x1 - y1 + 1;
                update(1, 1e6 + 1, 1, x1, x2, mis, 2);
                update(1, 1e6 + 1, 1, x2 + 1, y2, x2 - x1 + 1, 0);
            }
            if (x2 > y2) {
                long long mis = x1 - y1 + 1;
                update(1, 1e6 + 1, 1, x1, y2, mis, 2);
                update(1, 1e6 + 1, 1, y2 + 1, x2, y2 - y1 + 1, 0);
            }
        }
    } while (--sum);
    int q;
    cin >> q;
    while (q--) {
        int t;
        cin >> t;
        printf("%lld\n", query(1, 1e6 + 1, 1, 1, t));
    }
}
~~~
