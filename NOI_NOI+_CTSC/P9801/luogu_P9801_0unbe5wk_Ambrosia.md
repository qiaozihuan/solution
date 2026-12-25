# 题目大意
嗯，翻译讲得很清楚，自己看吧……~~溜）~~
# 题目思路
一眼数据结构题。

本题我使用的是线段树，模拟即可（详见代码）。

大体思路：

将骑士的时间变成一个区间，然后使用单点修改，区间查询的线段树维护此区间，即可。

基本上没有什么值得注意的地方（除了线段树不要打挂了以外）。
# AC Code 
```cpp
#include <iostream>
#include <cstring>
#include <algorithm>

#define endl '\n'
#define int long long
#define inf 0x3f3f3f3f

using namespace std;

struct node {//每一个节点
    int sum;
    int js;
} jd[8000005];

node pushup(node x, node y) {//每一次修改完后的修改上传
    node ans;
    ans.sum = x.sum + y.sum;
    ans.js = max(y.js, x.js + y.sum);
    return ans;
}

void update(int u, int l, int r, int x, int k) {//修改
    if (l == r) {
        jd[u].sum = k;
        jd[u].js = x + k;
        return;
    }

    int m = (l + r) >> 1;

    if (x <= m)
        update(u << 1, l, m, x, k);
    else
        update((u << 1) + 1, m + 1, r, x, k);

    jd[u] = pushup(jd[u << 1], jd[(u << 1) + 1]);
}

node query(int u, int l, int r, int xl, int xr) {//查询
    if (l <= xl && xr <= r)
        return jd[u];

    if (xr < l || xl > r) {
        node ans;
        ans.js = 0;
        ans.sum = 0;
        return ans;
    }

    int m = (xl + xr) >> 1;
    return pushup(query(u << 1, l, r, xl, m), query((u << 1) + 1, l, r, m + 1, xr));
}

int q;
string s;
int t[300005];

void init() {
	ios::sync_with_stdio(false);
	cin.tie(0);
	cout.tie(0);
}

signed main() {
	init();
	cin >> q;

    for (int i = 1, x; i <= q; ++ i) {
        cin >> s;

        if (s[0] == '+') {
            cin >> t[i] >> x;
            update(1, 1, 1000000, t[i], x);
        } else if (s[0] == '-') {
            cin >> x;

            if (t[x] != 0) {
                update(1, 1, 1000000, t[x], 0);
            }
        } else {
            cin >> x;
            node ans = query(1, 1, x, 1, 1000000);
            cout << max(0ll, ans.js - x) << endl;
        }
    }

    return 0;
}
```
