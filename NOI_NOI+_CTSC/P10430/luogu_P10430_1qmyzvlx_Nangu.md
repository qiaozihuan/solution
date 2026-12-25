提供一种与众不同的解法。

倘若只进行 B 操作，那么 $c$ 数组能被构造的充要条件是 $c$ 不降。于是我们套路地进行一个差分。

则题意就转化为，对于一个数组 $c'$，每次操作可以选择一个 $i$，令 $c'_i-D\to c'_i$，$c'_{i+1}+D\to c'_{i+1}$，问多少次操作后 $c'$ 中所有的元素大于等于零。

这个问题该怎么解决捏？一个贪心的想法：若有一个 $c'_i<0$，我们肯定要找到 $i$ 之前离 $i$ 最近的可以转移的元素。若为 $j$，则此部分的贡献为 $vi-vj$，其中 $v$ 表示 $j$ 要向 $i$ 转移的次数。

然后发现这个东西显然可以用单侧递归线段树维护。具体维护方法可见楼房重建一题。

代码：
```cpp
#include<bits/stdc++.h>
#define rep(i, j, k) for(int i=(j); i<=(k); ++i)
#define per(i, j, k) for(int i=(j); i>=(k); --i)
using namespace std;
namespace DEBUG{
  template<class T> void _debug(const char *s, T x) {cout<<s<<'='<<x<<endl;}
  template<class F, class... Nxt> void _debug(const char *s, F x, Nxt... nxt){
  int d=0;
  while(*s!=',' || d) d+=*s=='(', d-=*s==')', cout<<*s++;
    cout<<'='<<x<<',';
    _debug(s+1, nxt...);
  }
  #define debug(...) _debug(#__VA_ARGS__, __VA_ARGS__)
} using namespace DEBUG;
#define int long long
using pa=pair<int, int>;
const int N=3e5+7;
struct node{int l, r, lst, sum, ned, ans, lft;}t[N<<2];
//lst 为右边的区间留下了多少
//sum 一共为右边区间留下的权值和
//ned 还需要左边的区间贡献多少
//lft 左边的区间在算好右边的区间后的答案
//ans 区间的答案
int n, d, a[N], b[N], m;

#define ls p<<1
#define rs p<<1|1

//需要为右边贡献x 的情况下整个区间的代价 返回值:[还需要左边多少，并且答案为多少]
pa f(int p, int x){
  if(!x) return pa(t[p].ned, t[p].ans);
  if(t[p].l==t[p].r){
    int v=a[t[p].l];
    if(v<0) return pa(-v+x, -v*t[p].l);
    else{
      int c=min(v, x);
      return pa(x-c, -c*t[p].l);
    }
  }
  if(t[rs].lst>=x){
    pa v=f(rs, x);
    return pa(t[p].ned, t[p].lft+v.second);
  } else{
    pa v=f(ls, x-t[rs].lst+t[rs].ned);
    return pa(v.first, v.second-t[rs].sum+t[rs].ans);
  }
}

void pushup(int p){
  pa x=f(ls, t[rs].ned);
  t[p].lft=x.second;
  t[p].ned=x.first;
  t[p].lst=t[rs].lst+t[ls].lst-(t[rs].ned-(x.first-t[ls].ned));
  t[p].ans=x.second+t[rs].ans;
  t[p].sum=t[rs].sum+t[ls].sum+(x.second-t[ls].ans);
}

void build(int p, int l, int r){
  t[p].l=l, t[p].r=r;
  if(l==r){
    if(a[l]>0) t[p].lst=a[l], t[p].sum=a[l]*l;
    else t[p].ned=-a[l], t[p].ans=-a[l]*l;
    return;
  }
  int mid=l+r>>1;
  build(ls, l, mid), build(rs, mid+1, r);
  pushup(p);
}

pa query(int p, int l, int r, int x=0){
  if(l<=t[p].l && t[p].r<=r) return f(p, x);
  if(l>t[p].r || r<t[p].l) return pa(x, 0);
  pa a=query(rs, l, r, x), b=query(ls, l, r, a.first);
  return pa(b.first, a.second+b.second);
}

signed main(){
  cin.tie(0)->sync_with_stdio(0);
  cin>>n>>d;
  rep(i, 1, n) cin>>a[i], b[i]=a[i];
  per(i, n, 1){
    a[i]-=a[i-1];
    if(a[i]>0) a[i]=a[i]/d;
    else if(a[i]<0) a[i]=(-a[i]-1)/d+1, a[i]*=-1;
  }
  build(1, 1, n);
  cin>>m;
  while(m--){
    int l, r;
    cin>>l>>r;
    if(l==r) cout<<"0\n";
    else{
      pa x=query(1, l+1, r);
      int tmp=b[l]/d;
      if(x.first>tmp) cout<<"-1\n";
      else{
        x.second-=x.first*l;
        cout<<x.second<<'\n';
      }
    }
  }
}
