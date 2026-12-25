考试没 A，可惜了。

首先，我们肯定会想到，两座城镇能连当且仅当它们有一个坐标相同。

然后，我们贪心的想，一座城镇一定连的是上下左右最近的，那么边数一定是 $O(n)$ 级别的。

这个东西可以通过线段树加扫描线写出。

现在我们处理出了所有的边，考虑是否有那些边是不需要的。

注意到，我们需要的边一定是其最小生成树的树边。

然后，我们判断不合法情况。

因为存在多个连通块，所以说不合法只有可能 $H_k$ 小于联通块数量。

我们将每个联通块都建设一个机场。剩下的，一定有每多建设一个机场，就会少一条边。那么我们不考虑机场建设在哪，直接考虑删哪条边就行了。

贪心地，一定有删比建设机场的钱要多的边。

然后就做完了。

```cpp
#include <bits/stdc++.h>
#define int long long
using namespace std;

namespace _ {

    const int N = 1e6+10;

    struct node {
        int x, y;
    } a[N];

    struct rec {
        int sx, sy, ex, ey;
    } ep[N];

    struct edge {
        int u, v, w;
        
        bool operator>(const edge &x) const {
            return w > x.w;
        }

        bool operator<(const edge &x) const {
            return w < x.w;
        }

    } pe[N], e[N];

    struct real {
        int first, second, third;

        bool operator<(const real &x) const {
            if (first != x.first) return first < x.first;
            if (second != x.second) return second < x.second;
            return third < x.third;
        }
    };

    int n, m, Q;

    vector<int> bX, bY;

    vector<pair<int, int> > in[N], out[N];

    vector<real> vec[N];

    int sum[4*N], tag[4*N];

    int f[N];

    int c2, cur;

    int ps[N];

    void init(int x) {
        for (int i = 1;i<= x;i++) {
            f[i] = i;
        }
    }

    int doFind(int x) {
        if (f[x] == x) return x;
        return f[x] = doFind(f[x]);
    }

    void doUnion(int x, int y) {
        x = doFind(x), y = doFind(y);
        if (x == y) return ;
        f[y] = x;
    }

    void doBuild(int k, int l, int r) {
        if (l == r) {
            sum[k] = tag[k] = 0;
            return ;
        } int mid = (l + r) >> 1;
        doBuild(k*2, l, mid);
        doBuild(k*2+1, mid+1, r);
        sum[k] = 0, tag[k] = 0;
    }

    void doChangeOne(int k, int l, int r, int dx) {
        sum[k] += (r - l + 1) * dx, tag[k] += dx;
    }

    void pushDown(int k, int l, int r) {
        if (tag[k] == 0) return ;
        int mid = (l + r) >> 1;
        doChangeOne(k*2, l, mid, tag[k]);
        doChangeOne(k*2+1, mid+1, r, tag[k]);
        tag[k] = 0;
    } 

    void doChange(int k, int l, int r, int x, int y, int dx) {
        if (r < x || y < l) return ;
        if (x <= l && r <= y) {
            doChangeOne(k, l, r, dx);
            return ;
        } pushDown(k, l, r);
        int mid = (l + r) >> 1;
        doChange(k*2, l, mid, x, y, dx);
        doChange(k*2+1, mid+1, r, x, y, dx);
        sum[k] = sum[k*2] + sum[k*2+1];
    }

    int doQuery(int k, int l, int r, int x, int y) {
        if (r < x || y < l) return 0;
        if (x <= l && r <= y) return sum[k];
        pushDown(k, l, r); int mid = (l + r) >> 1;
        return doQuery(k*2, l, mid, x, y) + doQuery(k*2+1, mid+1, r, x, y);
    }

    void solve(int wid) {

        for (int i = 1;i<= wid;i++) {
            sort(vec[i].begin(), vec[i].end());
        }

        doBuild(1, 0, wid);

        for (int i = 1;i<= wid;i++) {

            for (auto kv : in[i]) {
                doChange(1, 0, wid, kv.first, kv.second, 1);
            }

            for (int j = 1;j< vec[i].size();j++) {

                if (doQuery(1, 0, wid, vec[i][j-1].first, vec[i][j].first) == 0) {

                    pe[++c2] = {vec[i][j-1].second, vec[i][j].second, vec[i][j].third - vec[i][j-1].third};

                }

            }

            for (auto kv : out[i]) {
                doChange(1, 0, wid, kv.first, kv.second, -1);
            }

        }

    }

    signed main() {

        cin.tie(0)->sync_with_stdio(false);

        if (!(cin >> n >> m >> Q)) return 0;

        init(n);

        for (int i = 1;i<= n;i++) {
            cin >> a[i].x >> a[i].y;
            bX.push_back(a[i].x);
            bY.push_back(a[i].y);
        }

        for (int i = 1;i<= m;i++) {
            cin >> ep[i].sx >> ep[i].sy >> ep[i].ex >> ep[i].ey;

            bX.push_back(ep[i].sx);
            bX.push_back(ep[i].ex);

            bY.push_back(ep[i].sy);
            bY.push_back(ep[i].ey);
        }

        sort(bX.begin(), bX.end());
        sort(bY.begin(), bY.end());

        bX.erase(unique(bX.begin(), bX.end()), bX.end());
        bY.erase(unique(bY.begin(), bY.end()), bY.end());

        for (int i = 1;i<= n;i++) {
            a[i].x = lower_bound(bX.begin(), bX.end(), a[i].x) - bX.begin() + 1;
            a[i].y = lower_bound(bY.begin(), bY.end(), a[i].y) - bY.begin() + 1;
        }

        for (int i = 1;i<= m;i++) {
            ep[i].sx = lower_bound(bX.begin(), bX.end(), ep[i].sx) - bX.begin() + 1;
            ep[i].sy = lower_bound(bY.begin(), bY.end(), ep[i].sy) - bY.begin() + 1;
            ep[i].ex = lower_bound(bX.begin(), bX.end(), ep[i].ex) - bX.begin() + 1;
            ep[i].ey = lower_bound(bY.begin(), bY.end(), ep[i].ey) - bY.begin() + 1;
        }

        int X = bX.size(), Y = bY.size();
        int MaxSiz = max(X, Y);

        for (int i = 1;i<= n;i++) {
            vec[a[i].x].push_back({a[i].y, i, bY[a[i].y-1]});
        }
        for (int i = 1;i<= m;i++) {
            in[ep[i].sx].push_back({ep[i].sy, ep[i].ey});
            out[ep[i].ex].push_back({ep[i].sy, ep[i].ey});
        }

        solve(MaxSiz);

        for (int i = 1;i<= X;i++) {
            vec[i].clear(), in[i].clear(), out[i].clear();
        }

        for (int i = 1;i<= n;i++) {
            vec[a[i].y].push_back({a[i].x, i, bX[a[i].x-1]});
        }
        for (int i = 1;i<= m;i++) {
            in[ep[i].sy].push_back({ep[i].sx, ep[i].ex});
            out[ep[i].ey].push_back({ep[i].sx, ep[i].ex});
        }

        solve(MaxSiz);

        for (int i = 1;i<= Y;i++) {
            vec[i].clear(), in[i].clear(), out[i].clear();
        }

        sort(pe+1, pe+c2+1);

        for (int i = 1;i<= c2;i++) {
            if (doFind(pe[i].u) == doFind(pe[i].v))
                continue;

            doUnion(pe[i].u, pe[i].v);
            e[++cur] = pe[i];
        }

        sort(e+1, e+cur+1, greater<edge>());

        for (int i = 1;i<= cur;i++) {
            ps[i] = ps[i-1] + e[i].w;
        }

        int threshold = 0;
        for (int i = 1;i<= n;i++) {
            if (doFind(i) == i) threshold++;
        }

        int b, h;
        while (Q--) {
            cin >> b >> h;
            
            if (h < threshold) { cout << -1 << endl; continue; }

            h -= threshold; int res = threshold * b;

            int l = 1, r = cur, ans = 0;
            while (l <= r) {
                int mid = (l + r) >> 1;
                if (e[mid].w >= b) {
                    ans = mid, l = mid + 1;
                } else r = mid -  1;
            }

            ans = min(ans, h);

            cout << res + ps[cur] - ps[ans] + ans * b << endl;

        }

        return 0;
    }

}

signed main() {
    return _::main();
}
```
