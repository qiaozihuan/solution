笑死了，做完一看题解发现自己的做法巨臭巨长，明明是差不多的 dp。本题看我思路就好了，别学我的代码实现，因为不仅长，边界细节还巨恶心。

首先毫无疑问我们先按 $x$ 排序。dp 状态设计还是很容易想出来的：假设只有前 $i$ 头牛存在，第 $i$ 头牛是最后剩余的情况下的最优答案。

然后我们发现一个问题，影响答案的因素不仅仅是上一个剩余牛在哪，还有上一个剩余牛前面的不剩余牛的数量的奇偶性。其实很好理解，如果一个剩余牛前面的不剩余牛有奇数个，那这个剩余牛后面一个牛必须和前面的牛配对。我们进一部推导可以得到：

如果一个剩余牛前面有奇数个不剩余牛，那这个剩余牛前一个牛和后一个牛都是不剩余牛。

这非常好理解，因为如果两牛配对则距离小于 $k$，而如果两牛之间隔了两个不剩余牛则说明它们的距离大于 $k$，所以若两牛配对则它俩之间最多只有一个剩余牛。

为了避免更恶心的判断，我们称 $f_i$ 为在前 $i$ 位有偶数个不剩余牛的情况下，第 $i$ 位为剩余牛的答案与 第 $i-1$ 位为剩余牛的答案的较优值。（最后我发现这个看似简单的更简单的方法导致了更多的恶心。）

然后我们还要记录当前前一个距离大于 $k$ 的牛，还要记录从左到右第一个能选的牛（因为可能与太左的牛间间隔的牛中存在距离大于 $k$ 的，以上记录还要分奇偶记录，所以高度不建议使用我这个实现：
```cpp
#include <bits/stdc++.h>
using namespace std;

const int N = 1e5;
int t, n, k, init;
struct Cow {
    int x, y;
    bool operator<(const Cow &fuck) const {return x < fuck.x;}
} a[N+1];
bool nogkaft[N+1]; int llim[N+2][2], rlim[N+1];
int ans, f[N+1], g[N+1], tr[N+1][2];
int choose(int a, int b) {
    if(t == 1) return min(a, b);
    else return max(a, b);
}
int trans(int i, bool b) {
    int ret = tr[rlim[i]][b];
    if(rlim[i]%2 == (!b) && rlim[i]+1 < i) ret = choose(ret, g[rlim[i]+1]);
    return ret;
}

int main() {
    ios::sync_with_stdio(false);
    cin >> t >> n >> k; init = (t == 1) ? 1e9 : -1e9; ans = init;
    for(int i = 1; i <= n; ++i) cin >> a[i].x >> a[i].y;
    sort(a+1, a+n+1);
    {
        if(n % 2 == 1) goto Q;
        for(int i = 1; i <= n; i += 2) {
            if(a[i+1].x-a[i].x > k) goto Q;
        }
        if(t == 1) {
            cout << 0 << endl; exit(0);
        }
        else ans = 0;
    }
    Q: a[0].x = -1e9;
    for(int i = 1; i <= n; ++i) {
        int l = 0, r = i-1;
        while(l < r) {
            int mid = (l+r+1)/2;
            if(a[i].x-a[mid].x > k) l = mid;
            else r = mid-1;
        }
        rlim[i] = l;
    }
    nogkaft[n] = true;
    for(int i = n-2; i >= 1; i -= 2) {
        if(a[i+2].x-a[i+1].x <= k) nogkaft[i] = true;
        else break;
    }
    tr[0][0] = 0; tr[0][1]= init; llim[1][0] = 0; llim[1][1] = 114514;
    for(int i = 1; i <= n; ++i) {
        bool b = i%2; f[i] = init; g[i] = init;
        if(llim[i][!b] <= rlim[i]) f[i] = trans(i, !b)+a[i].y;
        if(llim[i-1][!b] <= rlim[i-1] && i >= 3 && i < n && a[i].x-a[i-2].x <= k) g[i] = trans(i-1, !b)+a[i-1].y;
        if(a[i].x-a[i-1].x > k) {
            tr[i][b] = choose(f[i], g[i]);
            tr[i][!b] = tr[i-1][!b];
            llim[i+1][b] = i; llim[i+1][!b] = llim[i][!b];
        }
        else {
            tr[i][b] = choose(tr[i-1][b], choose(f[i], g[i]));
            tr[i][!b] = tr[i-1][!b];
            llim[i+1][0] = llim[i][0]; llim[i+1][1] = llim[i][1];
        }
        if(nogkaft[i]) ans = choose(ans, choose(f[i], g[i]));
    }
    cout << ans << endl;
    return 0;
}
```
