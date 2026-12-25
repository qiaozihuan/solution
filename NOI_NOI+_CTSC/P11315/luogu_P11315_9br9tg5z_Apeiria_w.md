那么有趣的翻译怎么没了？

这道题关键在于调用 goTo 后 homura 能知道有没有成功，注意到 $10^3 \approx 2^{10}$，$L \le 20$ 刚好能存下两个数，那么我们以 $1$ 为根，让 madoka 先在每个点存一个它的父亲。然后不难想到按照 dfs 序遍历每个点，在每个点的第二个位置存它 dfs 序上的下一个点。轮到 humora 的时候先让她沿父亲走到根，然后尝试去走到下一个点，如果失败了就跳父亲直到能走到。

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
#define rg(x) x.begin(),x.end()
#define pc(x) __builtin_popcount(x)
#define mems(a,x) memset(a,x,sizeof(a))
#define rep(i,a,b) for(int i=(a);i<=(b);++i)
#define _rep(i,a,b) for(int i=(a);i>=(b);--i)
#define debug(...) fprintf(stderr,__VA_ARGS__)
#define FIO(FILE) freopen(FILE".in","r",stdin),freopen(FILE".out","w",stdout)
using namespace std;

#include "speedrun.h"

const int N=1e3+10;
vector<int> g[N],vt;

void dfs(int u,int fa){
    vt.eb(u);
    rep(i,0,9) setHint(u,i+1,fa>>i&1);
    for(int v:g[u])if(v!=fa) dfs(v,u);
}

void assignHints(int subtask, int n, int A[], int B[]){
    setHintLen(20);
    rep(i,1,n-1){
        int u=A[i],v=B[i];
        g[u].eb(v);g[v].eb(u);
    }
    dfs(1,0);
    rep(i,1,n-1){
        int x=vt[i-1],y=vt[i];
        rep(j,0,9) setHint(x,j+11,y>>j&1);
    }
}

int get(int u,int k){
    int r=0;
    _rep(i,k+9,k) r=(r<<1)|getHint(i);
    return r;
}

void speedrun(int subtask, int n, int u){
    for(;get(u,1);) assert(goTo(u=get(u,1)));
    rep(i,1,n-1){
        int f=get(u,11);
        while(1){
            if(!goTo(f)) assert(goTo(u=get(u,1)));
            else{u=f;break;}
        }
    }
}

```
