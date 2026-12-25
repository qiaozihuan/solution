显然可以发现，对于 $x=10,\ldots,n$，如果从 $f(x)$ 向 $x$ 连边的话，会得到一个外向森林，$ans_x$ 即为 $x$ 的子树大小。

显然叶子结点的个数比较多，那么我们不妨对每个非叶子结点的子节点计数，显然，除了 $1\sim 9$ 都可以被找到，那么我们额外将其加进去即可。而非叶子结点的质因数一定仅存在 $2,3,5,7$ 作为其质因子，可以预处理处所有可能的非叶子节点，接下来的计数是简单的，可以进行数位 dp。假设可能作为非叶子结点的结点有 $K\approx6.6\times 10^4$ 个，数位 dp 求解复杂度太大了，很难通过。

接下来我们要考虑如何优化。考虑 $f(x)=0$ 的条件限制比较宽松，猜测以 $0$ 为根的子树的大小很大，那我们可以不对 $0$ 的子树计数，使用 $n-ans_{1\sim 9}$ 直接计算即可。此时的 $K\approx 200$，比较容易通过。

```cpp
#include<iostream>
#include<algorithm>
#include<map>
using ll=long long;
#define lg(x) (__builtin_log(x)/__builtin_log(10))
ll pow(ll base,ll exp){
  ll ans=1;
  while(exp!=0){
    if(exp&1)ans*=base;
    base*=base,exp>>=1;
  }
  return ans;
}
ll f(ll x){
  ll res=1;
  while(x!=0)res*=x%10,x/=10;
  return res;
}
int calc(ll x){
  while(x>9)x=f(x);
  return x;
}
std::map<ll,ll>dp[19][10];
std::map<ll,int>term;
ll ans[10];
int num[19];
ll dfs(int p,int dig,bool lim,ll mul){
  if(p==0)return mul==1;
  if(!lim&&dp[p][dig].find(mul)!=dp[p][dig].end())return dp[p][dig][mul];
  ll res=0;
  int bound=lim?num[p]:9;
  for(int i=1;i<=bound;i++)
    if(mul%i==0)res+=dfs(p-1,i,lim&&i==bound,mul/i);
  if(!lim)dp[p][dig][mul]=res;
  return res;
}
std::basic_string<ll>V;
void solve(ll x){
  std::fill(ans,ans+10,0);
  int len=0;
  while(x!=0)num[++len]=x%10,x/=10;
  for(int l=1;l<=len;l++)
    for(ll x:V)ans[term[x]]+=dfs(l,0,l==len,x);
}
int main(){
  std::ios::sync_with_stdio(false);
  std::cin.tie(nullptr);
  for(int i=0;i<=60;i++){
    for(int j=0;j<=38;j++){
      for(int k=0;k<=26;k++){
          for(int l=0;l<=22;l++){
          if(i*lg(2)+j*lg(3)+k*lg(5)+l*lg(7)<=18){
            V+=pow(2,i)*pow(3,j)*pow(5,k)*pow(7,l);
            if(calc(V.back())==0)V.pop_back();
            else term[V.back()]=calc(V.back());
          }
        }
      }
    }
  }
  std::sort(V.begin(),V.end());
  int t;
  std::cin>>t;
  while(t--){
    ll n;
    std::cin>>n;
    solve(n);
    ans[0]=n;
    for(int i=1;i<=9;i++)ans[0]-=ans[i];
    for(int i=0;i<10;i++)std::cout<<ans[i]<<" ";
    std::cout<<"\n";
  }
  return 0;
}
```
