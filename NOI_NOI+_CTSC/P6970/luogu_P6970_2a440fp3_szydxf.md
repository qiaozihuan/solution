也许会比较好想。

A 想平局， B 不想平局，由于 A 和 B 的策略完全不同，所以把一个点分成 A 操作和 B 操作的两种状态。

先尝试找出哪些点是平局点，哪些点是非平局点。对于 A 状态，如果它的后继状态有一个能平局，那就一定平局，对于 B 状态，如果它的后继状态有一个能不平局，那就一定不平局。当然，如果一个点没有后继状态，那么一定不平局。

所以我们可以建反图，每个状态点 -1 代表还没确定，0 为确定了平局，1 为确定了不平局，每次把已经确定了状态的点去尝试更新其它点。

诚然，图中会存在环，导致一些状态点仍然是 -1，也就是说最优策略是在环上面不断绕圈，那么就达到 A 的平局目的，这些状态都是平局。

然后忽略平局点，用刚才的办法再跑一次确定胜负。对于无法确定的状态点，最优策略也是在环上面绕圈，由于 B 是不愿意持续下去的，所以他只会自己退出对峙，最终这些点 A 胜，B 负。

可能代码比较长。

```cpp
#include <bits/stdc++.h>
using namespace std;
const int N = 1e5+5;
vector<int> e[N];
int n, m, f[N][2], ind[N][2];
int main() {
    cin.tie(0), cout.tie(0);
    ios::sync_with_stdio(0);
    cin >> n >> m;
    for(int i = 1; i <= m; i++) {
        int u, v;
        cin >> u >> v;
        e[v].emplace_back(u);
        ind[u][0]++, ind[u][1]++;
    } 
    queue<pair<int, int>> q;
    for(int i = 1; i <= n; i++) f[i][0] = f[i][1] = -1;
    for(int i = 1; i <= n; i++) if(!ind[i][1]) {
        f[i][1] = f[i][0] = 1;
        q.emplace(i, 0);
        q.emplace(i, 1);
    }
    while(!q.empty()) {
        auto [u, o] = q.front();
        q.pop();
        for(int v : e[u]) {
            if(o == 1) {
                ind[v][0]--;
                // 有好的后继状态那么就可以直接确定了，所有入边都遍历了没有好的只能妥协。
                if(f[v][0] == -1 && f[u][1] == 0) f[v][0] = 0, q.emplace(v, 0);
                else if(f[v][0] == -1 && !ind[v][0]) f[v][0] = 1, q.emplace(v, 0);
            }else {
                ind[v][1]--;
                if(f[v][1] == -1 && f[u][0] == 1) f[v][1] = 1, q.emplace(v, 1);
                else if(f[v][1] == -1 && !ind[v][1]) f[v][1] = 0, q.emplace(v, 1);
            }
        }
    }
    for(int i = 1; i <= n; i++) {
        if(f[i][0] == -1) f[i][0] = 0;
        if(f[i][1] == -1) f[i][1] = 0;
        ind[i][0] = ind[i][1] = 0;
    }
    for(int i = 1; i <= n; i++) {
        if(f[i][0]) for(int j : e[i]) if(f[j][1]) ind[j][1]++;
        if(f[i][1]) for(int j : e[i]) if(f[j][0]) ind[j][0]++;
    }
    for(int i = 1; i <= n; i++) {
        if(f[i][0]) {
            if(!ind[i][0])
                q.emplace(i, 0);
            else f[i][0] = -1;
        }
        if(f[i][1]) {
            if(!ind[i][1])
                q.emplace(i, 1);
            else f[i][1] = -1;
        }
    }
    while(!q.empty()) {
        auto [u, o] = q.front();
        q.pop();
        for(int v : e[u]) {
            if(!f[v][!o]) continue;
            --ind[v][!o];
            if(f[v][!o] == -1 && f[u][o] == 1) {
                f[v][!o] = 2;
                q.emplace(v, !o);
            }else if(f[v][!o] == -1 && !ind[v][!o]) {
                f[v][!o] = 1;
                q.emplace(v, !o);
            }
        }
    }
    for(int i = 1; i <= n; i++) {
        if(f[i][0] == -1) f[i][0] = 2;
        if(f[i][1] == -1) f[i][1] = 1;
    }
    for(int i = 1; i <= n; i++) {
        if(f[i][0] == 0) cout << "D"; 
        else if(f[i][0] == 2) cout << "W";
        else cout << "L";
    }
    cout << '\n';
    for(int i = 1; i <= n; i++) {
        if(f[i][1] == 0) cout << "D"; 
        else if(f[i][1] == 2) cout << "W";
        else cout << "L";
    }
    return 0;
}
```
