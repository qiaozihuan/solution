# P10080
看到匈牙利算法的题解很少，来写一发
## 前置知识 二分图，匈牙利算法

## 题目思路：
先二分图找有没有完美匹配，如果找不到或黑边数量已经是偶数直接输出，这没什么好说的。

如果完美匹配中黑边数量为奇数时，用dfs找黑边数量为奇数的环如果有就输出环与原来匹配边的并集，否则输出-1，如何想到这个关键思路楼上大佬已经给出，大家试试造一下数据就可以了。

### ~~废话不多说~~

## 下面是代码
```cpp
#include <bits/stdc++.h>
using namespace std;
const int N = 2005;
struct Edge {
    int to;
    int val;
    int id;
};
int tot;
vector<vector<Edge>> g;
bool vis[N];
int ma[N];
//dfs是匈牙利算法模板
bool dfs(int u) {
    for (auto it : g[u]) {
        int v = it.to;
        if (vis[v]) continue;
        vis[v] = true;
        if (ma[v] == -1 || dfs(ma[v])) {
            ma[v] = u;
            return true;
        }
    }
    return false;
}
vector<vector<Edge>> dg;
bool ins[N],ed[250009];
int ps[N];
bool mfound;
stack<pair<int, int>> no;
//func函数找黑色边为奇数的环
void func(int u) {
    vis[u] = true;
    for (auto it : dg[u]) {
        if (mfound) break;
        int v = it.to;
        if (!vis[v]) {
            no.push({v, it.id});
            ps[v] = ps[u] + it.val;
            func(v);
        } else if (ins[v] && (ps[u] - ps[v] + it.val) % 2 == 1) {
            mfound = true;
            ed[it.id] = !ed[it.id];
            while (!no.empty() && no.top().first != v) {
                ed[no.top().second] = !ed[no.top().second];
                no.pop();
            }
        }
    }
    ins[u] = false;
    if (!no.empty()) {
        no.pop();
    }
}
int main() {
    ios::sync_with_stdio(0);
    cin.tie(0);
    int t;
    cin >> t;
    while (t--) {
        //按照题意模拟
        int n, m;
        cin >> n >> m;
        tot = n * 2;
        g.assign(tot, vector<Edge>());
        dg.assign(tot, vector<Edge>());
        memset(ed, 0, sizeof(ed));
        memset(vis, 0,sizeof(vis));
        memset(ins, 0,sizeof(ins));
        for (int i = 0; i < m; i++) {
            int u, v, w;
            cin >> u >> v >> w;
            u--;
            v--;
            g[u].push_back({v, w, i});
            g[v].push_back({u, w, i});
        }
        memset(ma,-1,sizeof(ma));
        memset(ps,0,sizeof(ps));
        bool ret = true;
        for (int i = 0; i < n; i++) {
            memset(vis, 0,sizeof(vis));
            memset(ins, 0,sizeof(ins));
            if (!dfs(i)) {
                ret = false;
                break;
            }
        }
        if (!ret) {
            cout << "-1\n";
            continue;
        }
        int tre = 0;
        for (int u = n; u < tot; u++) {
            for (auto& it : g[u]) {
                int v = it.to;
                if (ma[u] == v) {
                    tre += it.val;
                    ed[it.id] = true;
                    dg[v].push_back({u, it.val, it.id});
                } else {
                    ed[it.id] = false;
                    dg[u].push_back({v, it.val, it.id});
                }
            }
        }
        if (tre % 2 == 1) {
            mfound = false;
            for (int i = 0; i < tot && !mfound; i++) {
                memset(vis, 0,sizeof(vis));
                memset(ins, 0,sizeof(ins));
                ps[i] = 0;
                while (!no.empty()) no.pop();
                no.push({i, -1});
                ins[i] = true;
                func(i);
            }
            if (!mfound) {
                cout << "-1\n";
                continue;
            }
        }
        for (int i = 0; i < m; i++) {
            if (ed[i]) {
                cout << i + 1 << ' ';
            }
        }
        cout << '\n';
    }
    return 0;
}
```
这题代码不好调，~~所以我借助了科技的力量~~  要注意多测清空和找环逻辑，谢谢观看
