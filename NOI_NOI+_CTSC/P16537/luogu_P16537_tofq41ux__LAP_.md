主要难点在于观察。首先把所有点按照 $x$ 排序，一个三角形合法当且仅当 $y$ 不单调，不妨将先减再升记为 `v` 形，先升再减记作 `^` 形。

考察每个点，它至多成为一个 `v` 形三角形的中间点，一个 `^` 形三角形的中间点，否则若它是两个 `v` 形三角形的中间点，则这两个三角形必然相交，矛盾，`^` 形同理。由此得出上界

$$
\sum_{i=1}^{n} [\text{存在点} i\text{为中间点的 v 三角形}] + [\text{存在点} i\text{为中间点的 \^ \ 三角形}]
$$

只需证明这个上界是可以取到的，我们直接给出构造：每个点作为 `v` 形中间点时选取左侧最靠右的合法点和右侧最靠左的合法点，`^` 形同理，画图不难得出这样的构造中两个三角形不会相交。

只需要用单调栈扫两遍找到这些点即可，时间复杂度 $\mathcal O(n \log n)$ 瓶颈在于排序。

```cpp
#include <bits/stdc++.h>

using namespace std;

const int N = 2e5 + 10;

struct node {
    int id, x, y;
    node(int _id = 0, int _x = 0, int _y = 0) : id(_id), x(_x), y(_y) {}
} A[N];
int n;
int pre_up[N], pre_down[N], suf_up[N], suf_down[N];

inline void solve() {
    cin >> n;
    for(int i = 1; i <= n; i ++) {
        int x, y; cin >> x >> y;
        A[i] = node(i, x, y);
    }
    sort(A + 1, A + n + 1, [](const node &a, const node &b) {
        return a.x < b.x;
    });
    stack<int> s1, s2;
    for(int i = 1; i <= n; i ++)
        pre_up[i] = pre_down[i] = suf_up[i] = suf_down[i] = -1;
    for(int i = 1; i <= n; i ++) {
        while(!s1.empty() && A[s1.top()].y < A[i].y) s1.pop();
        if(!s1.empty()) pre_up[i] = s1.top();
        while(!s2.empty() && A[s2.top()].y > A[i].y) s2.pop();
        if(!s2.empty()) pre_down[i] = s2.top();
        s1.push(i), s2.push(i);
    }
    s1 = s2 = stack<int>();
    for(int i = n; i >= 1; i --) {
        while(!s1.empty() && A[s1.top()].y < A[i].y) s1.pop();
        if(!s1.empty()) suf_up[i] = s1.top();
        while(!s2.empty() && A[s2.top()].y > A[i].y) s2.pop();
        if(!s2.empty()) suf_down[i] = s2.top();
        s1.push(i), s2.push(i);
    }
    vector<array<int, 3>> ans;
    for(int i = 1; i <= n; i ++) {
        if(pre_up[i] != -1 && suf_up[i] != -1) {
            ans.push_back({A[pre_up[i]].id, A[i].id, A[suf_up[i]].id});
        }
        if(pre_down[i] != -1 && suf_down[i] != -1) {
            ans.push_back({A[pre_down[i]].id, A[i].id, A[suf_down[i]].id});
        }
    }
    cout << ans.size() << '\n';
    for(auto [x, y, z] : ans) 
        cout << x << ' ' << y << ' ' << z << '\n';
}

int main() {
    ios::sync_with_stdio(false), cin.tie(0);

    int T; cin >> T;
    while(T --) solve();

    return 0;
}
```
