分析性质题。

首先我们把题意转化为，每次可以选择一些下标，满足相邻下标奇偶性不同，然后将这些位置上的暗度 $+1$。

如果满足 $b_i>0$，我们发现对于任何一次操作直接从头涂到尾一定是最优的，此时区间 $[l, r]$ 的答案即为 $\max_{i=l}^r b_i$，直接单调栈一下容易求出答案。

对于原问题，我们先把 $b_i=0$ 的位置删除，并用 $(val, col)$ 的二元组记录剩下的值，其中 $col\in \{0, 1\}$ 表示该位置原来的奇偶性，可以发现答案即**相邻且 $col$ 相同的元组串的 $val$ 之和的最大值**，证明是容易的。

于是类似 $b_i>0$ 的做法，对于每一个可能成为和最大的元组串，二分出其为最大值的左右端点取值范围即可，复杂度 $O(n\log n)$。

::::info[代码]
```cpp
#include<bits/stdc++.h>
#define rep(i, j, k) for(int i=(j); i<=(k); ++i)
#define per(i, j, k) for(int i=(j); i>=(k); --i)
using namespace std;
#define int long long
const int N=1e6+3;
using ll=unsigned long long;
int n, cnt, st[20][N], sumf[N], sumg[N], bel[N];
ll ans;

struct node{
  int pos, t, x;
}a[N];

struct line{
  int l, r;
}b[N];

int query(int l, int r){
  int d=__lg(r-l+1);
  return max(st[d][l], st[d][r-(1<<d)+1]);
}

int get_l(int pos, int x){
  int l=1, r=pos, res=pos+1, mid;
  while(l<=r){
    mid=l+r>>1;
    if(query(mid, pos)<=x) res=mid, r=mid-1;
    else l=mid+1;
  }
  if(res==1) return 1;
  --res;
  l=b[res].l, r=b[res].r, res=r+1;
  while(l<=r){
    mid=l+r>>1;
    if(sumg[mid]<=x) res=mid, r=mid-1;
    else l=mid+1;
  }
  return a[res-1].pos+1;
}

int get_r(int pos, int x){
  int l=pos, r=cnt, res=pos-1, mid;
  while(l<=r){
    mid=l+r>>1;
    if(query(pos, mid)<x) res=mid, l=mid+1;
    else r=mid-1;
  }
  if(res==cnt) return a[n+1].pos-1;
  ++res;
  l=b[res].l, r=b[res].r, res=l-1;
  while(l<=r){
    mid=l+r>>1;
    if(sumf[mid]<x) res=mid, l=mid+1;
    else r=mid-1;
  }
  if(a[res+1].pos-1==0) exit(0);
  return a[res+1].pos-1;
}

signed main(){
  cin.tie(0)->sync_with_stdio(0);
  cin>>n;
  a[0]=node{0, -1, 0};
  rep(i, 1, n){
    int x; cin>>x;
    if(x) a[++cnt]=node{i, i&1, x};
  }
  if(!cnt) return cout<<0, 0;
  a[cnt+1]=node{n+1, -1, 0};
  n=cnt, cnt=0;
  for(int i=1, j=1; i<=n+1; i++)
    if(a[i].t!=a[j].t){
      rep(k, j, i-1) bel[k]=cnt+1;
      b[++cnt]=line{j, i-1}, j=i;
    }
  rep(i, 1, cnt){
    int sum=0;
    rep(j, b[i].l, b[i].r) sum+=a[j].x;
    st[0][i]=sum;
  }
  rep(i, 1, n) sumf[i]=a[i].x+(a[i].t==a[i-1].t)*sumf[i-1];
  per(i, n, 1) sumg[i]=a[i].x+(a[i].t==a[i+1].t)*sumg[i+1];
  rep(i, 1, __lg(cnt)) rep(j, 1, cnt-(1<<i)+1)
    st[i][j]=max(st[i-1][j], st[i-1][j+(1<<i-1)]);
  ll ans=0;
  rep(i, 1, n){//计算单独一段的贡献 要求 不能碰到左右端点
    int l=a[b[bel[i]].l].pos+1, r=a[b[bel[i]].r].pos-1, p=a[i].pos;
    if(l<=p && p<=r) ans+=1ull*(p-l+1)*(r-p+1)*a[i].x;
  }
  rep(i, 1, cnt){
    {//计算一整段的贡献
      int pl=a[b[i].l].pos, pr=a[b[i].r].pos, s=sumg[b[i].l];
      int l=get_l(i-1, s), r=get_r(i+1, s);
      ans+=1ull*(pl-l+1)*(r-pr+1)*s;
    }
    rep(j, b[i].l, b[i].r-1){//计算靠在左端点的贡献
      int pl=a[b[i].l].pos, pr=a[j].pos, s=sumf[j];
      int l=get_l(i-1, s), r=a[j+1].pos-1;
      ans+=1ull*(pl-l+1)*(r-pr+1)*s;
    }
    per(j, b[i].r, b[i].l+1){//计算靠在右端点的贡献
      int pl=a[j].pos, pr=a[b[i].r].pos, s=sumg[j];
      int l=a[j-1].pos+1, r=get_r(i+1, s);
      ans+=1ull*(pl-l+1)*(r-pr+1)*s;
    }
  }
  cout<<ans;
}
::::
