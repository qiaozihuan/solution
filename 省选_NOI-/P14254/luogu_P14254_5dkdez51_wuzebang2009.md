第一次赛时切蓝，100+100+0+0=200pts，感觉应该有 1= 了。

这题一开始我没什么思路，而且我最不擅长计数题，于是就逃了。

然后发现后面的题更不会，于是又回来了。

我们发现如果确定某个点为根作为 $1$ 号子树，那么其他选的子树根节点深度肯定不能大于这个子树，不然取交之后怎么搞都不可能相等了。

又因为深度不会变小，所以只能考虑同深度的节点了。

我们存下每个深度各个节点往下的最深节点，记录这个深度和当前选的节点最大深度相同的节点数 $x$ ，最大深度大于等于的节点数 $y$ 。

要有方案必须满足 $x\ge 2 $ , $y\ge k$，$k$ 是操作次数。

所有其他子树的最大深度都要大于当前选的这个节点，但不能都大于，不然交就不相等了。

所以我们先求出这个 $C^{k-1}_{y-1}$ 。

如果 $y-x > k-1 $ ，还要再把刚才的数减掉 $C^{k-1}_{y-x}$ 。

你问我为什么要严格大于才减，因为如果等于时是可以取的，这样剩下的那个树的最大深度就是等于最开始选的子树的最大深度了。

最后答案乘上这个 $A^{k-1}_{k-1}$ 。

### CODE:

```cpp
#include<bits/stdc++.h>
#define int long long
using namespace std;
const int MOD=998244353;

int n,k,ans;
int inv[1000001],fac[1000001],facc[1000001];

vector<int> G[1000001];
vector<int> d[1000001];

int mx_d[1000001];

int quick_pow(int a,int b,int p){
  int res=1;
  for(;b;b>>=1){
    if(b&1) res=res*a%p;
    a=a*a%p;
  }
  return res;
}

void iv(){
  inv[1]=1;
  for(int i=2;i<=n;i++){
    inv[i]=(MOD-MOD/i)*(inv[MOD%i])%MOD;
  }
}

void fc(){
  fac[0]=1;
  for(int i=1;i<=n;i++){
    fac[i]=fac[i-1]*i%MOD;
  }
}

void fcc(){
  facc[0]=1;
  for(int i=1;i<=n;i++){
    facc[i]=facc[i-1]*inv[i]%MOD;
  }
}

int A(int i,int j){
  return fac[i]*facc[i-j]%MOD;
}

int C(int i,int j){
  return fac[i]*facc[i-j]%MOD*facc[j]%MOD;
}

void dfs(int x,int dep){
  mx_d[x]=dep;
  for(auto v:G[x]){
    dfs(v,dep+1);
    mx_d[x]=max(mx_d[x],mx_d[v]);
  }
  d[dep].push_back(mx_d[x]);
}

void dfs2(int x,int dep){

  auto xxxx=lower_bound(d[dep].begin(),d[dep].end(),mx_d[x]),yyyy=upper_bound(d[dep].begin(),d[dep].end(),mx_d[x]);

  int kk=d[dep].end()-xxxx,kkk=yyyy-xxxx;

  int xxx=d[dep].end()-yyyy;

  if(kkk>=2 && kk>k){
    int x=1,yy=0;

    // cout<<A(kkk-1,1)<<" "<<A(kk-2,k-2)<<endl;

    x=x*C(kk-1,k-1)%MOD;
    if(xxx>k-1) x=(MOD+x-C(xxx,k-1))%MOD;
    // if(xxx==k-1) ans=(ans+A(xxx,xxx))%MOD;

    x=(x*A(k-1,k-1))%MOD;

    // yy=(yy*A(kkk-1,1))%MOD;

    // cout<<A(kk,k-1)<<endl;
    ans=(ans+x+yy)%MOD;
  }

  for(auto v:G[x]){
    dfs2(v,dep+1);
  }
}

signed main(){
  ios::sync_with_stdio(0);cin.tie(0);

  // clock();

  cin>>n>>k;

  iv();fc();fcc();

  for(int i=2;i<=n;i++){
    int x;
    cin>>x;
    G[x].push_back(i);
  }

  dfs(1,1);

  // inv[2]=quick_pow(2,MOD-2,MOD);

  for(int i=1;i<=n;i++) sort(d[i].begin(),d[i].end());
  // for(int i=1;i<=n;i++){
  //   for(auto v:d[i]){
  //     cout<<v<<" ";
  //   }
  //   cout<<'\n';
  // }

  // for(int i=1;i<=n;i++) cout<<inv[2]<<endl;

  dfs2(1,1);

  cout<<ans<<'\n';

  // cout<<clock()<<'\n';

}
```
