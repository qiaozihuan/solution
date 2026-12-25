出题人想表达什么啊？

考虑最后一定是划分然后每段变成单个，打表可以发现 $|s|\ge 4$ 时一定可以任意变成 $0,1$。

考虑判定，按顺序扫维护可能结尾集合 $S$，则 $x\ge\min S+3$ 时必有 $x\in S$，

即只需要记录 $\min S=x$ 以及 $x+1,x+2$ 是否在 $S$ 中，就得到了 $O(n)$ 状态数的判定自动机。

直接转移单次大常数 $O(1)$，时间复杂度 $O(n)$。

```cpp
#include<bits/stdc++.h>
#define rep(i,l,r) for(int qwp=(r),i=(l);i<=qwp;i++)
#define per(i,r,l) for(int qwp=(l),i=(r);i>=qwp;i--)
#define pb push_back
using namespace std;
constexpr int N=2e5+5,mod=998244353;
inline int red(int x){return x>=mod?x-mod:x;}
inline void inc(int &x,int y){x=red(x+y);}
inline void dec(int &x,int y){x=red(x+mod-y);}
bool dfs(int l,int s,int v){
    if(l==1)return s==v;
    rep(i,0,l-2){
        int x=s&((1<<i)-1),y=s>>i;
        bool p=y&1,q=y&2;y>>=2;
        int t=(y<<1|(!(p|q)))<<i|x;
        if(dfs(l-1,t,v))return 1;
    }
    return 0;
}
bool vli[4][1<<3][2];
void Init(){rep(l,1,3)rep(s,0,(1<<l)-1)rep(v,0,1)vli[l][s][v]=dfs(l,s,v);}
int n,a[N],f[N][4];
inline int get(int l,int r){int w=0;per(i,r,l)w=w<<1|a[i];return w;}
inline bool check(int l,int r,int v){return l>r?0:r-l+1>3?1:vli[r-l+1][get(l,r)][v];}
void slv(){
    cin>>n;rep(i,1,n){char c;cin>>c;a[i]=c-'0';}
    rep(i,1,n)rep(j,0,3)f[i][j]=0;
    rep(v,0,1){
        int w=1;while(w<=n&&!check(1,w,v))w++;if(w>n)continue;
        int t=0;rep(_,1,2)if(w+_<=n)if(check(1,w+_,v))t|=1<<_-1;
        inc(f[w][t],1);
    }
    rep(i,1,n)rep(j,0,3)if(f[i][j]){
        vector<int>s={i};rep(w,1,2)if(j>>w-1&1)s.pb(i+w);rep(w,3,5)if(i+w<=n)s.pb(i+w);
        rep(v,0,1){
            int w=i;for(bool o=0;!o&&++w<=n;)for(auto S:s)o|=check(S+1,w,v);if(w>n)continue;
            int t=0;rep(_,1,2)if(w+_<=n)for(auto S:s)if(check(S+1,w+_,v))t|=1<<_-1;
            inc(f[w][t],f[i][j]);
        }
    }
    int ans=0;rep(i,1,n)rep(j,0,3)if(i<=n-3||i==n||(j>>(n-i-1)&1))inc(ans,f[i][j]);
    cout<<ans<<'\n';
}
int main(){
    cin.tie(0)->sync_with_stdio(0);
    Init();int T;cin>>T;while(T--)slv();
    return 0;
}
/*
ulimit -s 1048576
g++ -O2 -std=c++14 -fsanitize=address,leak,undefined A.cpp -o %;size %;time ./% < A.in > A.out;rm %
*/
```
