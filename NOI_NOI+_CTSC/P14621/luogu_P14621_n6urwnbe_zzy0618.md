春节十二响既视感。讲一下贪心。

题目转化为给一个有点权的森林，最大化所选点权和，满足每个点到根的路径上所选点数不超过 $k$ 个，对于 $1\le k\le n$ 都求解。添加一个权值为 $0$ 的超级根与原题等效，因此只用考虑一棵树的答案。

假如对于一条链求解，我们用堆维护这条链的前 $k$ 大权值即可。其次发现两条链的信息可以合并一条链，最大和最大合并，次大和次大合并，以此类推。

在树上 dfs 时，先将每个子树的信息求出，把求出的信息合并，再将该点权值直接加到堆里即可。

这样直接做是 $O(n^2\log n)$ 的，瓶颈在于合并，然后像春节十二响一样搞一个启发式合并就可以做到 $O(n\log^2 n)$。

```cpp
#include<bits/stdc++.h>
#define int long long
using namespace std;
const int N=3e5+5;
int n,f[N],rt[N],ans[N];
int st[N],top;
priority_queue<int> q[N];
queue<int> nq;
vector<int> e[N];
struct node{int l,r,v;}a[N];
bool cmp(node x,node y){
    return x.l!=y.l?x.l<y.l:x.r>y.r;
}void dfs(int u){
    f[u]=u;
    for(int v:e[u]){
        dfs(v);
        if(q[f[u]].size()<q[f[v]].size())
            swap(f[u],f[v]);
        while(q[f[v]].size())
            nq.push(q[f[u]].top()+q[f[v]].top()),
            q[f[u]].pop(),q[f[v]].pop();
        while(nq.size())q[f[u]].push(nq.front()),nq.pop();
    }q[f[u]].push(a[u].v);
}signed main(){
    ios::sync_with_stdio(0);
    cin.tie(0),cout.tie(0);
    cin>>n;
    for(int i=1;i<=n;++i)
        cin>>a[i].l>>a[i].r>>a[i].v;
    sort(a+1,a+n+1,cmp);
    for(int i=1;i<=n;++i){
        while(top&&a[st[top]].r<a[i].r)--top;
        if(top)e[st[top]].push_back(i);
        else rt[i]=1;st[++top]=i;
    }for(int i=1;i<=n;++i){
        if(!rt[i])continue;dfs(i);
        for(int j=1;q[f[i]].size();++j)
            ans[j]+=q[f[i]].top(),q[f[i]].pop();
    }for(int i=1;i<=n;++i)
        cout<<(ans[i]+=ans[i-1])<<' ';cout<<'\n';
    return 0;
}
```
