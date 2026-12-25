因为是要把前 $k$ 大全都求出来，而不是让你只输出第 $k$ 大的，所以只能考虑把所有情况都搜出来。

写一个搜索，考虑要记录什么状态，依此去填字符串的每一位，发现对于两个相同但位置不同的字符串，必须一起去考虑下一个填什么，所以记录哈希值代表当前字符串，所有这个字符串的结尾位置构成的可重集，每次枚举下一个位置填什么，对于每个结尾判断下一个是否可以填，递归求解，但是显然超时。

发现判断一个结尾后面可不可以填 $x$，可以记录每个 $x$ 的位置然后去二分。然后发现对于结尾位置的集合只会被它后面的数贡献，于是记录每一个数最后出现的位置，然后每次跳到第一个比自己大的位置即可。用线段树二分维护，因为 $k$ 很小，而且 $k$ 个字符串每个只会被找一次，所以复杂度对了。

```cpp
#include <bits/stdc++.h>
#define int long long 
using namespace std;
const int N = 1e6 + 5;
int n, k, b, m, a[N], cnt, tree[N << 2];
vector<int> vec[N];
void pushup (int x) {
    tree[x] = max(tree[(x << 1)], tree[(x << 1) + 1]);
    return ;
}
void build (int l, int r, int x) {
    if (l == r) {
        if (vec[l].size() > 0) tree[x] = vec[l].back();
        else tree[x] = 0;
        return ;
    }
    int mid = l + r >> 1;
    build(l, mid, (x << 1)), build(mid + 1, r, (x << 1) + 1);
    pushup(x);
    return ;
}
int Query (int l, int r, int x, int y, int cur) {
    if (l > y || r < x) {
        return - 1;
    }
    if (x <= l && r <= y) {
        return tree[cur];
    }
    int mid = l + r >> 1;
    return max(Query(l, mid, x, y, (cur << 1)), Query(mid + 1, r, x, y, (cur << 1) + 1));
}
void dfs (int x, vector<int> v) {
    int minn = 100000000000;
    if (cnt == k) exit(0);
    for (int i = 0; i < v.size(); ++ i) {
        cout << x << '\n';
        minn = min(minn, v[i]);
        ++ cnt;
        if (cnt == k) exit(0);
    }
    if (cnt == k) exit(0);
    int res = 0, l = 1, r = 100000, pos = - 1;
    while (res <= 100000) {
        while (l <= r) {
            int mid = l + r >> 1;
            if (Query(1, 100000, l, mid, 1) > minn) {
                pos = mid, r = mid - 1;
            } else {
                l = mid + 1;
            }
        }
        if (pos == - 1) break;
        res = pos, l = pos + 1, r = 100000, pos = - 1;
        vector<int> ve;
        for (int i = 0; i < v.size(); ++ i) {
            int L = 0, R = vec[res].size() - 1, tmp = - 1;
            while (L <= R) {
                int mid = L + R >> 1;
                if (vec[res][mid] > v[i]) {
                    tmp = mid, R = mid - 1;
                } else {
                    L = mid + 1;
                }
            }
            if (tmp != - 1) {
                for (int j = tmp; j < vec[res].size(); ++ j) {
                    ve.push_back(vec[res][j]);
                    if (cnt + (int)(ve.size()) >= k) {
                        break;
                    }
                }
            }
            if (cnt + (int)(ve.size()) >= k) break;
        }
        if (ve.size() > 0) dfs((x * b % m + res) % m, ve);
    }
    return ;
}
signed main () {
    ios::sync_with_stdio(0);
    cin.tie(0); cout.tie(0);
    cin >> n >> k >> b >> m;
    for (int i = 1; i <= n; ++ i) {
        cin >> a[i];
        vec[a[i]].push_back(i);
    }
    build(1, 100000, 1);
    for (int i = 1; i <= 100000; ++ i) {
        if (vec[i].size() == 0) continue;
        dfs(i % m, vec[i]);
    }
    return 0;
}
