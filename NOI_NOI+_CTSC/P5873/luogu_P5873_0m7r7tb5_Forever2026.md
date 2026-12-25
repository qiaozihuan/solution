### 思路
考虑转化成两部分：统计新加入矩形内点的数量和新加入点被几个矩形包含。
1. 统计矩形内的点数量
   借鉴前缀和的思路，假设矩形左下在 $(x_1, y_1)$，右上在 $(x_2, y_2)$，我们可以计算：
   $$sum(x_2, y_2) - sum(x_1-1, y_2) - sum(x_2, y_1-1) + sum(x_1-1, y_1-1)$$
   其中 $sum(x, y)$ 表示 $(x, y)$ 左下方的点数。因为有添加操作，这是一个标准的三维偏序（时间、x、y），用 CDQ 分治即可处理。
2. 点被几个矩形包含
   这部分逻辑其实是对称的。我们只需要转换成：这个点的“右上角”有多少个矩形的边界点。
   在代码实现中，只需要把 $x, y$ 取反，同时交换 $type$（查询系数）和 $d$（修改权重）就可以复用同一个 CDQ 函数。
3. 统计答案
   CDQ 算出的是每次操作新增的对数，最后对 `ans` 数组求一遍前缀和，即可得到每次操作后的总点-矩形对数。

### 代码实现

```cpp
#include <bits/stdc++.h>
#define y1 Kaguya
#define int long long
using namespace std;

const int MAXN = 100005;
int n, cnt, c[MAXN << 2], ans[MAXN], Y[MAXN << 2];
bool type[MAXN];
#define lowbit(x) (x & -x)

inline void add(int x, int v)
{
    while (x <= cnt)
        c[x] += v, x += lowbit(x);
}

inline int sum(int x)
{
    int res = 0;
    while (x)
        res += c[x], x -= lowbit(x);
    return res;
}

struct node {
    int t, x, y, type, d;
    bool operator<(const node& n2) const
    {
        if (t != n2.t)
            return t < n2.t;
        if (x != n2.x)
            return x < n2.x;
        return y < n2.y;
    }
} P1[MAXN << 2], P2[MAXN << 2], a[MAXN << 2], b[MAXN << 2];

void cdq(int l, int r)
{
    if (l == r)
        return;
    int mid = (l + r) >> 1;
    cdq(l, mid);
    cdq(mid + 1, r);
    int x = l, y = mid + 1, cnt_ptr = l;
    while (x <= mid && y <= r) {
        if (a[x].x <= a[y].x) {
            add(a[x].y, a[x].d);
            b[cnt_ptr++] = a[x];
            x++;
        } else {
            ans[a[y].t] += sum(a[y].y) * a[y].type;
            b[cnt_ptr++] = a[y];
            y++;
        }
    }
    while (x <= mid) {
        add(a[x].y, a[x].d);
        b[cnt_ptr++] = a[x], x++;
    }
    while (y <= r) {
        ans[a[y].t] += sum(a[y].y) * a[y].type;
        b[cnt_ptr++] = a[y], y++;
    }
    for (int i = l; i <= mid; i++)
        add(a[i].y, -a[i].d);
    for (int i = l; i <= r; i++)
        a[i] = b[i];
}

signed main()
{
    ios::sync_with_stdio(false);
    cin.tie(0);
    cin >> n;
    for (int i = 1, t; i <= n; i++) {
        cin >> t;
        if (t == 1)
            cin >> a[++cnt].x >> a[cnt].y, a[cnt].t = i, a[cnt].type = 0, a[cnt].d = 1;
        else {
            int x1, y1, x2, y2;
            cin >> x1 >> y1 >> x2 >> y2;
            a[++cnt].x = x2, a[cnt].y = y2, a[cnt].t = i, a[cnt].type = 1;
            a[++cnt].x = x1 - 1, a[cnt].y = y1 - 1, a[cnt].t = i, a[cnt].type = 1;
            a[++cnt].x = x1 - 1, a[cnt].y = y2, a[cnt].t = i, a[cnt].type = -1;
            a[++cnt].x = x2, a[cnt].y = y1 - 1, a[cnt].t = i, a[cnt].type = -1;
            type[i] = 1;
        }
    }
    for (int i = 1; i <= cnt; i++)
        Y[i] = a[i].y;
    sort(Y + 1, Y + cnt + 1);
    int len = unique(Y + 1, Y + cnt + 1) - Y - 1;
    for (int i = 1; i <= cnt; i++)
        a[i].y = lower_bound(Y + 1, Y + len + 1, a[i].y) - Y;
    
    sort(a + 1, a + cnt + 1);
    cdq(1, cnt);
    
    for (int i = 1; i <= cnt; i++) {
        a[i].x = -a[i].x;
        a[i].y = len - a[i].y + 1;
        swap(a[i].type, a[i].d);
    }
    
    sort(a + 1, a + cnt + 1);
    cdq(1, cnt);
    
    for (int i = 1; i <= n; i++) {
        ans[i] += ans[i - 1];
        cout << ans[i] << '\n';
    }
    return 0;
}
```
