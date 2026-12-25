bitset 做法。

整理下题意：两个序列 $a,b$，dp 为 $f_{i,S}$ 表示 $[1,i]$ 背包里装的物品集合为 $S$，转移是 $f_{i,S}\to f_{i+1,S}$，如果 $|S|\le b_i$，则 $f_{i,S}\to f_{i+1,S\cup a_i}$。转移结束后对 $f_{i+1}$ 做一遍高维后缀和。

大力 bitset 优化。首先只有 $S\cap a_i=\empty$ 的转移才有用，想个办法提取出所有的 $|S|\le b_i$ 且 $S\cap a_i=\empty$。前者可以预处理 $x+1$ 个 bitset，后者考虑把 $[0,64)$ 内所有与 $a_i$ 无交的数找出来，记作 $T$。枚举高位与 $a_i$ 无交的同时让后 $6$ 位与 $T$ 取交即可，需要手写 bitset。

由于 $S\cap a_i=\empty$，所以 $S\cup a_i=S+a_i$，直接用 bitset 左移 $S$ 位。

最后高维后缀和的部分暴力 dfs 枚举子集，当遇到 $f_{S}=1$ 时直接返回，这部分复杂度为 $O(x2^x)$。

总复杂度 $O(\frac{n2^x}{w}+x2^x)$，可以通过所有 subtask。

::::info[code]
```cpp
#include<set>
#include<map>
#include<queue>
#include<ctime>
#include<cstdio>
#include<vector>
#include<random>
#include<cassert>
#include<cstring>
#include<algorithm>
#include<tr2/dynamic_bitset>
#define fi first
#define se second
#define ep emplace
#define ll long long
#define ull unsigned ll
#define eb emplace_back
#define pii pair<int,int>
#define rg(x) x.begin(),x.end()
#define pc(x) __builtin_popcount(x)
#define rep(i,a,b) for(int i=a;i<=(b);++i)
#define per(i,a,b) for(int i=a;i>=(b);--i)
#define debug(...) fprintf(stderr,__VA_ARGS__)
#define FIO(FILE) freopen(FILE".in","r",stdin),freopen(FILE".out","w",stdout)
using namespace std;
bool __st;
inline int read(){
    char c=getchar();int f=1,x=0;
    while(c<'0'||c>'9'){if(c=='-') f=-1;c=getchar();}
    while(c>='0'&&c<='9'){x=(x<<3)+(x<<1)+(c^48);c=getchar();}
    return x*f;
}
const int N=1e5+10,mod=998244353;
int n,v,m,a[20];
ull f[1<<13],h[20][1<<13];
void dfs(int s){
    f[s>>6]|=1ll<<(s&63);
    rep(i,0,m-1)if(s>>i&1){
        int t=s^(1<<i);
        if(~f[t>>6]>>(t&63)&1) dfs(t);
    }
}
void misaka(int _ID){
    n=read(),v=read(),m=read();
    rep(s,0,(1<<m)-1)rep(i,pc(s),m) h[i][s>>6]|=1ll<<(s&63);
    rep(i,0,m-1) a[i]=read();
    f[0]=1;
    rep(i,1,n){
        int s=0,k=0;
        rep(j,0,m-1){
            int c=read();
            s|=min(1,c)<<j,k+=c;
        }
        k=min(m,v-k);
        ull V=(s^63)&63,T=0;
        for(int i=V;;i=(i-1)&V){
            T|=1ll<<i;
            if(!i) break;
        }
        int x=s>>6,y=s&63;ull t=(1ull<<y)-1;
        vector<int> vt;
        int R=((1<<m)-1^s)>>6;
        for(int i=R;;i=(i-1)&R){
            ull p=~f[i+x],q=~f[i+x+1],u=f[i]&h[k][i]&T;
            if(!y) u&=p;
            else u&=(p>>y)|((q&t)<<64-y);
            for(;u;u&=u-1) vt.eb(__builtin_ctzll(u)+(i<<6)+s);        
            if(!i) break;
        }
        for(int s:vt) dfs(s);
    }
    int mx=0;
    rep(s,0,(1<<m)-1)if(f[s>>6]>>(s&63)&1){
        int sum=0;
        rep(i,0,m-1)if(s>>i&1) sum+=a[i];
        mx=max(mx,sum);
    }
    printf("%d",mx);
}
bool __ed;
signed main(){
    #ifdef LOCAL_MSK
    atexit([](){
    debug("\n%.3lfs  ",(double)clock()/CLOCKS_PER_SEC);
    debug("%.3lfMB\n",abs(&__st-&__ed)/1024./1024);});
    #endif
    
    int T=1;
    rep(i,1,T) misaka(i);
    return 0;
}

```
::::
