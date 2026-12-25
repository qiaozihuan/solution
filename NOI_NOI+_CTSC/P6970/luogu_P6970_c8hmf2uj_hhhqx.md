先求哪些状态是平局的。

- 如果当前操作的人希望平局，只有在出边都不平局时才不平局。如果当前操作的人不希望平局，只要有任意一条出边不平局就不平局。
- 从出度为 $0$ 的状态开始 BFS 即可，BFS 到的都是不平局的状态，没 BFS 到的就是平局的状态。

再来求出剩下的状态是胜还是败。

- 把平局的点忽略掉，在剩下的图中就是个普通博弈 dp。
- 但是注意到有一些状态没转移到，https://www.luogu.com.cn/article/w3azbuko 中说的很清楚，就是一个状态如果某一步是走向必败点，显然普通博弈 dp 是无法转移到的，所以那些没转移到的状态就是必败的。

全局两次 BFS 即可。具体细节还不懂的可以看我代码，我的代码大概率写得很好理解。

参考题解：https://www.luogu.com.cn/article/wwb17czc & https://www.luogu.com.cn/article/w3azbuko （我觉得 https://www.luogu.com.cn/article/v1ene12n 这篇题解过于抽象了，看上去做法本质上没有区别，看懂了的老哥能解释一下吗）

```cpp
#include <bits/stdc++.h>

using namespace std;
using LL = long long;
using PII = pair<int, int>;

const int MAXN = 1e6 + 3;

int n, m;
int f1[MAXN][2], f2[MAXN][2], deg[MAXN][2];
vector<int> eg[MAXN], reg[MAXN];

// 标号 0-希望的人现在操作 1-不希望平局的人现在操作
// f1 0-平局 1-不平局
// f2 0-必输 1-必胜

int main(){
  ios::sync_with_stdio(0), cin.tie(0);
  cin >> n >> m;
  for(int i = 1, a, b; i <= m; i++){
    cin >> a >> b;
    eg[a].push_back(b), reg[b].push_back(a), deg[a][0]++, deg[a][1]++;
  }
  queue<PII> que;
  for(int i = 1; i <= n; i++){
    if(deg[i][0] == 0){
      f1[i][0] = f1[i][1] = 1, que.push({i, 0}), que.push({i, 1});
    }else{
      f1[i][0] = f1[i][1] = 0;
    }
  }
  while(!que.empty()){
    PII p = que.front();
    que.pop();
    for(int nxt : reg[p.first]){
      if(f1[nxt][p.second^1]) continue;
      if(p.second == 1){
        deg[nxt][0]--;
        if(deg[nxt][0] == 0) f1[nxt][p.second^1] = 1, que.push({nxt, p.second^1});
      }else{
        f1[nxt][p.second^1] = 1, que.push({nxt, p.second^1});
      }
    }
  }
  for(int i = 1; i <= n; i++){
    deg[i][0] = deg[i][1] = eg[i].size();
    for(int nxt : eg[i]){
      if(!f1[nxt][0]) deg[i][1]--;
      if(!f1[nxt][1]) deg[i][0]--;
    }
  }
  while(!que.empty()) que.pop();
  for(int i = 1; i <= n; i++){
    f2[i][0] = f2[i][1] = -1;
    if(deg[i][0] == 0) f2[i][0] = 0, que.push({i, 0});
    if(deg[i][1] == 0) f2[i][1] = 0, que.push({i, 1});
  }
  while(!que.empty()){
    PII p = que.front();
    que.pop();
    if(!f1[p.first][p.second]) continue;
    for(int nxt : reg[p.first]){
      if(!f1[nxt][p.second^1] || f2[nxt][p.second^1] != -1) continue;
      if(f2[p.first][p.second] == 0){
        f2[nxt][p.second^1] = 1, que.push({nxt, p.second^1});
      }else{
        deg[nxt][p.second^1]--;
        if(!deg[nxt][p.second^1]) f2[nxt][p.second^1] = 0, que.push({nxt, p.second^1});
      }
    }
  }
  for(int i = 1; i <= n; i++){
    if(f1[i][0] && f2[i][0] == -1) f2[i][0] = 1;
    if(f1[i][1] && f2[i][1] == -1) f2[i][1] = 0;
  }
  for(int i = 1; i <= n; i++){
    cout << (!f1[i][0] ? "D" : (f2[i][0] ? "W" : "L"));
  }
  cout << "\n";
  for(int i = 1; i <= n; i++){
    cout << (!f1[i][1] ? "D" : (f2[i][1] ? "W" : "L"));
  }
  cout << "\n";
  return 0;
}
```
