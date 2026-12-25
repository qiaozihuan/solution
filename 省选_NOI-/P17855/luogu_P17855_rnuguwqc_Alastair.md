考虑没有删除怎么做，容易发现对于每条路径只需维护路径最大值，记这个结构为 $(u, v, w)$ 表示 $u \rightarrow v$ 的路径最大值为 $a_w$。

那么假设 $(u, v, w)$ 是目前三元组中最大的 $a_w$，考虑到路径删除一个点变成了两条路径，由于至多删除 $n$ 次，所以可以直接维护目前存在的所有路径。

问题变成了如何在线求解路径最大值，考虑树链剖分，然后用 `st` 表即可。

还有一个子问题是给定有祖先关系的一对节点 $(u, v)$，记 $dep_i$ 表示 $i$ 的深度，不妨设 $dep_u < dep_v$，$v$ 需要一直跳父亲要求不能跳到 $u$，求最后跳到的节点。做法：$v$ 一直跳重链，直到跳到和 $u$ 一个重链，如果现在跳到的节点 $v'$ 不是 $u$，就意味着答案就是 $u$ 的重儿子。否则可以记录 $v$ 最后一次跳重链跳到的端点。

理论结束，接下来就是，热血沸腾的卡常时间。

- 直接递归 `dfs` 常数过大，需改成手写栈。

- 由于求解路径最大值，大部分的询问都是询问一个点到其重链端点的最大值，这个可以在 `dfs` 时预处理。

- 堆需要手写，而且不能用 `vector`，这是最烦的一点，注意开 $2n$，因为删除一个点可能会多加入一条路径。

- 还会被卡空间，需要少开一些数组，根据实现因人而差异。

代码如下：

```cpp
#include<bits/stdc++.h>

using namespace std;

const int K = 20;
const int N = 1e6 + 5;

int a[N];

struct Node{
  int u, v, w;
  bool operator < (const Node &b) const{
    return a[w] < a[b.w];
  }
};

struct Heap{
  Node h[4000005];
  int sz = 0;

  inline void push(Node x){
    int p = ++sz;
    while(p > 1 && a[h[p >> 1].w] < a[x.w]){
      h[p] = h[p >> 1];
      p >>= 1;
    }
    h[p] = x;
  }

  inline void pop(){
    Node x = h[sz--];
    if(!sz) return;
    int p = 1;
    while((p << 1) <= sz){
      int k = p << 1;
      if(k < sz && a[h[k].w] < a[h[k + 1].w]) ++k;
      if(a[x.w] >= a[h[k].w]) break;
      h[p] = h[k];
      p = k;
    }
    h[p] = x;
  }

  inline Node top(){
    return h[1];
  }

  inline bool empty(){
    return !sz;
  }
};

Heap heap;

uint8_t buf[1<<20], *p1, *p2;
#define gc() (p1==p2 && (p2=(p1=buf)+fread(buf,1,1<<20,stdin)),*p1++)
int readint() {
	int k = 0, f = 1, c = gc();
	for (; !isdigit(c); c = gc()) if (c == '-') f = -1;
	for (; isdigit(c); c = gc()) k = k * 10 + (c ^ 48);
	return k * f;
}

vector<int> stk, g[N];
int n, m, id, fa[N], dfn[N], top[N], siz[N], son[N], pos[N], rt[N], fnum[N], belog[N], st[K][N];

inline int getmx(int u, int v){
  return (a[u] > a[v] ? u : v);
}

inline void dfs(int x, int op){
  int preid = id;
  stk.clear();
  stk.push_back(x);
  while(!stk.empty()){
    int nw = stk.back();
    dfn[nw] = ++id;
    pos[id] = nw;
    stk.pop_back();
    for(int v : g[nw]){
      stk.push_back(v);
    }
  }
  for(int i = id; i > preid; i--){
    int u = pos[i];
    siz[u] = 1;
    rt[u] = op;
    for(int v : g[u]){
      siz[u] += siz[v];
      if(siz[v] > siz[son[u]]) son[u] = v;
    }
  }
  id = preid;
}

inline void DFS(int x){
  stk.clear();
  top[x] = x;
  fnum[x] = x;
  stk.push_back(x);
  while(!stk.empty()){
    int u = stk.back();
    stk.pop_back();
    dfn[u] = ++id;
    pos[id] = u;
    for(int v : g[u]){
      if(v != son[u]){
        top[v] = v;
        fnum[v] = v;
        stk.push_back(v);
      }
    }
    if(son[u]){
      fnum[son[u]] = getmx(fnum[u], son[u]);
      top[son[u]] = top[u];
      stk.push_back(son[u]);
    }
  }
}

inline int get(int l, int r){
  int k = belog[r - l + 1];
  return getmx(st[k][l], st[k][r - (1 << k) + 1]);
}

inline int Query(int u, int v){
  int mx = 0;
  for(; top[u] != top[v]; u = fa[top[u]]){
    if(dfn[u] < dfn[v]) swap(u, v);
    mx = getmx(fnum[u], mx);
  }
  if(dfn[u] > dfn[v]) swap(u, v);
  mx = getmx(get(dfn[u], dfn[v]), mx);
  return mx;
}

inline int Find(int u, int v){
  int pre = 0;
  for(; top[u] != top[v]; u = fa[top[u]]){
    pre = top[u];
  }
  if(u != v) return pos[dfn[v] + 1];
  return pre;
}

int main(){
  ios::sync_with_stdio(0), cin.tie(0);
  m = readint(), n = readint();
  belog[0] = -1;
  for(int i = 1; i <= m; i++){
    belog[i] = belog[i / 2] + 1;
  }
  for(int i = 1; i <= m; i++){
    fa[i] = readint();
    if(fa[i]) g[fa[i]].push_back(i);
  }
  for(int i = 1; i <= m; i++){
    a[i] = readint();
  }
  for(int i = 1; i <= m; i++){
    if(!fa[i]){
      dfs(i, i);
      int preid = id;
      DFS(i);
      for(int k = preid + 1; k <= id; k++) st[0][k] = pos[k];
      int nw = belog[id - preid];
      for(int j = 1; j <= nw; j++){
        for(int k = preid + 1; k + (1 << j) - 1 <= id; k++){
          st[j][k] = getmx(st[j - 1][k], st[j - 1][k + (1 << j - 1)]);
        }
      }
    }
  }
  int tot = 0;
  long long ans = 0;
  for(int i = 1, op, x; i <= n; i++){
    op = readint();
    if(op == 1){
      x = readint();
      heap.push({rt[x], x, Query(rt[x], x)});
    }
    else if(!heap.empty()){
      Node q = heap.top();
      ++tot;
      ans ^= (1ll * tot * a[q.w]);
      heap.pop();
      if(q.u != q.w){
        heap.push({q.u, fa[q.w], Query(q.u, fa[q.w])});
      }
      if(q.v != q.w){
        int nw = Find(q.v, q.w);
        heap.push({nw, q.v, Query(nw, q.v)});
      }
    }
    else{
      ++tot;
    }
  }
  cout << ans;
  return 0;
}
```

还有一些建议：出题人这种卡常题能不能少出点，写得太烧心了，卡了很久的常数。
