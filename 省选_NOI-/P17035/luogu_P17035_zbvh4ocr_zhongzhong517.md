这是一道经典的 Ad-hoc 题。

首先，随便枚举一条路径，DFS 遍历过为 $A$，没遍历过的为 $B$，那么必定能选出一条路径能使得 $A$ 和 $B$ 大小相等。

所以 DFS 遍历一遍，遍历到一个点从 $A$ 中移到 $P$，遍历完一个点从 $P$ 中移到 $B$，当 $A$ 和 $B$ 大小相等时就输出答案即可。

```cpp
#include <bits/stdc++.h>
using namespace std;
int c, t, flag;
set<int> a, b;
vector<int> p;
vector<int> g[200005];
bool vis[200005];
void dfs(int x, int fa){
	if(vis[x]) return;
	vis[x] = 1;
    if(flag) return;
    a.erase(x);
    p.push_back(x);
    if(a.size() == b.size()){
        cout << p.size() << " " << a.size() << "\n";
        for(auto i : p) cout << i << " ";
        cout << "\n";
        for(auto i : a) cout << i << " ";
        cout << "\n";
        for(auto i : b) cout << i << " ";
        flag = 1;
        return;
    }
    for(auto i : g[x]){
        if(i == fa) continue;
        dfs(i, x);
    }
    p.pop_back();
    b.insert(x);
    if(a.size() == b.size()){
        cout << p.size() << " " << a.size() << "\n";
        for(auto i : p) cout << i << " ";
        cout << "\n";
        for(auto i : a) cout << i << " ";
        cout << "\n";
        for(auto i : b) cout << i << " ";
        flag = 1;
        return;
    }
}
int main(){
    cin.tie(0) -> sync_with_stdio(0);
    cin >> c >> t;
    for(int i = 1; i <= t; i++){
        int a, b;
        cin >> a >> b;
        g[a].push_back(b);
        g[b].push_back(a);
    }
    for(int i = 1; i <= c; i++) a.insert(i);
    dfs(1, 0);
    return 0;
}
```
