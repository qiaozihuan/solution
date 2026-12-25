小清新构造题。

先不考虑颜色，那显然是走一条哈密顿路径。若有颜色，我们不妨也大胆猜测也是哈密顿路径。

增量构建，对于以 $i$ 为起点的当前路径 $\mathcal P$，考虑加入点 $u$（$u \notin \mathcal P$）进行调整。分类讨论：

+ $\mathcal P$ 中无相邻的异色边，此时直接将 $u$ 加入，不影响。
+ 否则，这对异色边（不妨设为 $(p,q)$ 和 $(q,r)$）将 $\mathcal P$ 分为前后两部分，分界点为 $q$。那么有如下插入策略：
    - 若 $(q,u)$ 和 $(p,q)$ 同色，那么将 $u$ 插在 $q$ 后，并将 $(q,r)$ 改为 $(u,r)$。那么无论 $(u,r)$ 的颜色如何，都只会有且仅有一对异色边。
    - 否则，$(q,u)$ 肯定和 $(q,r)$ 同色，仿照上述情况，将 $u$ 插在 $q$ 前，$(p,q)$ 改为 $(p,u)$。此时 $(p,u)$ 并不会影响合法性。

所以我们总可以通过调整使得至多一组相邻异色边，使用链表维护，同时动态更新一下分界点 $q$ 即可。时间复杂度 $O(n^2)$。

:::info[code]
```cpp
#include<bits/stdc++.h>

using namespace std;

using ll = long long;
using pii = pair<int, int>;

const int MAXN = 2e3 + 5;

int n, pre[MAXN], nxt[MAXN];
char c[MAXN][MAXN];

int main(){ 
  ios::sync_with_stdio(0), cin.tie(0), cout.tie(0);
  cin >> n;
  for(int i = 2; i <= n; i++){
    for(int j = 1; j < i; j++){
      cin >> c[i][j];
      c[j][i] = c[i][j];
    }
  }
  for(int i = 1; i <= n; i++){
    int p = 0, ed = i;
    for(int u = 1; u <= n; u++) pre[u] = nxt[u] = 0;
    for(int u = 1; u <= n; u++){
      if(u == i) continue;
      if(!pre[p]) p = ed;    
      if(p == ed){
        if(pre[ed] && c[pre[ed]][ed] != c[ed][u]) p = ed;
        else p = u;
        pre[u] = ed, nxt[ed] = u;
        ed = u;
      }else if(c[pre[p]][p] == c[p][u]){
        pre[u] = p, nxt[u] = nxt[p];
        pre[nxt[p]] = u;
        nxt[p] = u;
        if(c[pre[u]][u] != c[u][nxt[u]]) p = u;
        else p = nxt[u];
      }else{
        pre[u] = pre[p], nxt[u] = p;
        if(pre[p]) nxt[pre[p]] = u;
        pre[p] = u;
        if(c[pre[u]][u] != c[u][nxt[u]]) p = u;
        else p = pre[u];
      }
    }
    vector<int> ans;
    for(; ed; ans.push_back(ed), ed = pre[ed]);
    reverse(ans.begin(), ans.end());
    cout << ans.size() << '\n';
    for(int u : ans) cout << u << ' ';
    cout << '\n';
  }
  return 0;
}
```

:::
