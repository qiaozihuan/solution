一个可能更加暴力的做法？

我们令以 $i$ 为起点最终可以扩展到的区间为 $(L_i, R_i)$，容易发现题目就是让我们求出所有的 $(L_i, R_i)$。由于 $i$ 到了 $(L_i, R_i)$ 后无法继续扩展，$(L_i-1, L_i)$ 与 $(R_i, R_i+1)$ 的钥匙的颜色肯定没有在 $(L_i, R_i)$ 内出现过。

我们考虑刻画“没有出现过”这一条件的等价形式：记 $tl_i$ 为可以打开 $(i-1, i)$ 这条道路的钥匙在 $\ge i$ 处最左的出现位置，$tr_i$ 为可以打开 $(i, i+1)$ 这条道路的钥匙在 $\le i$ 出最右出现的位置，则 $(L_i, R_i)$ 无法继续往左右扩展可以被表述成 $tl_{L_i}>R_i$ 且 $tr_{R_i}<L_i$。

我们要对于每一个 $i$ 找到满足上述条件的对 $(L, R)$，满足 $L$ 最大，$R$ 最小。你可能会疑惑，为什么我们可以同时满足 $L$ 和 $R$ 的两个性质，实际上若 $L1\le L2\le R1 \le R2$ 的 $(L1, R1)$ 和 $(L2, R2)$ 同时满足上述性质，我们是可以证明 $(L2, R1)$ 同样满足性质的。

因此我们可以再换个角度，先求出所有点的 $L_i$，再求出所有点的 $R_i$。

具体地，对于每个 $i$，我们需要找到最大的 $L_i$，满足其在 $i$ 的右边存在一个 $R$ 使得 $(L_i, R)$ 是一个满足条件的区间，容易发现我们对每个 $L_i$ 预处理最大的 $R$，再对范围内的 $i$ 区间取 max 即可。$R_i$ 对称的求一遍就行了。

::::info[代码]
```cpp
#include<bits/stdc++.h>
#define rep(i, j, k) for(int i=(j); i<=(k); ++i)
#define per(i, j, k) for(int i=(j); i>=(k); --i)
using namespace std;
const int N=5e5+3;
int n, c[N], vis[N], m, stl[20][N], str[20][N], tl[N], tr[N], f[N], mn[20][N], mx[20][N];
vector<int> a[N];
void cmax(int &a, int b){a=a<b?b:a;}
void cmin(int &a, int b){a=a<b?a:b;}

void updl(int l, int r, int x){
  int d=__lg(r-l+1);
  cmax(stl[d][l], x);
  cmax(stl[d][r-(1<<d)+1], x);
}

void updr(int l, int r, int x){
  int d=__lg(r-l+1);
  cmin(str[d][l], x);
  cmin(str[d][r-(1<<d)+1], x);
}

void build(int *a){
  rep(i, 1, n) mn[0][i]=mx[0][i]=a[i];
  rep(i, 1, __lg(n)) rep(j, 1, n-(1<<i)+1)
    mn[i][j]=min(mn[i-1][j], mn[i-1][j+(1<<i-1)]),
    mx[i][j]=max(mx[i-1][j], mx[i-1][j+(1<<i-1)]);
}

int qmn(int l, int r){
  int d=__lg(r-l+1);
  return min(mn[d][l], mn[d][r-(1<<d)+1]);
}

int qmx(int l, int r){
  int d=__lg(r-l+1);
  return max(mx[d][l], mx[d][r-(1<<d)+1]);
}

signed main(){
  cin.tie(0)->sync_with_stdio(0);
  cin>>n;
  rep(i, 1, n-1) cin>>c[i];
  rep(i, 1, n){
    int k; cin>>k;
    a[i].resize(k);
    for(auto &x:a[i]) cin>>x;
  }
  rep(i, 1, n){
    for(auto x:a[i]) vis[x]=i;
    tr[i]=vis[c[i]];
  }
  rep(i, 0, n) vis[i]=n+1;
  per(i, n, 1){
    for(auto x:a[i]) vis[x]=i;
    tl[i]=vis[c[i-1]];
  }
  rep(i, 0, __lg(n)) rep(j, 1, n) str[i][j]=n+1;
  build(tr);
  rep(l, 1, n){
    int ql=l, qr=tl[l]-1, res=0;
    while(ql<=qr){
      int mid=ql+qr>>1;
      if(qmn(mid, tl[l]-1)<l) res=mid, ql=mid+1;
      else qr=mid-1;
    }
    if(res) updl(l, res, l);
  }
  build(tl);
  rep(r, 1, n){
    int ql=tr[r]+1, qr=r, res=0;
    while(ql<=qr){
      int mid=ql+qr>>1;
      if(qmx(tr[r]+1, mid)>r) res=mid, qr=mid-1;
      else ql=mid+1;
    }
    if(res) updr(res, r, r);
  }
  per(i, __lg(n), 1) rep(j, 1, n-(1<<i)+1){
    cmax(stl[i-1][j], stl[i][j]);
    cmax(stl[i-1][j+(1<<i-1)], stl[i][j]);
    cmin(str[i-1][j], str[i][j]);
    cmin(str[i-1][j+(1<<i-1)], str[i][j]);
  }
  int m; cin>>m;
  while(m--){
    int x, y;
    cin>>x>>y;
    if(stl[0][x]<=y && y<=str[0][x]) cout<<"YES\n";
    else cout<<"NO\n";
  }
}
::::
