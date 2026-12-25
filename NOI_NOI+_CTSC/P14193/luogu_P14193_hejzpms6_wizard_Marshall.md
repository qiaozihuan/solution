一个没有思维含量的做法。

考虑建出内向基环树，然后预处理出 $nxt_i$ 和 $step_i$ 表示从 $i$ 开始走，下一个跟他颜色相同的点以及距离。没有的话就是 $0$。

处理完之后要找出走 $k-1$ 次之后的距离，则倍增跳即可。这样子我们就知道从 $x$ 开始走多少步可以得到 $k$ 个相同的颜色。

然后对每个 $x$，将其 $dis_x$ 初始化为 $step_{x,k}$ 之后在反图上跑最短路即可。记录每个点的最短路来源于哪种颜色，即可统计答案。

我们考虑怎么预处理下一个颜色相同的点。先在每个环上倒着跑一遍，容易记录 $lst_i+S$ 表示上一个颜色为 $i$ 的点的距离。每次不需要修改前面所有 $lst$，只需要修改 $S$ 作为全局偏移量即可。

在树上的部分就是回溯的时候改回来即可。

## Code

```cpp
#include <bits/stdc++.h>
using namespace std;

#define ll long long
int t[200005], a[200005];
int vis[200005];
vector <int> fe[200005];

int nxt[200005];
ll stp[200005];
int clst[200005];
ll cstp[200005];
int len = 0;


ll dis[200005];
int wht[200005];//
pair <int, ll> st[200005][30];
int inc[200005];//on the circle
int instk[200005];


void dfs(int x) {
    len++;
    nxt[x] = clst[t[x]];
    stp[x] = cstp[t[x]] + len;
    int T1 = clst[t[x]], T2 = cstp[t[x]];

    clst[t[x]] = x;
    cstp[t[x]] = -len;
    for (auto i : fe[x]) {
        if (!inc[i]) {
            dfs(i);
        }
    }
    len--;
    clst[t[x]] = T1;
    cstp[t[x]] = T2;
    return;
}
signed main() {
    int T;cin >> T;
    while (T--) {
        int n, k;scanf("%d%d", &n, &k);
        for (int i = 1; i <= n; i++) {
            nxt[i] = clst[i] = inc[i] = 0;
            stp[i] = cstp[i] = 0;
            instk[i] = 0;
            vis[i] = 0;
            fe[i].clear();
        }
        for (int i = 1; i <= n; i++) {
            scanf("%d", &t[i]);
        }
        for (int i = 1; i <= n; i++) {
            scanf("%d", &a[i]);
            fe[a[i]].push_back(i);
        }
        vector <vector <int> > C;
        for (int i = 1; i <= n; i++) {
            if (vis[i])continue;
            stack <int> stk;
            int now = i;
            vector <int> cir;
            while (1) {
                if (instk[now]) {
                    while (1) {
                        assert(!stk.empty());
                        int x = stk.top();stk.pop();
                        instk[x] = 0;
                        cir.push_back(x);
                        inc[x] = 1;
                        if (x == now) {
                            break;
                        }
                    }
                    break;   
                }else if (vis[now]) {
                    break;
                }
                stk.push(now);
                vis[now] = 1;
                instk[now] = 1;
                now = a[now];
            }
            while (!stk.empty()) {
                instk[stk.top()] = 0;stk.pop();
            }
            C.push_back(cir);
        }
        for (auto i : C) {
            len = 0;
            for (auto j : i) {
                len++;
                nxt[j] = clst[t[j]];
                stp[j] = cstp[t[j]] + len;
                clst[t[j]] = j;
                cstp[t[j]] = -len;
            }
            for (auto j : i) {
                len++;
                nxt[j] = clst[t[j]];
                stp[j] = cstp[t[j]] + len;
                clst[t[j]] = j;
                cstp[t[j]] = -len;
                for (auto k : fe[j]) {
                    if (!inc[k]) dfs(k);
                }
            }
            for (auto j : i) {
                clst[t[j]] = 0;
                cstp[t[j]] = 0;
            }
        }
        for (int i = 1; i <= n; i++) {
            st[i][0] = {nxt[i], stp[i]};
        }
        for (int j = 1; j < 30; j++) {
            for (int i = 1; i <= n; i++) {
                auto i1 = st[i][j - 1], i2 = st[st[i][j - 1].first][j - 1];
                st[i][j] = {i2.first, i1.second + i2.second};
            }
        }

        k--;
        if (!k) {
            ll S = 0;
            for (int i = 1; i <= n; i++) {
                S += 1ll * t[i] * i;
            }
            printf("%lld\n", S);
            continue;
        }
        priority_queue <pair <ll, int> > q;

        for (int i = 1; i <= n; i++) {
            int now = i;
            ll sum = 0;
            bool F = 0;
            for (int j = 0; j < 30; j++) {
                if (k & (1 << j)) {
                    if (!st[now][j].first) {
                        F = 1;
                        break;
                    }
                    sum += st[now][j].second;
                    now = st[now][j].first;
                }
            }
            if (F) {
                dis[i] = 1e18;
            }else {
                dis[i] = sum;
                q.push({-sum, i});wht[i] = t[i];
            }
            
        }
        while (!q.empty()) {
            pair <ll, int> f = q.top();q.pop();
            f.first = -f.first;
            if (f.first != dis[f.second])continue;
            for (auto i : fe[f.second]) {
                if (dis[f.second] + 1 < dis[i]) {
                    dis[i] = dis[f.second] + 1;
                    wht[i] = wht[f.second];
                    q.push({-dis[i], i});
                }
            }
        }
        ll res = 0;
        for (int i = 1; i <= n; i++) {
            res += 1ll * i * wht[i];
        }
        printf("%lld\n", res);

    }
    return 0;
}
```
