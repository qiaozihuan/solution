离线操作并排序可得所有极长 $0/1$ 块，容易想到答案由两部分组成：

- 一个前缀中的所有 $1$，设其右端点所属块为 $U$。
- 一个后缀，设其左端点所属块为 $V$。

记 $L,R$ 为 $l,r$ 所属块，记 $s(i,j)$ 为第 $i\sim j$ 个块的 popcnt 之和，不妨略去两种情况：

- $L=R$。
- $s(L,R)\le k$。

则 $U+1=V$。记 $c(i)$ 为第 $i$ 个块是 $0$ 块还是 $1$ 块，先对 $c(L)$ 分讨：

- 若 $c(L)=0$，对答案没有影响。
- 若 $c(L)=1$，显然全选。

记 $a(i)$ 为第 $i$ 个块的左端点。考虑二分出 $U$，显然 $c(U)=1$。接下来对 $V=U+1$ 分讨：

- 若 $V=R$，补上剩下的 $0$ 即可。
- 若 $V\ne R$，显然要在 $V$ 中取若干个 $0$，并取完 $[a(V+1),r]$。

于是，我们需要维护：

- 关于块的前缀 popcnt 之和 $S_i$，则 $s(i,j)=S_j-S_i$。
- 关于块的后缀转化成二进制后的值之和 $W_i$，则第 $i\sim j$ 个块转化成二进制后的值 $w(i,j)=\dfrac{W_i-W_{j+1}}{2^{n-a(j+1)+1}}$。

时间复杂度 $\Theta((m+Q)\log n)$。

```cpp
#include<iostream>
#include<algorithm>
#include<queue>
#include<cassert>
#include<numeric>
#include<array>
#include<bitset>
#include<map>
constexpr static void tomin(auto&x,auto&&y){if(y<x)x=y;}
constexpr static void tomax(auto&x,auto&&y){if(y>x)x=y;}
constexpr static void fin(auto&x){signed c=0,f=0;do if(c==45)f=1;while(c=getchar(),c<48||c>57);x=0;do x=(x<<1)+(x<<3)+(c^48);while(c=getchar(),c>=48&&c<=57);if(f)x=-x;}
constexpr static void fot(auto x){signed d[40],l=-1;if(x<0)x=-x,putchar(45);do d[++l]=(x%10)^48;while(x/=10);do putchar(d[l]);while(~--l);putchar(32);}
using namespace std;
#define long        long long
#define pb          push_back
#define ve          vector
#define fi          first
#define se          second
#define pii         pair<int,int>
#define all(x)      (x).begin(),(x).end()
#ifndef BUG
#define bug(x)      ({})
#define bua(a,l,r)  ({})
#else
#define bug(x)      ({cout<<":"<<__LINE__<<": ";x;cout<<endl;({});})
#define bua(a,l,r)  ({cout<<#a": ";for(signed i##END=(l),j##END=(r);i##END<=j##END;i##END++)cout<<a[i##END]<<' ';cout<<endl;({});})
#endif
#ifdef  FIO
auto FI=freopen("1.in","r",stdin);
auto FO=freopen("1.out","w",stdout);
#endif

constexpr int maxn=4e5+10,mod=1e9+7;
constexpr int fpw(int a,int b,int res=1){
    for(;b;b>>=1,a=1ll*a*a%mod)
        if(b&1)res=1ll*res*a%mod;
    return res;
}

int n,m,Q,cnt;
int a[maxn],c[maxn],s[maxn],w[maxn];

int getpos(int lid,int rid,int y,int& k){
    auto chk=[&](int mid){return s[mid]-s[lid]<=k&&s[mid]-s[lid]+y-a[mid+1]+1>=k;};
    int l=lid+1,r=rid-1,res=lid;
    while(l<=r)if(int mid=(l+r)>>1;chk(mid))res=mid,l=mid+1;else r=mid-1;
    k-=s[res]-s[lid];
    return res;
}

int solve(int x,int y,int k){
    int lid=upper_bound(a+1,a+1+cnt,x)-a-1;
    int rid=upper_bound(a+1,a+1+cnt,y)-a-1;
    if(lid==rid)return c[lid]==0?0:fpw(2,k)-1;
    int tot=s[rid-1]-s[lid]+c[lid]*(a[lid+1]-x)+c[rid]*(y-a[rid]+1);
    if(tot>=k)return fpw(2,k)-1;
    int ans=0;
    if(c[lid]==0)tomin(k,y-a[lid+1]+1);
    else{
        int t=min(a[lid+1]-x,k);
        ans=(fpw(2,t)-1)%mod;
        k-=t;
        if(k==0)return ans;
    } 
    int res=lid+1==rid?lid:getpos(lid,rid,y,k);
    ans=1ll*ans*fpw(2,s[res]-s[lid])%mod;
    ans=(ans+fpw(2,s[res]-s[lid])-1)%mod;
    if(++res==rid){
        ans=1ll*ans*fpw(2,k)%mod;
        if(c[res]==1)ans=(ans+fpw(2,k)-1)%mod;
        return ans;
    }
    int t=k-(y-a[res+1]+1);
    ans=1ll*ans*fpw(2,t+a[rid]-a[res+1])%mod;
    ans=(ans+1ll*(w[res+1]-w[rid]+mod)*fpw(fpw(2,n-a[rid]+1),mod-2))%mod;
    ans=1ll*ans*fpw(2,y-a[rid]+1)%mod;
    if(c[rid]==1)ans=(ans+fpw(2,y-a[rid]+1)-1)%mod;
    return ans;
}

signed main(){
    cin.tie(0)->sync_with_stdio(0);
    // signed cse=1;cin>>cse>>ws;while(cse--)
[&](){
    cin>>n>>m>>Q;map<int,int> mp;
    for(int i=1,l,r;i<=m;i++)cin>>l>>r,mp[l]++,mp[r+1]++;
    for(auto it=mp.begin();it!=mp.end();)
        if(it->se&1)it->se=cnt^=1,it++;
        else it=mp.erase(it);
    if(!mp.count(1))mp[1]=0;
    for(cnt=0;auto [x,st]:mp)cnt++,a[cnt]=x,c[cnt]=st;
    for(int i=1;i<=cnt-1;i++)s[i]=(s[i-1]+c[i]*(a[i+1]-a[i]))%mod;
    for(int i=cnt-1;i>=1;i--)w[i]=(w[i+1]+1ll*c[i]*(fpw(2,a[i+1]-a[i])-1)*fpw(2,n-a[i+1]+1))%mod;
    for(int x,y,k;Q--;)cin>>x>>y>>k,cout<<solve(x,y,k)<<'\n';
}();
}
```
