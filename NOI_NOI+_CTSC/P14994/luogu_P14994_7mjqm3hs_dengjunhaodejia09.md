之前一直没怎么做过异或类题目，这道题确实是启发了思路。

首先看第一部分，图上的异或最短路。这该怎么求，首先若干数的异或可知是线性基，感觉线性基不好确定，考虑挖掘性质。

一个重要性质就是一条边异或两边会变为零，那么最终情况肯定是一条链加上一堆环。而我们又知这是有向无环图，所以可以随便找一条链，剩下的定能通过异或若干个环得到最终情况。

这启发了我们，建立一颗生成树，找出一条链，用非树边找出所有环并将这些环放入线性基，即可查找线性基求出第一步。

第二部分，可以得出结论，两个点它们前缀异或异或起来再查线性基，可转化为先查线性基再异或起来。证明则是拆位分零一证明即可。得到这个结论就很好做了。

```cpp
#include <bits/stdc++.h>
using namespace std;
#define int long long
const int mod=998244353;
struct node{
  int v,w;
};
vector<node> g[300005];
int D[300005],vis[300005],Col;
struct xian{
  int W[66];
  void insert(int w){
    for(int i=62;i>=0;i--){
      if((w>>i)&1){
        if(W[i]==0){
          W[i]=w;
          break;
        }else{
          w^=W[i];
        }
      }
    }
  }
  int get(int w){
    for(int i=62;i>=0;i--){
      if((w>>i)&1){
        w^=W[i];
      }
    }
    return w;
  }
}Xian;
stack<pair<pair<int,int> ,int> > S;
vector<int>Dang;
void dfs(int id,int F){
  vis[id]=Col;
  Dang.push_back(id);
  for(auto it:g[id]){
    int v=it.v,w=it.w;
    if(v==F){
      continue;
    }
    if(vis[v]){
      S.push(make_pair(make_pair(id,v),w));
      continue;
    }
    D[v]=(D[id]^w);
    dfs(v,id);
  }
}
struct N{
  int W[66],WW[66];
  void insert(int x){
    for(int i=62;i>=0;i--){
      W[i]+=((x>>i)&1);
      WW[i]+=(((x>>i)&1)^1);
    }
  }
  int get(int x){
    int ans=0;
    for(int i=62;i>=0;i--){
      if((x>>i)&1){
        ans+=WW[i]*(1ll<<i);
      }else{
        ans+=W[i]*(1ll<<i);
      }
    }
    return ans;
  }
}NN;
signed main(){
  ios::sync_with_stdio(0);
  cin.tie(0);
  cout.tie(0);
  int n,m;
  cin>>n>>m;
  for(int i=1;i<=m;i++){
    int u,v,w;
    cin>>u>>v>>w;
    g[u].push_back((node){v,w});
    g[v].push_back((node){u,w});
  }
  int daan=0;
  for(int Id=1;Id<=n;Id++){
    if(vis[Id]==0){
      memset(Xian.W,0,sizeof(Xian.W));
      memset(NN.W,0,sizeof(NN.W));
      memset(NN.WW,0,sizeof(NN.WW));
      Dang.clear();
      Col=Id;
      dfs(Id,0);
      while(S.size()){
        Xian.insert(D[S.top().first.first]^D[S.top().first.second]^S.top().second);
        S.pop();
      }
      for(int i:Dang){
        if(vis[i]==Col){
          NN.insert(Xian.get(D[i]));
        }
      }
      for(int i:Dang){
        if(vis[i]==Col){
          daan+=NN.get(Xian.get(D[i]));
          daan%=mod;
        }
      }
    }
  }
  cout<<daan;
  return 0;
}
```
