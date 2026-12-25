[题目传送门](https://www.luogu.com.cn/problem/P9507)。

## 思路

首先若 $\gcd[l,r]=a_r$，那么 $\forall i\in[l,r],a_r\mid a_i$。

本题要构造的二叉搜索树满足：对于一个点 $v$，其父亲为 $u$，有 $S_u\mid S_v$。

由于整除有传递性，不难想到在偏序集 $(S,\mid)$ 上构建笛卡尔树，和构建普通笛卡尔树的过程一样，我们维护一条最右链。

假设当前要插入的节点为 $u$。

- 如果 $S_u$ 刚好可以被最右链末端的权值 $w$ 整除，那么将 $u$ 加到最右链末端中。


- 否则在最右链上找到一个点 $j$ 使得 $S_j\mid S_u$，让 $j$ 的右儿子当做 $u$ 的左儿子，$j$ 的右儿子为 $u$。

- 如果两者都不满足，那么将 $u$ 作为该树的根节点。

```cpp
#include <bits/stdc++.h>
#define ll long long
using namespace std;

int query(int a,int b,int c,int d);
int solve(int N,int *Left,int *Right){
    stack<int>stk;
    
    for(int i=0;i<N;i++) Left[i]=Right[i]=-1;

    stk.push(0);
    for(int i=1;i<N;i++){
        while(!stk.empty()){
            if(query(i,i,stk.top(),i)) Left[i]=stk.top(),stk.pop();
            else break;
        }
        if(!stk.empty()) Right[stk.top()]=i;
        stk.push(i);
    }
    int rt;
    while(!stk.empty()) rt=stk.top(),stk.pop();
    return rt;
}

```
