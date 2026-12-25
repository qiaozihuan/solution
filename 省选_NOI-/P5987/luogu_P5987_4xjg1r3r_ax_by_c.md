CSP 前的模拟赛题，当时没找到。好多神人写线段树啊。。。

首先观察到两维互相独立，下面讨论一维的情况。

先离散化。对于每个区间，限制为其内部和外部不能同时选。使用异或哈希维护，给里面的位置异或一个随机权值，最后权值相同的位置可以一起选。

用 map 记一下即可，$O(n\log n)$。

:::success[点击查看参考代码]
```cpp
#include<bits/stdc++.h>
#define rep(i,l,r) for(int i=(l),qwp=(r);i<=qwp;i++)
#define per(i,r,l) for(int i=(r),qwp=(l);i>=qwp;i--)
#define clr clear
using namespace std;
namespace ax_by_c{
typedef unsigned long long ull;
typedef long long ll;
typedef pair<int,int> P;
constexpr int N=5e5+5;
mt19937_64 rng(time(0));
int fr(){
    int n=0;char c=getchar();
    while(c<'0'||'9'<c)c=getchar();
    while('0'<=c&&c<='9')n=n*10+c-48,c=getchar();
    return n;
}
int n,X,Y,hsh[N*2],hc,ansx,ansy;
P x[N],y[N];
ull w[N],v[N*2];
map<ull,int>cnt;
void main(){
    n=fr(),X=fr(),Y=fr();
    rep(i,1,n){
        x[i].first=fr(),y[i].first=fr(),x[i].second=fr(),y[i].second=fr();
        if(x[i].first>x[i].second)swap(x[i].first,x[i].second);x[i].second--;
        if(y[i].first>y[i].second)swap(y[i].first,y[i].second);y[i].second--;
        w[i]=rng();
    }
    hsh[++hc]=0,hsh[++hc]=X;rep(i,1,n)hsh[++hc]=x[i].first,hsh[++hc]=x[i].second+1;
    sort(hsh+1,hsh+1+hc),hc=unique(hsh+1,hsh+1+hc)-hsh-1;
    rep(i,1,n)v[lower_bound(hsh+1,hsh+1+hc,x[i].first)-hsh]^=w[i],v[lower_bound(hsh+1,hsh+1+hc,x[i].second+1)-hsh]^=w[i];
    rep(i,1,hc)v[i]^=v[i-1];rep(i,1,hc-1)cnt[v[i]]+=hsh[i+1]-hsh[i];
    for(auto it:cnt)ansx=max(ansx,it.second);
    hc=0,hsh[++hc]=0,hsh[++hc]=Y;rep(i,1,n)hsh[++hc]=y[i].first,hsh[++hc]=y[i].second+1;
    sort(hsh+1,hsh+1+hc),hc=unique(hsh+1,hsh+1+hc)-hsh-1;
    rep(i,1,hc)v[i]=0;rep(i,1,n)v[lower_bound(hsh+1,hsh+1+hc,y[i].first)-hsh]^=w[i],v[lower_bound(hsh+1,hsh+1+hc,y[i].second+1)-hsh]^=w[i];
    rep(i,1,hc)v[i]^=v[i-1];cnt.clr();rep(i,1,hc-1)cnt[v[i]]+=hsh[i+1]-hsh[i];
    for(auto it:cnt)ansy=max(ansy,it.second);
    printf("%lld\n",(ll)ansx*ansy);
}
}
int main(){
    auto ST=chrono::duration_cast<chrono::milliseconds>(chrono::system_clock::now().time_since_epoch()).count();
    // freopen("fishing.in","r",stdin);
    // freopen("fishing.out","w",stdout);
    ax_by_c::main();
    auto ED=chrono::duration_cast<chrono::milliseconds>(chrono::system_clock::now().time_since_epoch()).count();
    cerr<<"\nTIME:"<<ED-ST<<'\n';
    return 0;
}
/*
g++ -std=c++14 -O2 -Wall -Wextra "-Wl,--stack=256000000" fishing.cpp -o fishing.exe
fishing.exe
*/
```
:::
