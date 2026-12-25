分别按照温度排序，需要将 $a$ 中温度较高和较低的混合起来得到 $b$。

显然可以钦定混合顺序是单调的，用三指针模拟这个东西即可。

使用 `__float128`，$eps=10^{-12}$，qoj 过了。洛谷被卡常了，只能获得 96pts，谁能教我修一下。/ll

:::success[点击查看参考代码]
```cpp
#include<bits/stdc++.h>
#define rep(i,l,r) for(int i=(l),qwp=(r);i<=qwp;i++)
#define per(i,r,l) for(int i=(r),qwp=(l);i>=qwp;i--)
using namespace std;
namespace ax_by_c{
typedef __float128 db;
typedef pair<db,db> P;
constexpr db eps=1e-12;
constexpr int N=1e6+5;
db fr(){
    int n=0;char c=getchar();
    while(c<'0'||'9'<c)c=getchar();
    while('0'<=c&&c<='9')n=n*10+c-48,c=getchar();
    return n;
}
int n;
P a[N],b[N];
bool cmp(P x,P y){return x.second<y.second;}
db ABS(db x){return (x<0)?(-x):(x);}
void slv(){
    n=fr();
    rep(i,1,n){db x,y,z;x=fr(),y=fr(),z=fr(),a[i]={x,y},b[i]={x,z};}
    sort(a+1,a+1+n,cmp),sort(b+1,b+1+n,cmp);
    int pl=1,pr=1;
    rep(i,1,n){
        while(ABS(b[i].first)>eps){
            while(pl<=n&&ABS(a[pl].first)<=eps)pl++;
            if(a[pl].second>b[i].second)return (void)(puts("NIE"));
            if(a[pl].second==b[i].second){
                db w=min(a[pl].first,b[i].first);
                a[pl].first-=w,b[i].first-=w;
                continue;
            }
            while(pr<=n&&(a[pr].second<=b[i].second||ABS(a[pr].first)<=eps))pr++;
            if(pr>n)return (void)(puts("NIE"));
            db p=(a[pr].second-b[i].second)/(b[i].second-a[pl].second);
            db y=min({a[pl].first/p,a[pr].first,b[i].first/(p+1)});
            a[pl].first-=y*p,a[pr].first-=y,b[i].first-=y*(p+1);
        }
    }
    puts("TAK");
}
void main(){
    int T;T=fr();while(T--)slv();
}
}
int main(){
    auto ST=chrono::duration_cast<chrono::milliseconds>(chrono::system_clock::now().time_since_epoch()).count();
    // freopen("miracle.in","r",stdin);
    // freopen("miracle.out","w",stdout);
    ax_by_c::main();
    auto ED=chrono::duration_cast<chrono::milliseconds>(chrono::system_clock::now().time_since_epoch()).count();
    cerr<<"\nTIME:"<<ED-ST<<'\n';
    return 0;
}
/*
g++ -std=c++14 -O2 -Wall -Wextra "-Wl,--stack=256000000" miracle.cpp -o miracle.exe
miracle.exe
*/
```
:::
