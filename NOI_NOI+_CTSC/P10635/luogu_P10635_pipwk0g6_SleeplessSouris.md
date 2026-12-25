被猜猜猜题硬控二十分钟，还是太菜了！

首先，操作前一共有 $2^{n^2}$ 个不同的状态。

其次，你发现在每个位置上操作两次相当于没变，因此不同的最简操作数量也是 $2^{n^2}$。

最后，你发现每个初始状态都是有解的，因为你可以对于一个是 $1$ 的位置 $(i,j)$，将所有的 $(x,y)$ 都操作一遍，其中 $x=i$ 或 $y=j$，这样就实现了翻转一个位置。

因此一种初始状态对应了一种最简操作方案，直接求出这个方案就行了，只需要统计每行每列的 $1$ 个数即可。时间复杂度 $\mathcal O(n^2)$。

```cpp
#include<bits/stdc++.h>
typedef long long ll;
typedef long double ld;
typedef unsigned long long ull;
#define pii pair<ll,ll>
#define rep(i,a,b) for(ll i=(a);i<=(b);++i)
#define per(i,a,b) for(ll i=(a);i>=(b);--i)
using namespace std;
bool Mbe;
ll read(){
    ll x=0,f=1;char ch=getchar();
    while(ch<'0'||ch>'9'){if(ch=='-')f=-1;ch=getchar();}
    while(ch>='0'&&ch<='9'){x=x*10+ch-'0';ch=getchar();}
    return x*f;
}
void write(ll x){
    if(x<0)putchar('-'),x=-x;
    if(x>9)write(x/10);
    putchar(x%10+'0');
}
const ll N=1009;
ll n,R[N],C[N],ans;
char s[N][N];
bool Med;
int main(){
    cerr<<fabs(&Med-&Mbe)/1048576.0<<"MB\n";
    n=read();
    rep(i,1,n)scanf("%s",s[i]+1);
    rep(i,1,n){
        rep(j,1,n){
            if(s[i][j]=='1')R[i]++,C[j]++;
        }
    }
    rep(i,1,n){
        rep(j,1,n){
            if((s[i][j]-'0'+R[i]+C[j])&1)ans++;
        }
    }
    write(min(n*n-ans,ans));
    return 0;
}
```
