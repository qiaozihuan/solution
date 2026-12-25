性质 B 可以直接按 $t$ 贪心做。但是如果区间有交，即性质 C，那就要先将所有与当前区间有交的区间全部移动变为无交，假如当前要移动第 $x$ 个箱子，就要将 $\geq x$ 的位置 $y$ 满足 $a_y\leq b_x+y-x$ 的 $a_y$ 变为 $b_x+y-x$。这个操作可以使用对区间赋值一个等差数列，查询第一个位置满足 $a_y> b_x+y-x$。直接线段树上二分即可做到 $O(n\log n)$。

那如果动的方向不一样怎么办呢，我们可以将不一样方向的区间翻转，设这些区间覆盖的值域为 $[L,R]$，则对于每一个区间 $a_i,b_i(a_i<b_i)$ 来说，可以将其变为 $[L+R-a_i,L+R-b_i]$，可以证明的是两个方向是完全等价的。

至于对 $t$ 贪心的正确性，考虑如果优先满足 $t_i$ 更大的端，那么只会加大对与 $i$ 不交的线段的满足条件的时刻，显然不优，而如果有交，可以将有交的部分移动直至无交即可。

```cpp
#include<iostream>
#include<algorithm>
#include<set>
using ll=long long;
const int sz=2e5+10;
ll a[sz],b[sz],t[sz];
bool check(int i,int j){
  int x=a[i],y=b[i],c=a[j],d=b[j];
  if(x>y)std::swap(x,y);
  if(c>d)std::swap(c,d);
  return y>=c;
}
struct SegT{
  struct node{
    int lson,rson;
    ll sum,max,tag;
  }tree[sz<<2];
  int num;
  void clear(){
    for(int i=0;i<=num;i++)tree[i]=node{0,0,0,0,0};
    num=0;
  }
  void pushtag(int p,ll val,int ln,int rn){
    tree[p].sum=(2*val+rn-ln)*(rn-ln+1)/2;
    tree[p].max=val+rn-ln,tree[p].tag=val;
  }
  void pushdown(int p,int ln,int rn){
    if(tree[p].tag==0)return;
    int mid=ln+rn>>1;
    pushtag(tree[p].lson,tree[p].tag,ln,mid);
    pushtag(tree[p].rson,tree[p].tag+mid-ln+1,mid+1,rn);
    tree[p].tag=0;
  }
  void build(int &p,int ln,int rn){
    p=++num;
    if(ln==rn)return tree[p].sum=tree[p].max=a[ln],void();
    int mid=ln+rn>>1;
    build(tree[p].lson,ln,mid);
    build(tree[p].rson,mid+1,rn);
    tree[p].sum=tree[tree[p].lson].sum+tree[tree[p].rson].sum;
    tree[p].max=std::max(tree[tree[p].lson].max,tree[tree[p].rson].max);
  }
  void assign(int p,int ln,int rn,int l,int r,int val){
    if(ln>=l&&rn<=r)return pushtag(p,val+ln-l,ln,rn);
    int mid=ln+rn>>1;
    pushdown(p,ln,rn);
    if(l<=mid)assign(tree[p].lson,ln,mid,l,r,val);
    if(r>mid)assign(tree[p].rson,mid+1,rn,l,r,val);
    tree[p].sum=tree[tree[p].lson].sum+tree[tree[p].rson].sum;
    tree[p].max=std::max(tree[tree[p].lson].max,tree[tree[p].rson].max);
  }
  int find(int p,int ln,int rn,ll val){
    if(ln==rn)return ln;
    int mid=ln+rn>>1;
    pushdown(p,ln,rn);
    ll lmax=tree[tree[p].lson].max;
    if(lmax>val+mid-ln)return find(tree[p].lson,ln,mid,val);
    else return find(tree[p].rson,mid+1,rn,val+mid-ln+1);
  }
  ll query(int p,int ln,int rn,int l,int r){
    if(ln>=l&&rn<=r)return tree[p].sum;
    int mid=ln+rn>>1;
    ll res=0;
    pushdown(p,ln,rn);
    if(l<=mid)res+=query(tree[p].lson,ln,mid,l,r);
    if(r>mid)res+=query(tree[p].rson,mid+1,rn,l,r);
    return res;
  }
}st;
int va[sz],vb[sz],root[sz],belong[sz];
int main(){
  std::ios::sync_with_stdio(false);
  std::cin.tie(nullptr);
  int C,T;
  std::cin>>C>>T;
  while(T--)[&]{
    int n;
    std::cin>>n;
    for(int i=1;i<=n;i++)std::cin>>a[i]>>b[i]>>t[i];
    int N=0;
    std::set<std::pair<ll,int>>s;
    st.clear();
    for(int l=1,r=2;l<=n;l=r,r++){
      while(r<=n&&check(r-1,r))r++;
      if(a[l]==b[l])continue;
      ll ll=std::min(a[l],b[l]),rr=std::max(a[r-1],b[r-1]);
      if(a[l]>b[l]){
        for(int i=l;i<r;i++)a[i]=ll+rr-a[i],b[i]=ll+rr-b[i];
        std::reverse(a+l,a+r);
        std::reverse(b+l,b+r);
        std::reverse(t+l,t+r);
      }
      ++N,root[N]=0,va[N]=l,vb[N]=r-1,st.build(root[N],l,r-1);
      for(int i=l;i<r;i++)s.emplace(t[i],i),belong[i]=N;
    }
    ll tot=0;
    while(!s.empty()){
      int x=s.begin()->second,B=belong[x];
      s.erase(s.begin());
      int k=st.find(root[B],va[B],vb[B],b[x]-x+va[B]);
      if(b[x]+k-x<st.query(root[B],va[B],vb[B],k,k))k--;
      tot+=(2*b[x]+k-x)*(k-x+1)/2-st.query(root[B],va[B],vb[B],x,k);
      st.assign(root[B],va[B],vb[B],x,k,b[x]);
      if(tot>t[x])return std::cout<<"No\n",void();
    }
    std::cout<<"Yes\n";
  }();
  return 0;
}
```
