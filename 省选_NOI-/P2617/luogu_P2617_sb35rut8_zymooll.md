## 前言

大家好，我不会树状数组和离散化，所以我用线段树套权值线段树过了这道题。

## 做法

外层线段树的每个点维护一个区间，该区间用权值线段树维护。

对于每次修改，从外层树的根节点递归到叶子节点，顺带修改遍历到的点所维护的权值线段树。

对于每次查询，先预处理出查询区间所包含的外层树的节点，最后线段树二分时，将所有点权值贡献加和，根据情况将所有点向左或向右跳。

注意直接做会爆空间，需要在修改操作时候注意将大小为 0 的点进行回收利用。

参考时间复杂度：$O((n+m)\log n \log w)$。

## 参考代码

```cpp
// Author:zymooll

#include<bits/stdc++.h>
#define getchar getchar_unlocked
#define putchar putchar_unlocked
// #define int long long
using namespace std;
int read(){
  int s = 0, w = 1;
  char c = getchar();
  while(c < '0' || c > '9'){
    if(c == '-')w = -1;
    c = getchar();
  }
  while(c >= '0' && c <= '9'){
    s = s * 10 + c - '0';
    c = getchar();
  }
  return s * w;
}
void print(int x){
  if(x < 0){
    putchar('-');
    x = -x;
  }
  if(x >= 10)print(x / 10);
  putchar(x % 10 + '0');
  return;
}
char getcharS(){
  char ch = getchar();
  while(ch == '\n' || ch == '\r' || ch == ' ')ch = getchar();
  return ch;
}
const int NMax = 1e5;
const int KMax = 17;
int n, m;
int a[NMax + 10];
struct SegmentTree1{
  struct Node{
    int n, l, r;
  }t[2 * NMax + 10];
  struct SegmentTree2{
    struct Node{
      int n, l, r;
    }t[800 * NMax + 10];
    int ncnt;
    int root[KMax * NMax + 10];
    vector<int>pp;
    vector<int>gc;
    int newnode(){
      if(gc.empty())return ++ncnt;
      else{
        int p = (*(gc.end() - 1));
        gc.pop_back();
        t[p].n = t[p].l = t[p].r = 0;
        return p;
      }
    }
    void modify(int& p, int L, int R, int x, int k){
      if(!p)p = newnode();
      t[p].n += k;
      if(L == R)return;
      int mid = (L + R) / 2;
      if(x <= mid)modify(t[p].l, L, mid, x, k);
      else modify(t[p].r, mid + 1, R, x, k);
      if(t[p].l && !t[t[p].l].n){ gc.push_back(t[p].l), t[p].l = 0; }
      if(t[p].r && !t[t[p].r].n){ gc.push_back(t[p].r), t[p].r = 0; }
    }
    int ask(int L, int R, int k){
      if(L == R)return L;
      int pl = 0;
      for(int p : pp)pl += t[t[p].l].n;
      int mid = (L + R) / 2;
      if(k <= pl){
        for(int& p : pp)p = t[p].l;
        return ask(L, mid, k);
      }
      else{
        for(int& p : pp)p = t[p].r;
        return ask(mid + 1, R, k - pl);
      }
    }
  }T;
  int ncnt;
  int init(int L, int R){
    int p = ++ncnt;
    for(int i = L; i <= R; i++){
      T.modify(T.root[p], 0, 1e9, a[i], 1);
    }
    if(L == R)return p;
    int mid = (L + R) / 2;
    t[p].l = init(L, mid);
    t[p].r = init(mid + 1, R);
    return p;
  }
  void modify(int p, int L, int R, int x, int k){
    T.modify(T.root[p], 0, 1e9, a[x], -1);
    T.modify(T.root[p], 0, 1e9, k, 1);
    if(L == R)return;
    int mid = (L + R) / 2;
    if(x <= mid)modify(t[p].l, L, mid, x, k);
    else modify(t[p].r, mid + 1, R, x, k);
  }
  void getid(int p, int L, int R, int l, int r){
    if(l <= L && R <= r){
      T.pp.push_back(T.root[p]); return;
    }
    int mid = (L + R) / 2;
    if(l <= mid)getid(t[p].l, L, mid, l, r);
    if(r > mid)getid(t[p].r, mid + 1, R, l, r);
  }
  int ask(int l, int r, int k){
    T.pp.clear(); getid(1, 1, n, l, r);
    return T.ask(0, 1e9, k);
  }
}T;
signed main(){
  //freopen(".in","r",stdin);
  //freopen(".out","w",stdout);
  n = read(), m = read();
  for(int i = 1; i <= n; i++){
    a[i] = read();
  }
  T.init(1, n);
  while(m--){
    char opt = getcharS();
    if(opt == 'Q'){
      int l = read(), r = read(), k = read();
      print(T.ask(l, r, k)); putchar('\n');
    }
    else{
      int x = read(), y = read();
      T.modify(1, 1, n, x, y); a[x] = y;
    }
  }
  return 0;
}

```

感谢阅读！
