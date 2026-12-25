这好像是 Day1 的签到？

为啥允许你试错 $2 \times n$ 次？

可以联想到欧拉序与 dfs 序，你发现假若从根（这里钦定 $1$ 为根）出发，每次走 dfs 序上的下一个点（将这个点的编号记录在 01 串中），假若这个点不在当前点的出边中就跳回当前点父亲，你发现你跳的过程等价于跳欧拉序，因此询问次数就是欧拉序长度也就是 $2 \times n$，但是你可能不在根出发，不过你发现每个点可以记录两个编号信息，于是再将一个点在树上的父亲的编号记录进这个点的 01 串中，每次先跳到根即可。

下面给出 qoj 上评测通过的代码。


```cpp
#include<bits/stdc++.h>
#include "speedrun.h"
using namespace std;
const int maxn = 1e3+114;
vector<int> E[maxn];
int dfn[maxn],node[maxn],dfncnt;
int fa[maxn];
void dfs(int u){
    dfn[u]=++dfncnt;
    node[dfncnt]=u;
    for(int v:E[u]){
        if(v!=fa[u]){
            fa[v]=u;
            dfs(v);
        }
    }
}
void assignHints(int subtask, int N, int A[], int B[]){
    for(int i=1;i<N;i++) E[A[i]].push_back(B[i]),E[B[i]].push_back(A[i]);
    dfs(1);
    setHintLen(20);
    for(int i=1;i<=N;i++){
        for(int j=0;j<10;j++){
            if((1<<j)&fa[i]) setHint(i,j+1,1);
        }        
        for(int j=0;j<10;j++){
            if((1<<j)&node[dfn[i]+1]) setHint(i,j+11,1);
        }
    }
}
void speedrun(int subtask, int N, int start ){
    int now=start;
    while(now!=1){
        int to=0;
        for(int j=0;j<10;j++) to+=(1<<j)*getHint(j+1);
        goTo(to);
        now=to;
    }
    int nxt=0;
    for(int j=0;j<10;j++) nxt+=(1<<j)*getHint(j+11);
    while(nxt!=0){
        while(goTo(nxt)==false){
            //跳回父亲
            int lst=0;
            for(int j=0;j<10;j++) lst+=(1<<j)*getHint(j+1);
            goTo(lst);
        }
        now=nxt;
        //确定 dfn 序上下一个点
        nxt=0;
        for(int j=0;j<10;j++) nxt+=(1<<j)*getHint(j+11);
    }
    return ;
}
```
