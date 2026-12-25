模拟赛遇到了，后来时间不够没时间想出最后一步了，可惜了。

先考虑求一个排名的值。

建出小根笛卡尔树后，每一个区间的高度就是第一个包含该区间子树的根，反过来，对于一个树上的点，以他权值为高的矩形左右端分别在他的左右儿子中。

排名求值考虑二分，在固定高度且知道向左和向右最远可以延伸多远后，容易用等差数列求和以及分讨 $O(1)$ 算出跨越某个节点的区间中面积小于某个值的区间个数。于是可以总共 $O(n\log nV)$ 求出 $A_L$ 的答案了。

接下来考虑知道 $A_L$ 后，如何一直求到 $A_R$。对于一个节点，跨越他长度为 $len$ 的区间的排名一定是早于 $len+1$ 的。于是可以考虑类似超级钢琴那样，在 $len$ 全部被计算完后，再去考虑 $len+1$。

实现时就维护一个小根堆，堆里存着每个节点目前排名大于当前扫到位置的 $len$ 最小的区间权值以及个数，按照权值从小往大取，取到之后再把 $len+1$ 的推入堆中。

~~作者不会线性建笛卡尔树~~。
```cpp
const int N = 3e5 + 5, K = 20;
int n, a[N], st[K][N], C, pos[N], ls[N], rs[N], sz[N], L, R;
int low(int u, int v){
  return a[u] < a[v] ? u : v;
}
int query(int l, int r){
  int lg = __lg(r - l + 1);
  return low(st[lg][l], st[lg][r - (1 << lg) + 1]);
}
vector <tuple <int, int, int>> vec;
int build(int l, int r){
  if (l > r) return 0;
  int p = ++ C;
  pos[p] = query(l, r), sz[p] = 1;
  ls[p] = build(l, pos[p] - 1), rs[p] = build(pos[p] + 1, r);
  sz[p] += sz[ls[p]] + sz[rs[p]];
  vec.pb(a[pos[p]], pos[p] - l + 1, r - pos[p] + 1);
  return p;
}
int S(int x){
  return (1 + x) * x / 2;
}
int culnumber(int len, int l, int r){
  if (l > r) swap(l, r);
  if (len <= l) return len;
  if (len <= r) return l;
  return max(l + r - 1 - len + 1, 0ll);
}
priority_queue <tuple <int, int, int, int>, vector <tuple <int, int, int, int>>, greater <tuple <int, int, int, int>>> q;
int check(int mid, int flag = 0){
  int ret = 0;
  for (auto [w, l, r] : vec){
    if (l > r) swap(l, r);
    int cnt = mid / w;
    if (cnt <= l) ret += S(cnt);
    else if (cnt <= r){
      ret += S(l);
      ret += (cnt - l) * l;
    }else{
      ret += S(l);
      ret += (r - l) * l;
      ret += S(l - 1) - S(max(l - (cnt - r) - 1, 0ll));
    }
    if (flag && culnumber(cnt + 1, l, r)) q.push({w * (cnt + 1), cnt + 1, l, r});
  }
  return ret;
}
int cul(int x){
  int l = 1, r = 3e14, ans = -1;
  while (l <= r){
    int mid = (l + r) >> 1;
    if (check(mid) >= x) ans = mid, r = mid - 1;
    else l = mid + 1;
  }
  return ans;
}
void solve(){
  cin >> n;
  for (int i = 1; i <= n; i ++)
    cin >> a[i], st[0][i] = i;
  cin >> L >> R;
  for (int k = 1; k < K; k ++) for (int i = 1; i + (1 << k) - 1 <= n; i ++)
    st[k][i] = low(st[k - 1][i], st[k - 1][i + (1 << (k - 1))]);
  build(1, n);
  int aL = cul(L);
  int cnt = check(aL, 1);
  for (int i = L; i <= R; i ++){
    if (i > cnt){
      auto [v, len, l, r] = q.top(); q.pop();
      aL = v, cnt += culnumber(len, l, r);
      if (culnumber(len + 1, l, r)) q.push({v / len * (len + 1), len + 1, l, r});
    }
    cout << aL << " \n"[i == R];
  }
}
```
