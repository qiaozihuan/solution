这种题能做一上午也是无敌了，noip 要是这个状态就完了。

将操作建树，相当于钦定某个点为 $k$，其它点只有 $>k$ 和 $<k$ 两种状态，设为 $0$ 和 $1$，祖先是确定的，其它随便排，复杂度 $O(T\times n)$，10min。

然后考虑对每种 $01$ 序列，顺序是层从上往下，每层从左往右，因为除了最后一层其它都是满的，容易归纳证明~~或者打表~~，每层有唯一一个点可以有贡献，所以不考虑最后一层答案为 $C(n-1,k-1)\times\log_2(n+1)$，左边是长为 $n-1$ 的 $01$ 序列个数，因为 $01$ 数量都是确定的，右边是 $n+1$ 是因为 $2^k-1$ 每一层都是满的，这里有点慢了，1h。

最后一层只有 $\log_2n$ 中状态，因为和是定的，$0$ 的个数不超过树高，所以求出每种 $0$ 的个数出现了几次即可。我一先找了1h规律没找到，但我漏了一个简单性质，**每种长度是本质相同的**，可以直接预处理出来所有长度的最深深度和对应个数。如果是每次询问记忆话就是两个老哥的。

时间复杂度是 $O((n+q)\times \log_2n)$，空间复杂度 $O(n\times\log_2n)$。
```cpp
#include<bits/stdc++.h>
using namespace std;
#define pop __builtin_popcount
const int N=1e6+5,mod=998244353;
int n,k,fac[N],inv[N],ans;
void add(int &x,int y){
  x+=y;
  if(x>=mod) x-=mod;
  return ;
}
int C(int n,int m){
  return 1ll*fac[n]*inv[m]%mod*inv[n-m]%mod;
}
int ksm(int a,int b){
  int ans=1;
  while(b){
    if(b&1) ans=1ll*ans*a%mod;
    a=1ll*a*a%mod;
    b>>=1;
  }
  return ans;
}
struct node{
  int ct[20],mxd;
  //ct[i]:有i个0的方案
  //mxd:最深深度
  void init(){
    for(int i=0;i<=19;i++) ct[i]=0;
    mxd=0;
    return ;
  }
}as[N];
void wk(int x){
  as[x].init();
  int l=x/2,r=(x+1)/2;
  as[x].mxd=max(as[l].mxd,as[r].mxd+1);
  if(as[l].mxd+1==as[x].mxd){
    for(int i=0;i<=19;i++) as[x].ct[i]+=as[l].ct[i];    
  }
  if(as[r].mxd+1==as[x].mxd){
    for(int i=1;i<=19;i++) as[x].ct[i]+=as[r].ct[i-1];
  }
  return ;
}
void solve(){
  cin>>n>>k;
  ans=1ll*C(n-1,k-1)*__lg(n+1)%mod;
  if(pop(n+1)!=1){
    for(int i=max(0,__lg(n+1)-n+k);i<=min(__lg(n+1),k-1);i++) add(ans,1ll*C(n-1-__lg(n+1),k-1-i)*as[n+1].ct[i]%mod);
  }
  cout<<1ll*ans*fac[k-1]%mod*fac[n-k]%mod<<'\n';
  return ;
}
int main(){
  ios::sync_with_stdio(0),cin.tie(0),cout.tie(0);
  int T;cin>>T;fac[0]=inv[0]=1;
  for(int i=1;i<=N-5;i++) fac[i]=1ll*fac[i-1]*i%mod;
  inv[N-5]=ksm(fac[N-5],mod-2);
  for(int i=N-6;i>=1;i--) inv[i]=1ll*inv[i+1]*(i+1)%mod;
  as[2].init(),as[2].ct[0]=1;
  for(int i=3;i<=N-4;i++) wk(i);
  while(T--) solve();
  return 0;
}
```
