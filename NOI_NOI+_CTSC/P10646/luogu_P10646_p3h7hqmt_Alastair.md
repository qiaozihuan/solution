考虑在构造答案时依次加单词，那么每次加单词前后面的 $k$ 个单词都是确定的，只有最后一个单词是不确定的，然后由于只有最后一个单词是不确定的，那么当这个单词确定后，后面这长度为 $k + 1$ 的后缀在原句中的出现次数也是确定的，如果质量能够大于 $0$，则在构造后的答案中每个长为 $k$ 的子串都是原句中长为 $k$ 的子串，将这些子串抽象成一个点，将每次加单词后，旧后缀长度为 $k$ 的子串到新后缀长度为 $k$ 的子串看作是一条边，由于新后缀的已经确定，我们就能确定这个后缀在原句中的出现次数，把这个出现次数看作这边的边权。

用哈希把子串抽象成点。

那么在原有的句子上再添 $m_i$ 个单词，可以抽象为找一条从起点走 $m_i$ 条边的路径。

可以对于每次询问，考虑二分答案，检查答案是只能选择图上边权大于等于当前答案的边，看从起点走出是否能找出一条从起点走 $m_i$ 条边的路径，输出方案记一下是从哪里转移而来，如果出现环了，那么这些点的最长路就是极大值，由于在环上的每条边的两个点都没有被拓扑完，根据这条性质可以方便地记录环的转移。

观察到边权总和是 $O(n)$ 级别，那么不同边权的数量至多有 $O(\sqrt n)$，那么我们就不需要二分答案了，每次从大到小处理每种边权，加入这种边权的边，加入这种边后拓扑排序，对于还未确定答案的查询，看这次加边后是否能使确定答案，如果可以根据最优转移构造答案。

时间复杂度：$O((n + q) \sqrt{n})$。

注意：这题有点卡哈希，模数要设好点。

代码如下：

```cpp
#include<bits/stdc++.h>

using namespace std;
using ll = long long;
using pir = pair<int, int>;

const int N = 5e5 + 5;
const long long mod = 1e18 + 3;
const int bna = 97;

vector<ll> tmp;
vector<pir> road, rd[N];
string in, kf[N], str[N];
vector<int> g[N], ans[N];
__int128 power[N << 1], sum[N][2];
int n, k, q, len, head, tail, Tlen, T[N], m[N], w[N], id[N], d[N], p[N], dp[N], que[N];

inline ll get(int l, int r){
  return (sum[r][1] - sum[l - 1][1] * power[sum[r][0] - sum[l - 1][0]] % mod + mod) % mod;
}

inline int getid(const vector<ll> &v, ll x){
  return lower_bound(v.begin(), v.end(), x) - v.begin() + 1;
}

inline bool check(const vector<ll> &v, ll x){
  auto it = lower_bound(v.begin(), v.end(), x);
  if(it == v.end()) return 0;
  if(*it != x) return 0;
  return 1;
}

void topo(int x){
  for(int i = 1; i <= len; i++){
    p[i] = 0, dp[i] = 0, d[i] = 0;
  }
  for(int i = 1; i <= len; i++){
    for(int v : g[i]){
      d[v]++;
    }
  }
  head = 1, tail = 0;
  for(int i = 1; i <= len; i++){
    if(!d[i]){
      que[++tail] = i;
    }
  }
  while(head <= tail){
    int q = que[head++];
    for(int v : g[q]){
      if(d[v]){
        d[v]--;
        if(!d[v]) que[++tail] = v;
        if(dp[q] + 1 > dp[v]){
          dp[v] = dp[q] + 1;
          p[v] = q;
        }
      }
    }
  }
  for(int i = 1; i <= len; i++){
    if(d[i]){
      for(int v : g[i]){
        if(d[v]){
          p[v] = i;
        }
      }
      dp[i] = N;
    }
  }
  for(int i = 1; i <= Tlen; i++){
    int u = T[i];
    if(!ans[u].empty()) continue;
    if(dp[id[u]] >= m[u]){
      int ks = p[id[u]];
      for(int j = 1; j <= m[u]; j++, ks = p[ks]){
        ans[u].push_back(ks);
      }
    }
  }
}

int read(){
  int x = 0;
  char ch = getchar_unlocked();
  for(; ch < '0' || ch > '9'; ch = getchar_unlocked());
  for(; ch >= '0' && ch <= '9'; ch = getchar_unlocked()){
    x = (x << 3) + (x << 1) + ch - '0';
  }
  return x;
}

int main(){
  ios::sync_with_stdio(0), cin.tie(0);
  //cin >> n >> k;
  n = read(), k = read();
  power[0] = 1;
  for(int i = 1; i <= 2 * (N - 5); i++) power[i] = power[i - 1] * bna % mod;
  for(int i = 1; i <= n; i++){
    char ch = getchar_unlocked();
    for(; ch < 'a' || ch > 'z'; ch = getchar_unlocked());
    sum[i][1] = sum[i - 1][1], sum[i][0] = sum[i - 1][0];
    for(; ch >= 'a' && ch <= 'z'; ch = getchar_unlocked()){
      sum[i][1] = (sum[i][1] * bna + int(ch - 'a' + 1)) % mod;
      sum[i][0]++;
      str[i] += ch;
    }
    sum[i][1] = (sum[i][1] * bna + bna - 1) % mod;
    sum[i][0]++;
  }
  for(int i = 1; i <= n - k + 1; i++){
    tmp.push_back(get(i, i + k - 1));
  }
  sort(tmp.begin(), tmp.end());
  for(int i = 1; i <= n - k; i++){
    road.push_back({getid(tmp, get(i, i + k - 1)), getid(tmp, get(i + 1, i + k))});
  }
  for(int i = k; i <= n; i++){
    kf[getid(tmp, get(i - k + 1, i))] = str[i];
  }
  len = tmp.size();
  sort(road.begin(), road.end());
  int now = 0;
  for(int i = 0; i < road.size(); i++){
    if(!i || road[i].first != road[i - 1].first || road[i].second != road[i - 1].second){
      rd[1].push_back({road[i].first, road[i].second});
      now = 1;
    }
    else{
      rd[now].pop_back();
      rd[now + 1].push_back({road[i].first, road[i].second});
      now++;
    }
  }
  //cin >> q;
  q = read();
  for(int i = 1; i <= q; i++){
    //cin >> m[i];
    m[i] = read();
    __int128 sum = 0;
    for(int j = 1; j <= k; j++){
      //cin >> in;
      char ch = getchar_unlocked();
      for(; ch < 'a' || ch > 'z'; ch = getchar_unlocked());
      for(; ch >= 'a' && ch <= 'z'; ch = getchar_unlocked()){
        sum = (sum * bna + int(ch - 'a' + 1)) % mod;
      }
      sum = (sum * bna + bna - 1) % mod;
    }
    if(check(tmp, sum)){
      id[i] = getid(tmp, sum);
      T[++Tlen] = i;
    }
  }
  //cout << id[1] << ' ' << kf[2] << '\n';
  for(int i = n; i >= 1; i--){
    for(pir v : rd[i]){
      g[v.second].push_back(v.first);
      //cout << v.first << ' ' << v.second << '\n';
    }
    if(!rd[i].empty()) topo(i);
  }
  for(int i = 1; i <= q; i++){
    if(ans[i].size() != m[i]){
      for(int j = 1; j <= m[i]; j++) ans[i].push_back(1);
    }
    for(int v : ans[i]) cout << kf[v] << ' ';
    cout << '\n';
  }
  return 0;
}
```
