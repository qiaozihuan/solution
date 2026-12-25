## Solution
注意到 $1000<2^{10}$，也就是每个节点恰好能存两个 $\le n$ 的整数。

无根树不好考虑，先钦定 $1$ 为根转化成有根树。

首先，每个点可以先记一个父亲，这样就可以一路跳到根，**解决了不知道出发点的问题**。

我们只需要再记一下每个点的 dfs 序后继。不断尝试走向后继，失败了就跳父亲，继续试。

因为我们从根开始 dfs，每问一次就走一步，一共 $2N-2$ 步，因此试错次数 $<2N$，可以通过。
## Code
```cpp
#include "speedrun.h"
#include <bits/stdc++.h>
#define rep(i,a,b) for(int i(a);i<b;++i)
#define rept(i,a,b) for(int i(a);i<=b;++i)
#define eb emplace_back
using namespace std;
constexpr int MAXN=1e3+5;
vector<int> g[MAXN];
int lst;
void setNum(int u,int k,int x){
    rep(i,0,10) setHint(u,k*10+i+1,x>>i&1);
}
int getNum(int k){
    int res=0;
    rep(i,0,10) res|=int(getHint(k*10+i+1))<<i;
    return res;
}
void dfs(int u,int pre){
    setNum(u,0,pre);
    if(lst) setNum(lst,1,u);
    lst=u;
    for(int v:g[u]) if(v^pre) dfs(v,u);
}
void assignHints(int subtask,int N,int A[],int B[]){
    setHintLen(20);
    rept(i,1,N) g[i].clear();
    rep(i,1,N) g[A[i]].eb(B[i]),g[B[i]].eb(A[i]);
    dfs(1,0);
}
void speedrun(int subtask,int N,int start){
    assert(getLength()==20);
    int t;
    while(t=getNum(0)) goTo(t);
    while(t=getNum(1)) while(!goTo(t)) goTo(getNum(0));
}
```
