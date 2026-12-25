有趣的交互，但感觉这个数据随机提示性太强了，改成交互库不自适应的话就好些了。

首先我们可以问 $\lfloor \dfrac n 2 \rfloor$ 次确定一个奇数的具体值，同时我们还能把偶数的序列分成两部分：大于这个奇数和小于这个奇数。假如我们确定了 $k$ 个奇数，那么偶数序列就会被分成 $k+1$ 分。当 $k$ 比较大时，如果我们想再确定一个奇数，那么把偶数序列全跟它比较一次实在太浪费了。考虑在这 $k+1$ 个部分上二分，我们在一个块内随便问一个位置，就能知道这个奇数所在的块的位置是 $\le $ 这个块还是 $\ge$ 这个块，最后剩不超过两个块时暴力找。由于数据随机，所以复杂度为 $O(\sum \dfrac n i)=O(n \ln n)$。

实现可以偷懒使用 vector，不需要平衡树。

```cpp
#include <set>
#include <map>
#include <queue>
#include <ctime>
#include <cstdio>
#include <vector>
#include <cassert>
#include <cstring>
#include <algorithm>
#define fi first
#define se second
#define ep emplace
#define MISAKA main
#define ll long long
#define eb emplace_back
#define pii pair<int,int>
#define rep(i,a,b) for(int i=a;i<=b;++i)
#define _rep(i,a,b) for(int i=a;i>=b;--i)
#define debug(...) fprintf(stderr,__VA_ARGS__)
#define FIO(FILE) freopen(FILE".in","r",stdin),freopen(FILE".out","w",stdout)
using namespace std;
bool __st;
inline int read(){
    char ch=getchar();int f=1,x=0;
    while(ch<'0'||ch>'9'){if(ch=='-') f=-1;ch=getchar();}
    while(ch>='0'&&ch<='9'){x=(x<<3)+(x<<1)+(ch^48);ch=getchar();}
    return x*f;
}
const int N=1e5+10,mod=998244353;
int a[N],p[N],e[N],o[N],n,m;
struct node{int l,r,v;
    node(int a=0,int b=0,int c=0){l=a,r=b,v=c;}
};vector<node> v;
bool ask(int x,int y){
    printf("? %d %d\n",x,y);fflush(stdout);
    char c[5];scanf("%s",c);
    return c[0]=='>';
}
void misaka(){
    n=read(),m=(n+1)/2,n-=m;
    if(n+m==1){printf("! 1");return;}
    rep(i,1,n) p[i]=i;
    v.eb(0,0,0);v.eb(1,n,0);
    rep(i,1,m){
        int l=1,r=v.size()-1,f=0;
        while(r-l>1){
            int mid=l+r>>1;
            if(ask(p[v[mid].l],i)) r=mid;
            else l=mid;
        }
        rep(t,l,r){
            vector<int> L,R;
            int x=v[t].l,y=v[t].r,c=v[t].v;
            rep(j,x,y){
                if(ask(p[j],i)) R.eb(p[j]);
                else L.eb(p[j]),c++;
            }
            if(L.size()&&R.size()){
                o[i]=2*c+1;
                int k=L.size();
                rep(j,x,x+k-1) p[j]=L[j-x];
                rep(j,x+k,y) p[j]=R[j-x-k];
                v[t].r=x+k-1;
                v.ep(v.begin()+t+1,node(x+k,y,c));
                f=1;break;
            }
        }
        if(!f){
            if(ask(1,i)) o[i]=1;
            else o[i]=n+m;
        }
    }
    for(auto [l,r,v]:v)if(l) e[p[l]]=2*v+2;
    printf("! ");
    rep(i,1,n) printf("%d ",e[i]);fflush(stdout);
    rep(i,1,m) printf("%d ",o[i]);fflush(stdout);
}
bool __ed;
signed MISAKA(){
    #ifdef LOCAL_MSK
    atexit([](){
    debug("\n%.3lfs  ",(double)clock()/CLOCKS_PER_SEC);
    debug("%.3lfMB\n",abs(&__st-&__ed)/1024./1024);});
    #endif
    
    int T=1;
    while(T--) misaka();
    return 0;
}
```
