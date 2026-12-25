这种题咋训啊？

通信题 trick：把 $(key,val)$ 看成点值然后插出别的点值进行传输。这样的好处是不需要显式传 $key$，且多传了也没关系。

本题限制只能传 $750$ 个数，考虑传 $150$ 个点值每个重复 $5$ 次。由于随机替换可以认为不可能相同，即出现 $\ge 2$ 次就认为是正确数值。

算一下可知寄的概率非常小，可以接受。不要干一些很宋的事情（比如多次算同一个点值）就不会被卡常。

:::success[点击查看参考代码]
```cpp
#include<bits/stdc++.h>
#define TIME chrono::duration_cast<chrono::milliseconds>(chrono::high_resolution_clock::now().time_since_epoch()).count()
#define rep(i,l,r) for(int qwp=(r),i=(l);i<=qwp;i++)
#define per(i,r,l) for(int qwp=(l),i=(r);i>=qwp;i--)
#define pb push_back
using namespace std;
namespace ax_by_c{
typedef long long ll;
typedef pair<ll,ll> pii;
typedef vector<int> arr;
constexpr ll mod=998244353;
constexpr int N=105;
inline void inc(ll &x,ll y){x=((x+y<mod)?(x+y):(x+y-mod));}
inline void dec(ll &x,ll y){x=((x<y)?(x+mod-y):(x-y));}
inline void mul(ll &x,ll y){x=x*y%mod;}
inline ll ksm(ll a,ll b,ll p){a%=p;ll r=1;while(b){if(b&1)r=r*a%p;a=a*a%p,b>>=1;}return r%p;}
inline ll inv(ll x){return ksm(x,mod-2,mod);}
namespace LAG{
int n;ll x[N],finv[N],ff[N];
inline void Init1(const vector<pii> &a){
    n=a.size();rep(i,1,n)x[i]=a[i-1].first;
    finv[0]=1;rep(i,1,n)finv[i]=finv[i-1]*i%mod;finv[n]=inv(finv[n]);per(i,n,1)finv[i-1]=finv[i]*i%mod;
    rep(i,1,n)ff[i]=(((n-i)&1)?(mod-finv[i-1]*finv[n-i]%mod):(finv[i-1]*finv[n-i]%mod))*a[i-1].second%mod;
}
inline void Init2(const vector<pii> &a){
    n=a.size();rep(i,1,n)x[i]=a[i-1].first;
    rep(i,1,n){ff[i]=1;rep(j,1,n)if(i!=j)mul(ff[i],x[i]+mod-x[j]);ff[i]=inv(ff[i])*a[i-1].second%mod;}
}
inline ll cal(ll w){
    w=w%mod+mod;ll ans=0,p=1;rep(i,1,n)mul(ans,w-x[i]),inc(ans,p*ff[i]%mod),mul(p,w-x[i]);
    return ans;
}
}
arr Encode(const arr &a){
    vector<pii>A;rep(i,1,100)A.pb({i,a[i-1]});
    LAG::Init1(A);arr b;rep(i,1,150){ll w=LAG::cal(i);rep(j,1,5)b.pb(w);}return b;
}
arr Decode(const arr &a){
    vector<pii>A;for(int i=1,l=0,r=4;i<=150;i++,l+=5,r+=5){map<int,int>cnt;rep(j,l,r)cnt[a[j]]++;for(auto it:cnt)if(it.second>=2)A.pb({i,it.first});}
    while(A.size()>100)A.pop_back();LAG::Init2(A);arr b;rep(i,1,100)b.pb(LAG::cal(i));return b;
}
mt19937_64 rng(TIME);
void main(){
    int T=10000;
    cin>>T;
    rep(_,1,T){
        arr a;rep(_,1,100)a.pb(rng()%mod);
        arr b=Encode(a);for(auto &it:b)if(rng()&1)it=rng()%mod;Encode(a);Encode(a);
        arr c=Decode(b);assert(a==c);
        cerr<<_<<((a==c)?("AC"):"WA")<<'\n';
        if(!(_%500))cerr<<_<<'\n';
    }
}
}
// int main(){
//     auto _Tst=TIME;
//     ax_by_c::main();
//     auto _Ted=TIME;
//     cerr<<"\nTIME:"<<_Ted-_Tst<<'\n';
//     return 0;
// }
vector<int>Encode(vector<int>vec){return ax_by_c::Encode(vec);}
vector<int>Decode(vector<int>vec){return ax_by_c::Decode(vec);}
/*
ulimit -s 2048
g++ -O2 -std=c++14 -static A.cpp -o A.exe
g++ -O2 -std=c++14 -fsanitize=address,leak,undefined A.cpp -o A.exe
./A.exe
*/
```
:::
