# [P9212 [传智杯 #5 决赛] J-「蓬莱人形」](https://www.luogu.com.cn/problem/P9212)
## Description
给定一个序列 $a_1,a_2,\dots,a_n$。  
有 $q$ 次询问，每次询问给出 $l,r,x,y,m$，你需要求出 $\sum_{i=l}^r[(x+a_i) \bmod m<(y+a_i) \bmod m]$。
## Solution
显然重要的是处理 $(x+a_i) \bmod m<(y+a_i) \bmod m$。  
于是分讨一下，推一推条件。

首先将 $x,y$ 对 $m$ 取模。

- $x=y$：无解，答案为 $0$。
- $x>y$：$x+a_i \geq m \land y+a_i <m$，得到 $a_i \bmod m \in [m-x,m-y-1]$。
- $x<y$：$x+a_i < m \land y+a_i < m \lor x+a_i \geq m \land y+a_y \geq m$，得到 $a_i \bmod m \in [0,m-y-1] \cup [m-x,m-1]$。

特判掉 $x=y$，只用处理若干个形如求 $[l,r]$ 内对 $m$ 的余数在 $[p,q] $ 内的数的个数的询问。  

由于答案是区间和的形式，可以离线下来转成两个前缀和相减。

这样只用维护前缀，一个个把数加进去，然后询问变成了全局的。  

由于值域不大，可以对 $m$ 根号分治。

对于 $m \leq B$，可以对于每一个 $(B,x)$ 记录当前 $a_i \bmod B=x$ 的数量，总数是 $O(B^2)$，一次加入和查询都是 $O(B)$ 的。

对于 $m > B$，$a_i \bmod m \in [l,r]$ 的所有数在值域上是 $O(\frac{V}{m})$ 个区间，可以直接查询区间和，使用分块就可以平衡到 $O(\sqrt V)$ 修改 $O(1)$ 查询，做到 $O(\sqrt V)$ 修改 $O(\frac{V}{B})$ 查询。

所以总时间复杂度 $O(n(B+\sqrt V)+m(\frac{V}{B}+\sqrt V))$，空间复杂度 $O(n+m+B^2)$。

取 $B=\sqrt V$ 可以得到时间复杂度为 $O((n+m)\sqrt V)$，空间 $O(n+m+V)$。  

理论上取 $B=\sqrt{\frac{Vm}{n}}$ 可以得到 $O(\sqrt{nmV}+(n+m)\sqrt V)$ 的复杂度，但是由于常数会更大和空间可能爆炸就选了 $B=\sqrt V$。
## Code
```cpp
#include<bits/stdc++.h>
using namespace std;
#define rep(a,b,c) for(int a=(b);a<=(c);++a)
const int N=1e5+5,M=5e5+5,B=400;
int n,q;
int a[N];
int ql[M],qr[M],qx[M],qy[M];
int mod[M],vl[M],vr[M],ans[M];
vector <pair<int,int>> qu[N];
int mx,len,num,pos[N];
int bl[B],br[B];
int cnt[B][B];
int sum[N],tag[B];
inline int sm(int l,int r){
  if(l>r) return 0;
  if(l) --l;
  r=min(r,mx);
  return sum[r]+tag[pos[r]]-sum[l]-tag[pos[l]];
}
int main(){
  ios::sync_with_stdio(0);
  cin.tie(0),cout.tie(0);
  cin>>n>>q;
  rep(i,1,n) cin>>a[i],mx=max(mx,a[i]);
  rep(i,1,q) cin>>ql[i]>>qr[i]>>qx[i]>>qy[i]>>mod[i],mx=max(mx,mod[i]);
  len=sqrt(mx);
  rep(i,1,mx) pos[i]=(i-1)/len+1;
  num=pos[mx];
  rep(i,1,num) bl[i]=br[i-1]+1,br[i]=br[i-1]+len;
  br[num]=mx;
  rep(i,1,q){
    int l=ql[i],r=qr[i],x=qx[i],y=qy[i],m=mod[i];
    x%=m,y%=m;
    if(x==y) continue;
    vl[i]=m-x,vr[i]=m-y-1;
    qu[r].push_back({i,1}),qu[l-1].push_back({i,-1});
  }
  rep(i,1,n){
    rep(j,1,len) ++cnt[j][a[i]%j];
    int o=pos[a[i]];
    rep(j,a[i],br[o]) ++sum[j];
    rep(j,o+1,num) ++tag[j];
    for(auto [id,v]:qu[i]){
      int l=vl[id],r=vr[id],m=mod[id],s=0;
      if(m<=len){
        if(l<=r) rep(j,l,r) s+=cnt[m][j];
        else{
          rep(j,l,m-1) s+=cnt[m][j];
          rep(j,0,r) s+=cnt[m][j];
        }
      }
      else{
        if(l<=r) for(int x=l,y=r;x<=mx;x+=m,y+=m) s+=sm(x,y);
        else{
          for(int x=l,y=m-1;x<=mx;x+=m,y+=m) s+=sm(x,y);
          for(int x=0,y=r;x<=mx;x+=m,y+=m) s+=sm(x,y);
        }
      }
      ans[id]+=v*s;
    }
  }
  rep(i,1,q) cout<<ans[i]<<'\n';
  return 0;
}

```
