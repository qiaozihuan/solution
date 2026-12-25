先抽象一下題目的限制條件：
- 同色的只能選一個。
- 假設答案是樹上包含樹根的連通塊，對於每個節點選了就必須選其父親。

這不就是經典的 2-SAT 問題嗎？

但是問題是，樹根不知道，反正每種顏色都只有兩個數，所以隨便選一種顏色，以這兩個數為根每個都跑一遍就做完了。

代碼：
```cpp
#include <bits/stdc++.h>
using namespace std;
int n, tot, id, c[400005], dfn[400005], low[400005], scc[400005], sz[400005], f[400005];
vector<int> v[400005], g[400005], t[400005];
bool inst[400005];
stack<int> st;
void dfs(int x, int fa){
    if(fa){
        g[fa + 2 * n].push_back(x + 2 * n);
        g[x].push_back(fa);
    }
    for(auto i : t[x]){
        if(i == fa) continue;
        dfs(i, x);
    }
}
void tarjan(int x){
    dfn[x] = low[x] = ++tot;
    inst[x] = 1;
    st.push(x);
    for(auto i : g[x]){
        if(!dfn[i]){
            tarjan(i);
            low[x] = min(low[x], low[i]);
        }
        else if(inst[i]) low[x] = min(low[x], dfn[i]);
    }
    if(dfn[x] == low[x]){
        id++;
        while(1){
            int t = st.top();
            st.pop();
            scc[t] = id;
            inst[t] = 0;
            sz[id]++;
            if(t == x) break;
        }
    }
}
int main(){
    int T;
    cin >> T;
    while(T--){
        tot = id = 0;
        while(!st.empty()) st.pop();
        for(int i = 1; i <= 4 * n; i++){
            g[i].clear(), v[i].clear(), t[i].clear();
            dfn[i] = low[i] = scc[i] = sz[i] = inst[i] = 0;
        }
        cin >> n;
        for(int i = 1; i <= 2 * n; i++){
            cin >> c[i];
            v[c[i]].push_back(i);
        }
        for(int i = 1; i <= n; i++){
            g[v[i][0]].push_back(v[i][1] + 2 * n);
            g[v[i][1]].push_back(v[i][0] + 2 * n);
            g[v[i][0] + 2 * n].push_back(v[i][1]);
            g[v[i][1] + 2 * n].push_back(v[i][0]);
        }
        for(int i = 1; i < 2 * n; i++){
            int u, v;
            cin >> u >> v;
            t[u].push_back(v);
            t[v].push_back(u);
        }
        dfs(v[1][0], 0);
        for(int i = 1; i <= 4 * n; i++){
            if(!dfn[i]) tarjan(i);
        }
        bool flag = 1;
        vector<int> ans;
        for(int i = 1; i <= 2 * n; i++){
            if(scc[i] == scc[i + 2 * n]){
                flag = 0;
                break;
            }
            if(scc[i] < scc[i + 2 * n]) ans.push_back(i);
        }
        if(flag){
            for(auto i : ans) cout << i << " ";
            cout << "\n";
            continue;
        }
        for(int i = 1; i <= 4 * n; i++) g[i].clear();
        for(int i = 1; i <= n; i++){
            g[v[i][0]].push_back(v[i][1] + 2 * n);
            g[v[i][1]].push_back(v[i][0] + 2 * n);
            g[v[i][0] + 2 * n].push_back(v[i][1]);
            g[v[i][1] + 2 * n].push_back(v[i][0]);
        }
        dfs(v[1][1], 0);
        tot = id = 0;
        while(!st.empty()) st.pop();
        for(int i= 1; i <= 4 * n; i++) dfn[i] = low[i] = sz[i] = scc[i] = inst[i] = 0;
        for(int i = 1; i <= 4 * n; i++){
            if(!dfn[i]) tarjan(i);
        }
        flag = 1;
        ans.clear();
        memset(f, 0, sizeof f);
        for(int i = 1; i <= 2 * n; i++){
            if(scc[i] == scc[i + 2 * n]){
                flag = 0;
                break;
            }
            if(scc[i] < scc[i + 2 * n]) ans.push_back(i);
        }
        if(flag){
            for(auto i : ans) cout << i << " ";
            cout << "\n";
            continue;
        }
        cout << "-1\n";
    }
    return 0;
}
```
