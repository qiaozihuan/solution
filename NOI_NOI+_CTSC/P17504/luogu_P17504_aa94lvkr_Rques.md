放在模拟考 T2 了，考时分讨想到了但是不会 AC 自动机，暴力还打挂了 qwq。

## Statement
从给出的模式串中选出 $s_i,s_j(i<j)$，满足 $|s_i| \le |s_j|$，求 $s_i+s_j$ 的 border 数量（border 可以等于整个串自身）。

## Solution
直接对所有拼接结果处理是困难的，但它只由两个串组成，所以按 border 长度 $x$ 和中点的位置分成三类看。

以下称 $s_i$ 与 $s_j$ 的分界点为中点。下面说的“前缀/后缀超过中点”，都是指这个 border 的前缀/后缀长度超过中点。

### SIT A
前缀、后缀都不超过中点，即 $x\le |s_i|$。

这是最好处理的情况。从后往前扫，当前串当作 $s_i$，已经扫过的串当作 $s_j$：枚举当前串的前缀，统计它和多少个已扫过串的后缀相同；统计完再把当前串的所有后缀丢进 map。用字符串哈希 + map 即可。

### SIT B
前缀超过中点，后缀仍不超过中点，即 $|s_i|< x\le |s_j|$。

画图发现，其实就是 $s_j$ 的一个 border，前面加上 $s_i$。于是固定 $s_j$，枚举它的 border 长度 $b$（$b<|s_j|$）。去掉公共后缀后，$s_j$ 剩下 $s_j[1:|s_j|-b]$，需要找有哪些 $s_i$ 是这一段的后缀。找到几个就贡献几个组合。

判断后缀用 AC 自动机：对 $s_i$ 建 AC 自动机，建出 fail 树。一个串是另一段的后缀，等价于它的结尾节点在对方结尾节点的 fail 子树里。用 dfs 序把子树转成区间，树状数组维护区间加、单点查。加入 $s_i$ 时在结尾节点子树加一；查询剩下那段的结尾节点即可。实现细节见代码。

### SIT C
前缀、后缀都超过中点，即 $x>|s_j|$。

还是固定 $s_j$，枚举 $s_j$ 的 border 长度 $b$。去掉这段公共后缀后，$s_j$ 剩下 $u=s_j[1:|s_j|-b]$。这一类里，$u$ 会对应到之前某个 $s_i$ 去掉一段 border 前缀后剩下的后缀，所以仍然用哈希维护之前串的这类后缀，当前串枚举 $b$ 后拿 $u$ 去查。

当 $b=|s_j|$ 时 $u$ 为空，对应 border 就是整个拼接串自身，这时所有更早的 $s_i$ 都贡献 1，直接加上 $i-1$。

