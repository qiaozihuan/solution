# P15850 题解

## 思路

首先，我们考虑给定一个区间时，如何 $O(n)$ 求出答案。

对于这个问题，比较明显的贪心策略就是能删就删。考虑用栈维护现在还没删去的下标，每次如果栈顶颜色与当前颜色一样就把栈顶弹出，否则就把当前下标压入栈。

但题目的数据范围不允许 $O(nq)$ 的时间复杂度，考虑能不能把区间转成两个前缀相减。

先 $O(n)$ 一遍求出所有的前缀，我们考虑类似 Trie 树的方法，把所有前缀代表的栈都建到一棵树上去（具体建树方法可见代码）。

令 $pos[i]$ 表示 $1 \sim i$ 删除后剩下的栈栈顶元素在树上的编号，则 $dep[pos[i]]$ 就是 $1 \sim i$ 的答案。

然后就是一个十分神奇的结论：区间 $[l,r]$ 的答案就是树上 $pos[l-1]$ 与 $pos[r]$ 的距离。

这是我自己的理解方式：

树从根走到 $pos[r]$ 时，就可以看成在树上的简单路径上加上许多出去再回来的分支，然后重复经过的边不计入长度。

$[l,r]$ 就可以看成从根到 $pos[r]$ 时，走到 $pos[l-1]$ 时，之前的边都不管了（即把栈清空），再走到 $r$。

那这个过程也可以看成树上 $pos[l-1] \to pos[r]$ 的简单路径上，加上许多一来一回的分支，重复经过的边不计入长度。那么剩下的长度就是 $pos[l-1] \to pos[r]$ 路径的长度。

## 代码

```cpp
#include<bits/stdc++.h>
using namespace std;
const int N=1e6+5;
vector<int> g[N];
int c[N],pos[N],tot,fa[N][21],dep[N];
stack<int> s;
map<int,int> mp[N];
void dfs(int u,int f){
    for(int v:g[u]){
        if(v==f) continue;
        dep[v]=dep[u]+1,dfs(v,u);
    }
}
int lca(int u,int v){
    if(dep[u]<dep[v]) swap(u,v);
    int tmp=dep[u]-dep[v];
    for(int i=20;i>=0;i--) if(tmp&(1<<i)) u=fa[u][i];
    if(u==v) return u;
    for(int i=20;i>=0;i--) if(fa[u][i]!=fa[v][i]) u=fa[u][i],v=fa[v][i];
    return fa[u][0];
}
int dis(int u,int v){
    return dep[u]+dep[v]-2*dep[lca(u,v)];
}
int main(){
    int n,q;scanf("%d%d",&n,&q);
    for(int i=1;i<=n;i++) scanf("%d",&c[i]);
    int now=0;
    for(int i=1;i<=n;i++){
        if(s.empty()){
            if(!mp[now][c[i]]){
                mp[now][c[i]]=++tot,g[now].push_back(tot),g[tot].push_back(now);
                fa[tot][0]=now,now=tot,s.push(i);
            }else now=mp[now][c[i]],s.push(i);
        }else{
            if(c[s.top()]==c[i]) s.pop(),now=fa[now][0];
            else{
                if(!mp[now][c[i]]){
                    mp[now][c[i]]=++tot,g[now].push_back(tot),g[tot].push_back(now);
                    fa[tot][0]=now,now=tot,s.push(i);
                }else now=mp[now][c[i]],s.push(i);
            }
        }pos[i]=now;
    }
    dfs(0,-1);
    for(int j=1;j<21;j++) for(int i=1;i<=n;i++) fa[i][j]=fa[fa[i][j-1]][j-1];
    while(q--){
        int l,r;scanf("%d%d",&l,&r);
        if(l==1) printf("%d\n",dep[pos[r]]);
        else printf("%d\n",dis(pos[l-1],pos[r]));
    }
    return 0;
}
