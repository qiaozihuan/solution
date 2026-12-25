## 前言

一开始 Mila 想强制让我再 check 一次被我拒绝了。

赛后？这个怎么是紫，不是说好的蓝来着么？算了加到做题计划吧。

## 题目分析

怎么还有一种做法这么简单。

一种错误的想法是每个树做一次，然后归并。由于你树的话必定选 $l$ 个，可能选 $l+1$ 个的时候如果这个数比较小更优。

那就考虑整体怎么做，肯定是尝试加一个数然后 check 是否合法，这是字典序题的套路。但是存在于序列后面这个条件比较【Mila】，不太容易做。但有一个比较显然的性质是根一定是最后一个选或者不选。

考虑一开始其实除了根啥都能选，所以把除了根的点全部加进堆里。

然后当目前选定的点数量是 $l-1$ 的时候可以把根加入堆里。

如果选定的点是 $r-1$ 那此时必须一次直接结束这棵树的选择。这时候点需要满足两个条件：
1. 是所有需要祖先在后面的点的祖先；
2. 这个点加入之后不需要其他祖先放后面（这个条件比较【Mila】我因为这个调了很久）；

如果选择了根等价于把当前选择的点数设置成 $r$。同时当前选了 $r$ 个点时这个树就结束了。

每棵树都结束了此时必然最优，不需要让堆全弹完。

维护的话可以用 `set` 维护需要祖先在后面的位置。用 BIT 维护每个位置被祖先覆盖了几次从而更新（不过好像直接打标记是线性？）。求公共祖先可以直接暴力，反正每个树只会算一次。

时间复杂度 $O(n\log n)$。

## 代码

```cpp
#include<bits/stdc++.h>
using namespace std;
constexpr int N=5e5+1;
int n,fa[N],l[N],r[N],cnt[N],rt[N],isok[N],lftrt,dfn[N],lstd[N],dtot,sum[N],bit[N];
priority_queue<int,vector<int>,greater<int> >heap;
set<int>needancestor;
vector<int>son[N],ans;
void add(int l,int r){
    #define lowbit(x) ((x)&(-(x)))
    for(int x=l;x<=n;x+=lowbit(x))
        bit[x]++;
    for(int x=r+1;x<=n;x+=lowbit(x))
        bit[x]--;
    return;
    #undef lowbit
}
int query(int x){
    #define lowbit(x) ((x)&(-(x)))
    int ret=0;
    for(;x;x-=lowbit(x))
        ret+=bit[x];
    return ret;
    #undef lowbit
}
void addtree(int u){
    return add(dfn[u],lstd[u]);
}
int querypoint(int u){
    return query(dfn[u]);
}
void removeneed(int u){
    needancestor.erase(needancestor.lower_bound(dfn[u]),needancestor.upper_bound(lstd[u]));
    return;
}
void calc_rt(int u,int root){
    rt[u]=root;
    for(auto v:son[u])
        calc_rt(v,root);
    return;
}
void dfs(int u){
    dfn[u]=(++dtot);
    for(auto v:son[u])
        dfs(v);
    lstd[u]=dtot;
    return;
}
int dfs_ancestor(int u){
    sum[u]=needancestor.count(dfn[u]);
    for(auto v:son[u])
        sum[u]+=dfs_ancestor(v);
    return sum[u];
}
string program(){
    cin.tie(nullptr)->ios::sync_with_stdio(0);
    cin>>n;
    for(int i=1;i<=n;i++){
        cin>>fa[i];
        son[fa[i]].push_back(i);
        if(!fa[i]){
            cin>>l[i]>>r[i];
            lftrt++;
        }
    }
    for(auto p:son[0])
        calc_rt(p,p);
    for(auto p:son[0])
        dfs(p);
    for(int i=1;i<=n;i++)
        if(fa[i]||l[i]==1)
            heap.push(i);
    auto check=[&](int x)->bool{
        if(cnt[rt[x]]==r[rt[x]])
            return 0;
        else if(cnt[rt[x]]==r[rt[x]]-1)
            return sum[x]==sum[rt[x]]&&!querypoint(x);
        else
            return 1;
    };
    auto checkclear=[&](int x)->bool{
        return needancestor.lower_bound(dfn[x])==needancestor.upper_bound(lstd[x]);
    };
    while(!heap.empty()&&lftrt){
        int u=heap.top(),root=rt[u];
        heap.pop();
        if(check(u)){
            ans.push_back(u);
            cnt[root]++;
            removeneed(u);
            if(querypoint(u))
                needancestor.insert(dfn[u]);
            addtree(u);
            lftrt+=isok[root],lftrt-=(isok[root]=(cnt[root]>=l[root]&&checkclear(root)));
            if(cnt[root]==l[root]-1)
                heap.push(root);
            if(cnt[root]==r[root]-1)
                dfs_ancestor(root);
            if(u==root)
                cnt[root]=r[root];
        }
    }
    println("{}",ans.size());
    for(auto p:ans)
        print("{} ",p);
    return"H17";
}
string H17=program();
int main(){
    return 0;
}
```