## Code
::::success[[Ac Code](https://www.luogu.com.cn/record/310128662)]
```cpp line-numbers
/**
 * @file P17054.cpp
 * @author Rques (linear_allogue@outlook.com)
 * @brief 
 * @version 0.1
 * @date 2026-11-15
 * 
 * @copyright Copyright (c) 2026
 * 
 */
#include<bits/stdc++.h>
using namespace std;
typedef long long ll;
typedef unsigned long long ull;
const int N = 1e6 + 5 , base = 13331 , MOD = 1e9 + 7;
int n , tr[N][26] , fl[N] , cur , dfn[N] , tot , mlen , len[N] , ed[N] , sz[N];
namespace BIT{
  int tr[N];
  int lowbit(int x){return (x & (-x));}
  void update(int i , int k){
    while(i <= tot){
      tr[i] += k;
      i += lowbit(i);
    }
  }
  int query(int x){
    int sum = 0;
    while(x){
      sum += tr[x];
      x -= lowbit(x);
    }
    return sum;
  }
}
string s[N];
vector<int>g[N] , pos[N];
struct HASH{
  size_t operator()(const pair<ull , ll>p)const{
    return hash<ull>()(p.first) ^ (hash<ll>()(p.second) << 1);
  }
};
unordered_map<pair<ull , ll> , int , HASH>mp;
void ins(string x , int id){
  int p = 0;
  pos[id].push_back(p);
  for(int i = 0;i < x.size();i++){
    int now = x[i] - 'a';
    if(!tr[p][now])tr[p][now] = ++cur;
    p = tr[p][now];
    pos[id].push_back(p);
  }
  ed[id] = p;
}
void build(){
  queue<int>q;
  for(int i = 0;i < 26;i++){
    if(tr[0][i])q.push(tr[0][i]);
  }
  while(!q.empty()){
    int t = q.front();
    q.pop();
    for(int i = 0;i < 26;i++){
      int x = tr[t][i];
      if(x)fl[x] = tr[fl[t]][i] , q.push(x);
      else tr[t][i] = tr[fl[t]][i];
    }
  }
}
void dfs(int x){
  dfn[x] = ++tot;
  sz[x] = 1;
  for(int i : g[x])dfs(i) , sz[x] += sz[i];
}
ull b[N];
ll b2[N];
vector<pair<ull , ll> >h[N];
void init(){
  b[0] = b2[0] = 1;
  for(int i = 1;i <= mlen;i++)b[i] = b[i - 1] * base , b2[i] = b2[i - 1] * base % MOD;
  for(int i = 1;i <= n;i++){
    len[i] = s[i].size();
    s[i] = " " + s[i];
    h[i].push_back({0 , 0});
    ull lst = 0;
    ll lst2 = 0;
    for(int j = 1;j <= len[i];j++){
      lst = lst * base + s[i][j];
      lst2 = (lst2 * base % MOD + s[i][j]) % MOD;
      h[i].push_back({lst , lst2});
    }
  }
}
pair<ull , ll> geth(int id , int l , int r){
  ull lst = h[id][r].first - h[id][l - 1].first * b[r - l + 1];
  ll lst2 = (h[id][r].second - h[id][l - 1].second * b2[r - l + 1] % MOD + MOD) % MOD;
  return {lst , lst2};
}
int main(){
  cin.tie(0)->sync_with_stdio(0);
  cin >> n;
  for(int i = 1;i <= n;i++){
    cin >> s[i];
    mlen = max(mlen , (int)s[i].size());
    ins(s[i] , i);
  }
  build();
  for(int i = 1;i <= cur;i++)g[fl[i]].push_back(i);
  dfs(0);
  init();
  ll cnt = 0;
  for(int i = n;i;i--){
    for(int j = 1;j <= len[i];j++)cnt += mp[geth(i , 1 , j)];
    for(int j = len[i];j;j--)mp[geth(i , j , len[i])]++;
  }
  // cout << cnt << ' ';
  for(int i = 1;i <= n;i++){
    for(int j = 1;j < len[i];j++){
      pair<ull , ll>f = geth(i , 1 , j) , b = geth(i , len[i] - j + 1 , len[i]);
      if(f != b)continue;
      cnt += BIT::query(dfn[pos[i][len[i] - j]]);
    }
    BIT::update(dfn[ed[i]] , 1);
    BIT::update(dfn[ed[i]] + sz[ed[i]] , -1);
  }
  // cout << cnt << ' ';
  mp.clear();
  for(int i = 1;i <= n;i++){
    for(int j = 1;j <= len[i];j++){
      pair<ull , ll> f = geth(i , 1 , j) , b = geth(i , len[i] - j + 1 , len[i]);
      if(f != b)continue;
      if(j == len[i]){
        cnt += i - 1;
        continue;
      }
      pair<ull , ll> tmp = geth(i , 1 , len[i] - j);
      cnt += mp[tmp];
    }
    for(int j = 1;j <= len[i];j++){
      pair<ull , ll> f = geth(i , 1 , j) , b = geth(i , len[i] - j + 1 , len[i]);
      if(f != b)continue;
      mp[geth(i , j + 1 , len[i])]++;
    }
  }
  cout << cnt;
  return 0;
}
```
::::

---

您都看到这了，就点个赞呗 qwq。

AI 使用声明：使用 DeepSeek R1 对部分陈述与术语进行适当修改，主体题解内容由本人独立并借助前人题解完成。

upd on 11.16：将单哈希改为双哈希。
