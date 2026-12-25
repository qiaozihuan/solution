# 题目大意
我们定义 $P_{i,j}$ 为 $j$ 在 $P(i)$ 中的位置，$pos_i$ 表示 $i$ 在 $T$ 中的位置。则题面等同于求满足如下限制的二元组 $(x,y)$ 的数量：

- $pos_x < pos_y$
- $P_{1,x} < P_{1,y}$，$P_{2,x} < P_{2,y}$，$P_{3,x} < P_{3,y}$ 或 $P_{1,x} > P_{1,y}$，$P_{2,x} > P_{2,y}$，$P_{3,x} > P_{3,y}$

# 思路解析
不难发现这个限制等同于三维偏序，同时 $n \le 5 \times 10^5$，所以 $O(n\ \log^2n)$ 理论上是可过的，所以直接 cdq 即可。

# Code
```cpp
#include <bits/stdc++.h>
#define piii pair<pair<int,int>, int>
#define fi first.first
#define se first.second
#define ti second
using namespace std;
using ll = long long;
const int N = 5e5 + 10;
struct Fenwick{
    int c[N], n;
    #define lowbit(p) p & -p
    void add(int u, int v){
        for(int i = u; i <= n; i += lowbit(i)) c[i] += v;
    }
    int query(int u){
        int ans = 0;
        for(int i = u; i; i -= lowbit(i)) ans += c[i];
        return ans;
    }
    #undef lowbit
}T;

int n;
int p[N];
int a[N], b[N], c[N];
piii pi[N];
ll ans;
bool cmp(piii a, piii b){
    return a.se != b.se ? a.se < b.se : a.ti < b.ti;
}
void cdq(int l, int r){
    if(l == r) return ;
    int mid = (l + r) >> 1;
    cdq(l, mid),cdq(mid + 1, r);
    stable_sort(pi + l, pi + mid + 1, cmp), stable_sort(pi + mid + 1, pi + r + 1, cmp);
    for(int i = l, j = mid + 1; j <= r; j++){
        while(i <= mid && pi[i].se < pi[j].se){
            T.add(pi[i].ti, 1);
            i++;
        }
        ans += T.query(pi[j].ti);
    }
    for(int i = l, j = mid + 1; j <= r; j++){
        while(i <= mid && pi[i].se < pi[j].se){
            T.add(pi[i].ti, -1);
            i++;
        }
    }
}
int main(){
    ios::sync_with_stdio(false);
    cin.tie(0);
    cout.tie(0);
    cin >> n;
    T.n = n + 1;
    for(int i = 1; i <= n; i++) cin >> p[i];
    for(int i = 1; i <= n; i++) cin >> a[i];
    for(int i = 1; i <= n; i++) cin >> b[i];
    for(int i = 1; i <= n; i++) cin >> c[i];
    for(int i = 1; i <= n; i++){
        pi[a[i]].fi = i;
        pi[b[i]].se = i;
        pi[c[i]].ti = i;
    }
    sort(pi + 1, pi + n + 1);
    cdq(1, n);
    cout << ans;
    return 0;
}
```

# 注意事项
- 因为这题比较卡常，直接用 sort 会 TLE，可以使用 stable_sort 或者手写归并排序优化常数。
