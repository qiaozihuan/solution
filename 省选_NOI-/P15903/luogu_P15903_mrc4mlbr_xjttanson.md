# P15903 题解
## 思路
把每个空格子想成“空座位”，每个多出来的石子想成“站着的同学”。目标是把站着的同学安排到空座位上，每格一人。

如果同学和空座位在同一行或同一列，他只需走 $1$ 步；否则要先走到同行（或同列）的中转格，再走到空座位，共 $2$ 步。

设空格有 $Z$ 个。每个空格至少需要 $1$ 步，所以基础是 $Z$ 步。如果某次配对需要 $2$ 步，就多花 $1$ 步。因此：

$Z+(Z−MAX1)=2Z−MAX1$

$"MAX1"$ 可以这样算：每个多出的石子连向它所在的行和列，行/列再连向该行/列的空格，跑最大流，得到最多能安排多少对同行或同列的配对。

最后输出
$2Z−$ 最大流 即可。
## AC Code
```cpp
#include <bits/stdc++.h>
using namespace std;
const int INF = 1e9;
struct Dinic {
    struct Edge { int to, rev, cap; };
    int n;
    vector<vector<Edge>> g;
    vector<int> level, iter;
    Dinic(int n) : n(n), g(n), level(n), iter(n) {}
    void add_edge(int from, int to, int cap) {
        g[from].push_back({to, (int)g[to].size(), cap});
        g[to].push_back({from, (int)g[from].size() - 1, 0});
    }
    void bfs(int s) {
        fill(level.begin(), level.end(), -1);
        queue<int> q;
        level[s] = 0;
        q.push(s);
        while (!q.empty()) {
            int v = q.front(); q.pop();
            for (auto &e : g[v]) {
                if (e.cap > 0 && level[e.to] < 0) {
                    level[e.to] = level[v] + 1;
                    q.push(e.to);
                }
            }
        }
    }
    int dfs(int v, int t, int f) {
        if (v == t) return f;
        for (int &i = iter[v]; i < (int)g[v].size(); i++) {
            Edge &e = g[v][i];
            if (e.cap > 0 && level[v] < level[e.to]) {
                int d = dfs(e.to, t, min(f, e.cap));
                if (d > 0) {
                    e.cap -= d;
                    g[e.to][e.rev].cap += d;
                    return d;
                }
            }
        }
        return 0;
    }
    int max_flow(int s, int t) {
        int flow = 0;
        while (true) {
            bfs(s);
            if (level[t] < 0) break;
            fill(iter.begin(), iter.end(), 0);
            int f;
            while ((f = dfs(s, t, INF)) > 0) flow += f;
        }
        return flow;
    }
};
int main() {
    int n;
    cin >> n;
    vector<vector<int>> a(n, vector<int>(n));
    vector<int> row_sum(n, 0), col_sum(n, 0);
    int Z = 0;
    for (int i = 0; i < n; i++) {
        for (int j = 0; j < n; j++) {
            cin >> a[i][j];
            row_sum[i] += a[i][j];
            col_sum[j] += a[i][j];
            if (a[i][j] == 0) Z++;
        }
    }
    if (Z == 0) {
        cout << 0 << '\n';
        return 0;
    }
    struct Group { int i, j, u; };
    vector<Group> groups;
    for (int i = 0; i < n; i++)
        for (int j = 0; j < n; j++)
            if (a[i][j] > 1)
                groups.push_back({i, j, a[i][j] - 1});
    int G = groups.size();
    int S = 0;
    int T = G + 2 * n + Z + 1;
    int empty_start = G + 2 * n + 1;
    int empty_cnt = 0;
    vector<vector<int>> empty_id(n, vector<int>(n, -1));
    for (int i = 0; i < n; i++) {
        for (int j = 0; j < n; j++) {
            if (a[i][j] == 0) {
                empty_id[i][j] = empty_start + empty_cnt++;
            }
        }
    }
    Dinic din(T + 1);
    for (int idx = 0; idx < G; idx++) {
        auto [i, j, u] = groups[idx];
        int gnode = 1 + idx;
        din.add_edge(S, gnode, u);
        din.add_edge(gnode, G + 1 + i, INF);
        din.add_edge(gnode, G + n + 1 + j, INF);
    }
    for (int i = 0; i < n; i++) {
        for (int j = 0; j < n; j++) {
            if (a[i][j] == 0) {
                int sp = empty_id[i][j];
                din.add_edge(G + 1 + i, sp, INF);
                din.add_edge(G + n + 1 + j, sp, INF);
                din.add_edge(sp, T, 1);
            }
        }
    }
    int M = din.max_flow(S, T);
    long long ans = 2LL * Z - M;
    cout << ans << '\n';
    return 0;
}
```
你以为结束了吗？
## 更短的代码（挑战全网最短26行）
```cpp
#include<bits/stdc++.h>
#define I 1e9
#define A(u,v,c) (g[u].push_back({v,cp.size()}),cp.push_back(c),g[v].push_back({u,cp.size()}),cp.push_back(0))
using namespace std;
int n,S,T,Z,G;
vector<vector<pair<int,int>>>g;
vector<int>cp,lv,it;
int dfs(int v,int f){if(v==T)return f;for(int&i=it[v];i<g[v].size();i++){auto[to,id]=g[v][i];if(cp[id]&&lv[to]==lv[v]+1){int d=dfs(to,min(f,cp[id]));if(d)return cp[id]-=d,cp[id^1]+=d,d;}}return 0;}
int main(){
    cin>>n;
    vector<tuple<int,int,int>>X,Y;
    for(int i=0;i<n;i++)for(int j=0;j<n;j++){int x;cin>>x;if(!x)Z++,Y.push_back({i,j,0});else if(x>1)X.push_back({i,j,x-1});}
    if(!Z)return puts("0"),0;
    G=X.size();int E=Y.size(),M=0,f,R=G+1,C=G+n+1,E0=G+2*n+1;
    T=E0+E;g.resize(T+1);lv.resize(T+1);it.resize(T+1);
    for(int k=0;k<G;k++){auto[i,j,u]=X[k];A(0,k+1,u);A(k+1,R+i,I);A(k+1,C+j,I);}
    for(int k=0;k<E;k++){auto[i,j,_]=Y[k];A(R+i,E0+k,I);A(C+j,E0+k,I);A(E0+k,T,1);}
    while(1){
        lv.assign(T+1,-1);lv[0]=0;queue<int>q;q.push(0);
        for(int v;!q.empty();q.pop()){v=q.front();for(auto[to,id]:g[v])if(cp[id]&&lv[to]<0)lv[to]=lv[v]+1,q.push(to);}
        if(lv[T]<0)break;
        it.assign(T+1,0);
        while((f=dfs(0,I))>0)M+=f;
    }
    cout<<2*Z-M;
}
```
~~卷不动了~~
