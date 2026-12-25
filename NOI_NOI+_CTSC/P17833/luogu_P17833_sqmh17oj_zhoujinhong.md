### 前言
会 $340$ 没上 $300$ 的来了，最后 2h 放弃把 T3 改成正解去冲 T4 的 $n^2\log n$ 是最错误的决定。

### 题解
考虑刻画合法路径的充要条件。

设 $nxt_i$ 为 $i$ 能到的最右的点，则从 $s$ 到 $t$ 的最短路一定可以是一直调 $nxt$，除了最后一步。
![csp0.png](https://cdn.luogu.com.cn/upload/image_hosting/y5vzvtiy.webp)

另一条最短路一定是除了 $s$ 和 $t$ 外中间某个点 $x$，$nxt_{x-1}=nxt_x$，其路径上的前一个点 $y$ 跳到 $x-1$，后面一样。

![csp1.png](https://cdn.luogu.com.cn/upload/image_hosting/2twx0hz9.webp)

但是不能有 $nxt_{i-2}=nxt_i$，否则就不只两条了。

于是定义 $kd_i=-1/0/1$ 表示每个点的种类，分别表示 $nxt$ 与 $i-2$ 相同，无，与 $i-1$ 相同，必要条件为恰好一个 $kd_i=1$，不存在 $kd_i=-1$，**注意没有种类1也是可行的，特判终点即可**。

但这个有点小问题，过不了第 $4$ 个大样例。

发现上图红点可能被前一个黑点的上一个点到，就寄了。

![csp2.png](https://cdn.luogu.com.cn/upload/image_hosting/o1jiz1xn.webp)

判掉即可，赛时大概 2h 写完暴力跳代码，复现代码如下。
```cpp
#include<bits/stdc++.h>
using namespace std;
#define ll long long
const int N=2e6+5;
int n,kd[N],nxt[N];
ll d,x[N];
void solve(){
  cin>>n>>d;
  for(int i=1;i<=n;i++) cin>>x[i];
  for(int i=1;i<=n;i++){
    int l=i,r=n;
    while(l<r){
      int mid=(l+r+1)>>1;
      if(x[mid]-x[i]<=d) l=mid;
      else r=mid-1;
    }
    nxt[i]=l,kd[i]=0;
    if(nxt[i-1]==nxt[i]) kd[i]=1;
    if(i>=2 && nxt[i-2]==nxt[i]) kd[i]=-1;
  } 
  ll ans=0;
  for(int i=1;i<n;i++){
    if(nxt[i]==i) continue;
    int j=nxt[i],pr=0;
    bool fg=0;
    while(1){
      if(fg && kd[j]==1) break;
      if(kd[j]==-1) break;
      if(j==nxt[j]) break;
      if(fg){
        ans+=nxt[j]-nxt[j-1];
      }else if(kd[j-1]==0 && nxt[pr]!=j-1){
        ans+=max(0,nxt[j-1]-max(j,nxt[j-2]));
      }
      fg|=(kd[j]==1);
      if(kd[j]==1 && nxt[pr]>=j-1) break;
      pr=j-1,j=nxt[j];
    }
  }
  cout<<ans<<'\n';
  return ;
}
int main(){ 
  ios::sync_with_stdio(0),cin.tie(0),cout.tie(0);
  int c,t;cin>>c>>t;
  while(t--) solve();
  return 0;
}
```

当时写完暴力就能感觉到可以从后往前做，$i$ 继承 $nxt_i$ 的答案，且发现贡献值只和一个点有关。

设 $f_i$ 为 $i$ 为左端点的答案，考虑分讨 $kd_{nxt_i}$ 转移。

- $kd_{nxt_i}=-1$

$f_i=0$

- $kd_{nxt_i}=1$

发现即特判 $nxt_i$，从它一直跳到 $kd$ 不为 $0$ 过程中所有点 $x$ 的 $nxt_x-nxt_{x-1}$ 之和，倍增即可。

- $kd_{nxt_i}=0$

这个最为复杂，特判 $nxt_i$ 后继承 $f_{nxt_i}$。但当 $kd_{nxt_{nxt_i}}=1$ 可能时会有问题，因为路径第二个点是没有上面图中蓝点限制的，所以要判一下，还要注意重新计算 $nxt_{nxt_i}$ 的贡献。

写到一半突然发现不用倍增，$nxt_i$ 向 $i$ 连边，第二种转移直接 dfs 预处理即可。

时间复杂度 $O(n)$ 。
``` cpp
#include<bits/stdc++.h>
using namespace std;
#define ll long long
#define pb push_back
const int N=2e6+5;
int n,kd[N],nxt[N],f[N],pr[N],s[N];
//kd[i]:i的类型-1/0/1
//f[i]:i为l的答案
//pr[i]:祖先第一个非0
//s[i]:到根权值和
ll d,x[N];
vector<int>ve[N];
void dfs(int x,int fa){
  pr[x]=pr[fa],s[x]=s[fa]+nxt[x]-nxt[x-1];
  if(kd[fa]!=0) pr[x]=fa;
  for(auto y:ve[x]) dfs(y,x);
  return ;
}
void solve(){
  cin>>n>>d;
  for(int i=1;i<=n;i++) cin>>x[i],ve[i].clear();
  nxt[n]=n;
  for(int i=n-1;i>=1;i--){
    nxt[i]=nxt[i+1];
    while(x[nxt[i]]-x[i]>d) --nxt[i];
  }
  for(int i=1;i<=n;i++){
    kd[i]=0,f[i]=0;
    if(nxt[i-1]==nxt[i]) kd[i]=1;
    if(i>=2 && nxt[i-2]==nxt[i]) kd[i]=-1;
    if(nxt[i]!=i) ve[nxt[i]].pb(i);
  }
  for(int i=1;i<=n;i++){
    if(nxt[i]==i) dfs(i,0);
  }
  ll ans=0;
  for(int i=n-1;i>=1;i--){
    int fa=nxt[i];
    if(fa==i || nxt[fa]==fa) continue;
    if(kd[fa]==-1) continue;
    //单独考虑fa的贡献
    if(kd[fa-1]==0) f[i]=nxt[fa-1]-max(fa,nxt[fa-2]);
    if(kd[fa]==1){
      int x=pr[fa];
      f[i]+=s[nxt[fa]]-s[x];
    }
    else{
      int x=nxt[fa];
      if(kd[x]!=1 || nxt[fa-1]<x-1){//可直接继承
        f[i]+=f[fa];
        //x的贡献可能不对
        if(nxt[fa-1]==x-1) f[i]-=(nxt[x-1]-max(x,nxt[x-2]));
      }
    }
    ans+=f[i];
  }
  cout<<ans<<'\n';
  return ;
}
int main(){
  // freopen("migrate6.in","r",stdin);
  // freopen("migrate.out","w",stdout);
  ios::sync_with_stdio(0),cin.tie(0),cout.tie(0);
  int c,t;cin>>c>>t;
  while(t--) solve();
  return 0;
}
```
