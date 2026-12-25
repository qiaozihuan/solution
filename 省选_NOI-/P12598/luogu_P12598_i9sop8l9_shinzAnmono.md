首先考虑莫队，用 multiset 维护区间内的答案，这样做是 $O(n\sqrt{q}\log n)$ 的，显然无法通过，考虑优化。

考虑答案的性质，发现 $x\times c(x)\leq n$。则我们可以使用 $O(1)$ 加入删除，$O(\sqrt{n})$ 查询的值域分块，块长为 $O(\sqrt{n})$，复杂度为 $O(n\sqrt{q}+q\sqrt{n})$。

```cpp
#include<iostream>
#include<algorithm>
#include<unordered_set>
#include<vector>
const int sz=2.5e5+10;
int a[sz],cnt[sz],ccnt[sz];
std::unordered_set<int>s;
struct Block{
  int V,lim,cnt[sz],bcnt[sz];
  Block(int N=1){V=N,lim=__builtin_sqrt(V);}
  int bel(int x){return (x-1)/lim+1;}
  void add(int k,int val){
    if(k==0)return;
    cnt[k]+=val,bcnt[bel(k)]+=val;
  }
  int query(){
    for(int k=bel(V);k>=1;k--){
      if(bcnt[k]==0)continue;
      for(int i=std::min(V,k*lim);bel(i)==k;i--)if(cnt[i]!=0)return i;
    }
    return -1;
  }
}bcnt;
void add(int p){
  bcnt.add(ccnt[cnt[a[p]]]*cnt[a[p]],-1);
  ccnt[cnt[a[p]]]--,cnt[a[p]]++,ccnt[cnt[a[p]]]++;
  bcnt.add(ccnt[cnt[a[p]]]*cnt[a[p]],1);
}
void del(int p){
  bcnt.add(ccnt[cnt[a[p]]]*cnt[a[p]],-1);
  ccnt[cnt[a[p]]]--,cnt[a[p]]--,ccnt[cnt[a[p]]]++;
  bcnt.add(ccnt[cnt[a[p]]]*cnt[a[p]],1);
}
struct Query{
  int l,r,id;
  Query(){}
  Query(int l,int r,int id):l(l),r(r),id(id){}
  bool operator<(const Query &a)const{return r<a.r;}
};
std::vector<Query>qq[sz];
int ans[sz];
int main(){
  std::ios::sync_with_stdio(false);
  std::cin.tie(nullptr);
  int n,q;
  std::cin>>n>>q;
  for(int i=1;i<=n;i++)std::cin>>a[i];
  int lim=n/__builtin_sqrt(q)+1;
  auto bel=[&](int x){return (x-1)/lim+1;};
  for(int i=1,l,r;i<=q;i++)std::cin>>l>>r,qq[bel(l)].emplace_back(l,r,i);
  for(int i=1;i<=bel(n);i++){
    std::sort(qq[i].begin(),qq[i].end());
    if(i%2==0)std::reverse(qq[i].begin(),qq[i].end());
  }
  ccnt[0]=0x3fffffff,bcnt=Block(n);
  int l=1,r=0;
  for(int b=1;b<=bel(n);b++){
    for(auto [le,re,id]:qq[b]){
      while(l>le)add(--l);
      while(r<re)add(++r);
      while(l<le)del(l++);
      while(r>re)del(r--);
      ans[id]=bcnt.query();
    }
  }
  for(int i=1;i<=q;i++)std::cout<<ans[i]<<"\n";
  return 0;
}
```
