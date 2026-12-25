先考虑怎么判断无解。

发现这个操作等价于随便选一段区间然后随便平移到任意位置，但是区间长度要 $\ge 2$。那么两个数组长度肯定要相同，因为平移不会改变长度，构成的数也要相同，因为平移也不会改变数的值。否则无解。

那么剩下的情况都有解吗？我们暂时不清楚，如果对区间长度没有限制，显然可以有解，但这个长度限制很烦，所以我们先想一种合理的构造，因为前面判掉了一些情况，所以剩下的情况两个数组中的数都可以对应上，它们的具体值就不重要了，可以直接变成两个长度为 $n$ 的排列，容易发现，你对相同的数随便赋值都一样，总能调整成一样的情况。

接下来问题就变成通过平移长度 $\ge 2$ 的区间让一个排列变成另一个排列，最多操作 $n$ 次。容易想到依次处理每一个数，把每个数依次加到排好的前缀后面，容易想到暴力处理前两个，然后每次把排好的前缀往下一个插的数前面插，就保证了每次操作区间长度 $\ge 2$。

暴力处理 $1$ 和 $2$ 简单分讨即可，但是你会发现，$n \le 3$ 时不一定可以把前两个放在一起，这就是前面说的另一种无解情况，特判即可。

然后暴力模拟插入的过程可以做到 $n^2$，获得 $88$ 分。

考虑优化，发现每次支持的操作是求出一个数的位置，并且每次平移会让一段区间的下标偏移，于是要维护这个，观察性质，每次把排好的一段区间拿掉，剩下的数相对位置从开始操作不会发生改变，于是对于每个数预处理出比它大且位置在它之前的所有数个数就可以判断当前这个数的位置，树状数组维护即可。

代码很丑，不建议阅读。

