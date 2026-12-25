忽略 $D_i$ 这种必须要花费掉的时间，剩下要做的就是最小化中途的等待时间。

不考虑始发营地的特殊情况，其他的每个营地必然被经过两次；并且每次经过，都是先进再出。也就是说，我们需要将两个入度与两个出度进行匹配。两种匹配方式花费的等待时间有可能相同，也有可能不同；如果不同，那么两者差异必然是 $24$ 小时（具体地，把等待时间写成 $(a-b+24)\bmod 24+(c-d+24)\bmod 24$ 的形式，交换 $a,c$ 要么让答案 $\pm24$，要么就没有影响）。

对于每个结点，先贪心地按花费时间较小的方案匹配。考虑以**路线**为结点建出的图，此时要解决的就是这张图不连通的情况。考察图的形态：该图的每个连通块都是一个环。对于一个营地，如果两个匹配不在同一个环里，切换匹配方式会让两个环合并成一个大环。

用并查集来维护这些路线是否连在了一起。在按较小代价连边后，考察所有两个匹配不连通的营地；优先处理其中切换方案不会增加代价的，在并查集中合并两组匹配对应的路线；等这样的营地被处理完后再处理剩下的，即可算出产生的额外代价。

实现时，对于切换方案不会增加代价的营地，可以一开始就把对应的四条路线（两入两出）在并查集中合并起来，因为两种匹配方案总有一种可以达到这个目的。对于始发营地的问题，直接暴力枚举整条路经的起点和终点，每种情况都跑一遍就行了。时间复杂度 $O(TC\alpha(C))$。

::::success[参考代码]{open}
```cpp
#include<bits/stdc++.h>
using namespace std;
namespace IAOI_lib{
  class dsu{
    private:
      vector<int> a,s;
    public:
      dsu(int n):a(n),s(n,1){
        iota(a.begin(),a.end(),0);
      }
      int leader(int x){
        return a[x]==x?x:a[x]=leader(a[x]);
      }
      int size(int x){
        return s[leader(x)];
      }
      void merge(int x,int y){
        x=leader(x),y=leader(y);
        if(x==y)return;
        if(s[x]>s[y])swap(x,y);
        s[y]+=s[x],a[x]=y;
      }
      bool same(int x,int y){
        return leader(x)==leader(y);
      }
      vector<vector<int> > groups(){
        vector<int> id(a.size(),-1);
        int c=0;
        for(int i=0;i<a.size();i++)
          if(i==leader(i))id[i]=c++;
        vector<vector<int> > v(c);
        for(int i=0;i<a.size();i++)
          v[id[leader(i)]].emplace_back(i);
        return v;
      }
  };
}
typedef tuple<int,int,int,int> edge;
const int H=24,I=1e9;
int f(int x,int y){return (y-x+H)%H;}
int solve(int n,vector<edge> e,int t){
  vector<vector<int> > gI(n),gO(n);
  int c=0;
  for(int i=0;i<n*2;i++){
    auto &[u,v,l,d]=e[i];
    c+=d,(d+=l)%=H;
    gI[v].emplace_back(i);
    gO[u].emplace_back(i);
  } // 存储每条路线的信息，并计算初始代价
  if(t&1)swap(gI[0][0],gI[0][1]);
  if(t>>1&1)swap(gO[0][0],gO[0][1]);
  IAOI_lib::dsu d(n*2);
  vector s(n,vector<int>(2));
  c+=get<2>(e[gO[0][0]])+f(get<3>(e[gI[0][1]]),get<2>(e[gO[0][1]]));
  d.merge(gI[0][1],gO[0][1]);
  for(int u=1;u<n;u++){
    for(int b:{0,1})
      for(int i:{0,1})
        s[u][b]+=f(get<3>(e[gI[u][i]]),get<2>(e[gO[u][i^b]]));
    if(s[u][1]<s[u][0])swap(s[u][0],s[u][1]),swap(gI[u][0],gI[u][1]);
    c+=s[u][0];
    for(int b:{0,1})
      d.merge(gI[u][b],gO[u][b]);
    if(s[u][0]==s[u][1])d.merge(gI[u][0],gI[u][1]);
    // 切换方案不会新增代价的营地，额外连一条边
  } // 先按照较小的代价连
  for(int u=1;u<n;u++)
    if(s[u][0]!=s[u][1])
      if(!d.same(gI[u][0],gI[u][1]))
        c+=H,d.merge(gI[u][0],gI[u][1]); // 必须要新增额外代价
  return d.same(gI[0][0],gO[0][0])&&d.same(gI[0][0],gI[0][1])?c:I;
  // 合法的方案必须让起点对应的四条路线连通
}
int main(){
  ios::sync_with_stdio(false);
  cin.tie(0); cout.tie(0);
  int tt; cin>>tt;
  for(int t=1;t<=tt;t++){
    int n; cin>>n;
    vector<edge> e(n*2);
    for(int i=0;i<n*2;i++){
      int v,l,d; cin>>v>>l>>d,v--;
      e[i]=edge(i/2,v,l,d);
    }
    int c=I;
    for(int t:{0,1,2,3})
      c=min(c,solve(n,e,t)); // 暴力枚举始发营地情况
    cout<<"Case #"<<t<<": "<<c<<'\n';
  }
  return 0;
}
```
::::
