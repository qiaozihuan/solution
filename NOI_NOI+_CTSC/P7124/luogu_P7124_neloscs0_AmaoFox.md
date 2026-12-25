看到子树，很快啊，上来就是 dfn 序。相信大家都知道，一个点 $x$ 的子树的编号区间是 $[dfn_x,dfn_x+sz_x)$。那么也就是说，我们需要让集合里面包括 $[1,dfn_x)\bigcup[dfn_x+sz_x,N]$，然后这个时候就可以进行操作 $3$ 了。

我们考虑进行分治。我们令当前的分治区间是 $[l,r]$，中间点是 $mid$。  
我们知道对于任意两个点，他们的子树不是相离就是包含。  
所以，对于所有 $mid$ 落在 $[dfn_x,dfn_x+sz_x)$ 内的 $x$，它们的 $dfn_x$ 增加则 $dfn_x+sz_x$ 就一定会减小。于是，这些区间是可以在 $O(N)$ 的时间复杂度内解决的。

接下来，我们考虑，如果把 $(mid,r]$ 全部丢到集合里面，对左边进行分治，那么左半边就是一个完全相同但规模减半的子问题；右边也是一样。所以每一层递归的操作数都是 $O(N)$ 的，总共操作数就是 $O(N\log N)$ 的了。

``` cpp
#include <bits/stdc++.h>
#define int long long

using namespace std;

const int N = 100005;

int n;
int last[N];
int dfncnt, tol[N];
vector<int> g[N];
vector<pair<int, int> > vtk;

void solve(vector<pair<int, int> > p, int l, int r) {
  if (!p.size()) {
    return;
  }
  if (l == r) {
    cout << '=' << tol[l];
    return;
  }
  int mid = (l + r) / 2;
  vector<pair<int, int> > lson, rson;
  lson.clear(), rson.clear();
  int lp = l - 1, rp = r + 1;
  for (auto x : p) {
    if (x.second <= mid) {
      lson.push_back(x);
    } else if (mid < x.first) {
      rson.push_back(x);
    } else {
      while (lp < x.first - 1) {
        lp++;
        cout << '+' << tol[lp];
      }
      while (rp > x.second + 1) {
        rp--;
        cout << '+' << tol[rp];
      }
      cout << '=' << tol[x.first];
    }
  }
  for (int i = 1; i <= lp - l + r - rp + 2; i++) {
    cout << '-';
  }
  for (int i = mid + 1; i <= r; i++) {
    cout << '+' << tol[i];
  }
  solve(lson, l, mid);
  for (int i = mid + 1; i <= r; i++) {
    cout << '-';
  }
  for (int i = l; i <= mid; i++) {
    cout << '+' << tol[i];
  }
  solve(rson, mid + 1, r);
  for (int i = l; i <= mid; i++) {
    cout << '-';
  }
}

void dfs(int x) {
  dfncnt++;
  int dfn = dfncnt;
  tol[dfncnt] = x;
  for (int v : g[x]) {
    dfs(v);
  }
  vtk.push_back({dfn, dfncnt});
}

signed main() {
  ios::sync_with_stdio(0);
  cin.tie(0), cout.tie(0);
  while (cin >> n) {
    dfncnt = 0;
    vtk.clear();
    for (int i = 1; i <= n; i++) {
      last[i] = 0;
      g[i].clear();
    }
    for (int u, v = 2; v <= n; v++) {
      cin >> u;
      g[u].push_back(v);
    }
    dfs(1);
    reverse(vtk.begin(), vtk.end());
    solve(vtk, 1, n);
    cout << "!\n";
  }
  return 0;
}
```

最后是 Ynoi 祖传环节，猜名字。我一开始猜这个名字是 Supplementary Tree for Candidate Masters，表示这是一个给 CM 做的树上补集问题，然而最后我不会。