```cpp

#include <bits/stdc++.h>
#define int long long
using namespace std;
const int N = 5e4 + 5;
int t, h, n, m, a[N], b[N], l[N], r[N], cnta[N], cntb[N], res[N], tree[N], sum, pos, idx;
bool vis = 0;
struct Node {
    int l, r, k;
}ans[10 * N];
vector<int> vec[N];
int lowbit (int x) {
    return x & - x;
}
int Query (int x) {
    int sum = 0;
    while (x) {
        sum += tree[x];
        x -= lowbit(x);
    }
    return sum;
}
void update (int x, int val) {
    while (x <= n) {
        tree[x] += val;
        x += lowbit(x);
    }
    return ;
}
void solve () {
    cin >> n >> m;
    for (int i = 1; i <= 50000; ++ i) cnta[i] = cntb[i] = 0;
    for (int i = 1; i <= n; ++ i) {
        cin >> a[i], ++ cnta[a[i]];
    }
    for (int i = 1; i <= m; ++ i) {
        cin >> b[i], ++ cntb[b[i]];
    }
    if (n != m) {
        cout << - 1 << '\n';
        return ;
    }
    for (int i = 1; i <= n; ++ i) {
        if (cnta[a[i]] != cntb[a[i]]) {
            cout << - 1 << '\n';
            return ;
        }
    }
    if (n == 1) {
        cout << 0 << '\n';
        return ;
    }
    if(n == 2){
        if(a[1] != b[1] || a[2] != b[2]) {
            cout << - 1 << '\n';
        } else {
            cout << 0 << '\n';
        }
        return;
    }
    if(n == 3){
        if(a[1] == b[1] && a[2] == b[2] && a[3] == b[3]) {
            cout << 0 << '\n';
        } else if(a[2] == b[1] && a[3] == b[2] && a[1] == b[3]) {
            cout << 1 << '\n' << 2 << ' ' << 3 << ' ' << 0 << '\n';
        } else if(a[3] == b[1] && a[1] == b[2] && a[2] == b[3]) {
            cout << 1 << '\n' << 1 << ' ' << 2 << ' ' << 1 << '\n';
        } else {
            cout << - 1 << '\n';
        }
        return;
    }
     for (int i = 1; i <= n; ++ i) vec[a[i]].push_back(i), res[a[i]] = 0;
    for (int i = 1; i <= n; ++ i) {
        l[vec[b[i]][res[b[i]]]] = i, ++ res[b[i]];
    }
    sum = idx = pos = 0;
    for (int i = 1; i <= n; ++ i) {
        r[i] = l[i];
        if (l[i] == 1) {
            pos = i;
        } else if (l[i] == 2) {
            idx = i;
        }
    }
    if (idx + 1 < pos) {
        ++ sum;
        ans[sum].l = idx, ans[sum].r = idx + 1, ans[sum].k = pos - 2;
        for (int i = idx; i <= pos - 2; ++ i) l[i] = r[i + 2];
        l[pos - 1] = r[idx], l[pos] = r[idx + 1], pos -= 2;
    }else if (pos + 1 < idx) {
        if (idx < n) {
            ++ sum;
            ans[sum].l = idx, ans[sum].r = idx + 1, ans[sum].k = pos;
            l[pos + 1] = r[idx], l[pos + 2] = r[idx + 1];
            for (int i = pos + 3; i <= idx + 1; ++ i) l[i] = r[i - 2];
        } else if (pos < n - 2){
            ++ sum;
            ans[sum].l = n - 1, ans[sum].r = n, ans[sum].k = n - 3;
            l[n - 2] = r[n - 1], l[n - 1] = r[n], l[n] = r[n - 2];
            for (int j = 1; j <= n; ++ j) r[j] = l[j];
            ++ sum;
            ans[sum].l = n - 1, ans[sum].r = n, ans[sum].k = pos;
            l[pos + 1] = r[n - 1], l[pos + 2] = r[n];
            for (int i = pos + 3; i <= n; ++ i) l[i] = r[i - 2];
        } else {
            ++ sum;
            ans[sum].l = pos - 1, ans[sum].r = pos, ans[sum].k = n - 3;
            pos ++, l[n - 3] = r[n - 1], l[n - 2] = r[n - 3], l[n - 1] = r[n - 2];
        }
    }else if (idx + 1 == pos) {
        if (pos + 1 < n) {
            ++ sum;
            ans[sum].l = pos, ans[sum].r = pos + 1, ans[sum].k = idx - 1;
            ++ sum;
            ans[sum].l = pos + 1, ans[sum].r = pos + 2, ans[sum].k = idx;
            -- pos, swap(l[idx], l[idx + 1]), swap(l[idx + 2], l[idx + 3]);
        } else if (pos + 1 == n){
            ++ sum;
            ans[sum].l = n - 3, ans[sum].r = n - 2, ans[sum].k = n - 3;
            ++ sum;
            ans[sum].l = n - 1, ans[sum].r = n, ans[sum].k = n - 3;
            l[n - 3] = r[n - 1], l[n - 1] = r[n], l[n] = r[n - 3], pos -= 2;
        } else {
            ++ sum;
            ans[sum].l = n - 2, ans[sum].r = n - 1, ans[sum].k = n - 2;
            ++ sum;
            ans[sum].l = n - 3, ans[sum].r = n - 2, ans[sum].k = n - 3;
            swap(l[n - 3], l[n - 2]), swap(l[n - 1], l[n]), pos --;
        }
    }
    for (int i = 1; i <= n; ++ i) tree[i] = 0;
    for (int i = 1; i <= n; ++ i) {
        res[l[i]] = Query(n) - Query(l[i]);
        update(l[i], 1);
    }
    for (int i = 3; i <= n; ++ i) {
        if (res[i] + 1 < pos) idx = res[i] + 1;
        else idx = res[i] + i;
        if (pos + i - 1 == idx) continue;
        if (pos + i - 1 < idx) {
            ++ sum, ans[sum].l = pos, ans[sum].r = pos + i - 2, ans[sum].k = idx - i;
            pos = idx - i + 1;
        } else {
            ++ sum, ans[sum].l = pos, ans[sum].r = pos + i - 2, ans[sum].k = idx - 1;
            pos = idx;
        }
    }
    cout << sum << '\n';
    for (int i = 1; i <= sum; ++ i) {
        cout << ans[i].l << ' ' << ans[i].r << ' ' << ans[i].k << '\n';
    }
    for (int i = 1; i <= n; ++ i) {
        vec[a[i]].clear();
    }
    return ;
}
signed main () {
    ios::sync_with_stdio(0);
    cin.tie(0); cout.tie(0);
    cin >> t >> h;
    while (t --) solve();
    return 0;
}
