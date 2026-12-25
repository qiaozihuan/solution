首先，这种 $O(n^2)$ 级别个数求第 $k$ 小的套路转化是二分答案，将问题转化为判定性问题，也就是数数。我们只需要判断是否有至少 $k$ 个值满足 $\le mid$。

这个计数问题看着复杂，可能有 $3$ 种权值。我们不妨设 $I=[x,x+r-1],J=[y,y+r-1],s_{0/1/2,i}=\sum_{j=1}^i{a_{0/1/2,j}}$，然后分类讨论。

- $I$ 与 $J$ 无交。\
  此时 $W(I,J)=s_{1,x+r-1}-s_{1,x-1}+s_{0,x-1}+s_{0,y-1}-s_{0,x+r-1}+s_{1,y+r-1}-s_{1,y-1}+s_{0,n}-s_{0,y+r-1}\ge mid$。我们发现这个式子里有大量的 $f_{1,pos}-f_{0,pos}$ 状物出现，于是我们考虑令 $a_{1,i}\leftarrow a_{1,i}-a_{0,i}$ 来看待这个式子。由于 $\sum a_{0,i}$ 无论如何都会取到，不影响大小关系，所以忽略。
  于是 $W(I,J)=s_{x+r-1}-s_{x-1}+s_{y+r-1}-s_{y-1}\ge mid$。令 $f_x=s_{x+r-1}-s_{x-1}$，则 $f_x+f_y\ge mid$。现在我们有两维限制，一维是这个前缀和的限制，另一维是 $y-x\ge r$。我们按照下标顺序加入，离散化后维护值域即可。
- $I$ 与 $J$ 有交。\
  我们对 $a_{2,i}$ 做同样的操作。$W(I,J)=f_x+f_y-(s_{1,x+r-1}-s_{1,y-1})+(s_{2,x+r-1}-s_{2,y-1})$。设 $g_x=f_x+s_{2,x+r-1}-s_{1,x+r-1},h_x=f_x+s_{1,x-1}-s_{2,x-1}$，则 $g_x+h_y\ge mid,y-x<r$。这又是一个二维数点，同样的办法维护即可。

于是做完了。时间复杂度 $O(n\log n\log V)$。
```cpp
#include<bits/stdc++.h>
#ifndef __linux__
#define gc getchar
#define pc putchar
#else
#define gc getchar_unlocked
#define pc putchar_unlocked
#endif
#define ll long long
#define i128 __int128
#define ull unsigned long long
#define ui unsigned int
#define pii pair<int,int>
#define pll pair<ll,ll>
#define pull pair<ull,ull>
#define db double
#define ld long double
#define fi first
#define se second
#define rep(i,a,b) for(int i=a;i<=b;++i)
#define per(i,a,b) for(int i=a;i>=b;--i)
#define debug(x) cerr<<#x<<'='<<x<<'\n'
using namespace std;
namespace IO{
    template<typename T>
    inline void read(T &x){
        x=0;bool f=1;
        char c=gc();
        while(c<'0'||c>'9'){if(c=='-')f=0;c=gc();}
        while(c>='0'&&c<='9') x=(x<<1)+(x<<3)+(c^48),c=gc();
        x=f?x:-x;
    }
    template<typename T>
    void write(T x){
        if(x<0) pc('-'),x=-x;
        if(x>9) write(x/10);
        pc(x%10+'0');
    }
    inline void read(char &x){while(isspace(x=gc()));}
    inline void read(string &x){
        x.clear();
        char c=gc();
        while(isspace(c)&&c!=EOF) c=gc();
        while(!isspace(c)&&c!=EOF) x.push_back(c),c=gc();
    }
    inline void write(char x){pc(x);}
    inline void write(string x){for(auto c:x) pc(c);}
};using namespace IO;
const int N=3e4+5;
int n,r,cf,cg;ll k;
ll s[3][N],f[N],g[N],h[N],bf[N],bg[N],a[N],b[N],c[N];
struct BIT{
    int c[N];
    inline void clear(){rep(i,1,n)c[i]=0;}
    inline int lb(int x){return x&-x;}
    inline void add(int x,int k){for(;x<=n;x+=lb(x))c[x]+=k;}
    inline int ask(int x){int ans=0;for(;x;x-=lb(x))ans+=c[x];return ans;}
}bit;
inline bool check(ll mid){
    bit.clear();
    ll cnt=0;
    int j=n-r+1;
    per(i,n-r+1,1){
        while(j>=1&&j>=i+r) bit.add(f[j],1),--j;
        int p=upper_bound(bf+1,bf+cf+1,mid-bf[f[i]])-bf-1;
        if(p) cnt+=bit.ask(p);
    }
    bit.clear();
    rep(i,1,n-r+1){
        if(i>1) bit.add(g[i-1],1);
        if(i>r) bit.add(g[i-r],-1);
        int p=upper_bound(bg+1,bg+cg+1,mid-h[i])-bg-1;
        if(p) cnt+=bit.ask(p);
    }
    return cnt>=k;
}
signed main(){
    read(n),read(r),read(k);
    rep(i,1,n) read(a[i]),a[0]+=a[i];
    rep(i,1,n) read(b[i]),b[i]-=a[i],s[1][i]=s[1][i-1]+b[i];
    rep(i,1,n) read(c[i]),c[i]-=b[i]+a[i],s[2][i]=s[2][i-1]+c[i];
    rep(i,1,n-r+1) f[i]=bf[++cf]=s[1][i+r-1]-s[1][i-1],g[i]=bg[++cg]=s[2][i+r-1]-s[1][i-1],h[i]=bf[i]+s[1][i-1]-s[2][i-1];
    sort(bf+1,bf+cf+1),sort(bg+1,bg+cg+1);
    cf=unique(bf+1,bf+cf+1)-bf-1,cg=unique(bg+1,bg+cg+1)-bg-1;
    rep(i,1,n-r+1) f[i]=lower_bound(bf+1,bf+cf+1,f[i])-bf;
    rep(i,1,n-r+1) g[i]=lower_bound(bg+1,bg+cg+1,g[i])-bg;
    ll l=0,r=3e10,ans=0;
    while(l<=r){
        ll mid=(l+r)>>1;
        if(check(mid)) r=mid-1,ans=mid;
        else l=mid+1;
    }
    write(ans+a[0]);
    return 0;
}
```
