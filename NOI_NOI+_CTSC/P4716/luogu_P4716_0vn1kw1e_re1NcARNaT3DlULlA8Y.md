注意所求是外向生成树。

下面介绍 tarjan 的 DMST 算法：

首先我们有下面的结论：

* DAG 上的最小树形图：对于每个点，找出它的最小入边。
* 环上的最小树形图：找到最大的边去掉。

然后我们把它结合到一起。

我们先把所有的点用边权为 $+\infty$ 的边连为一个强连通分量，每次加入一个非根节点和它的最小入边：

* 如果不存在环，直接加入。
* 如果存在环，考虑把环缩起来，成为一个新的节点，因为每一条可能加入的入边对应一条需要割掉的环边，我们需要更新所有入边边权，例如下图，红边为加的边，绿边为之后加入紫边需要割掉的边：
  
  ![图挂了？](https://cdn.luogu.com.cn/upload/image_hosting/05fmf1bx.png)

每次暴力更新找最小入边和更新边权，最后所有点都缩为一个点就代表算法结束。时间复杂度为 $O(nm)$。

我们考虑优化这个过程，可以考虑使用可合并堆维护最小入边，使用并查集维护原始节点所属节点和连通块。

时间复杂度能够做到 $O(m+n\log n)$。

代码：

```cpp
#include<bits/stdc++.h>
using namespace std;
struct edge{int len,fr;};
struct qwq{
    edge e;
    int ls,rs,dep,tag;
}t[100010];
void add(int x,int tag){
    if(!x)return;
    t[x].e.len+=tag;
    t[x].tag+=tag;
}
void pushdown(int x){
    add(t[x].ls,t[x].tag);
    add(t[x].rs,t[x].tag);
    t[x].tag=0;
}
int merge(int x,int y){
    if(!x||!y)return x|y;
    pushdown(x),pushdown(y);
    if(t[x].e.len>t[y].e.len)swap(x,y);
    t[x].rs=merge(t[x].rs,y);
    if(t[t[x].rs].dep>t[t[x].ls].dep)
        swap(t[x].rs,t[x].ls);
    t[x].dep=t[t[x].rs].dep+1;
    return x;
}
int Top[100010],tot;
edge top(int x){
    return t[Top[x]].e;
}
void pop(int x){
    pushdown(Top[x]);
    Top[x]=merge(t[Top[x]].ls,t[Top[x]].rs);
}
void push(int x,edge s){
    t[++tot]={s,0,0,1,0};
    Top[x]=merge(Top[x],tot);
}
int fa[100010],sfa[100010];
int findfa(int now){
    if(!fa[now])return now;
    return fa[now]=findfa(fa[now]);
}
int findsfa(int now){
    if(!sfa[now])return now;
    return sfa[now]=findsfa(sfa[now]);
}
vector<int>e[100010];
int vis[100010];
void dfs(int now){
    if(vis[now])return;
    vis[now]=1;
    for(int to:e[now])dfs(to);
}
int n,m,rt,cnt,ans;
int gfa[100010],glen[100010];
queue<int>q;
int main(){
    ios::sync_with_stdio(0),cin.tie(0),cout.tie(0);
    cin>>n>>m>>rt;cnt=n;
    for(int i=1,u,v,w;i<=m;i++){
        cin>>u>>v>>w;
        e[u].push_back(v);
        if(v!=rt)push(v,{w,u});
    }
    dfs(rt);
    for(int i=1;i<=n;i++)
        if(!vis[i]){
            cout<<-1<<'\n';
            return 0;
        }
    for(int i=1;i<=n;i++)
        push(i,{(int)1e9,i%n+1});
    for(int i=1;i<=n;i++)if(i!=rt)q.push(i);
    while(q.size()){
        int now=findfa(q.front());q.pop();
        while(Top[now]&&findfa(now)==findfa(top(now).fr))pop(now);
        if(!Top[now])break;
        ans+=top(now).len;
        int to=findfa(top(now).fr);
        if(findsfa(now)!=findsfa(to)){
            gfa[now]=to,glen[now]=top(now).len;
            sfa[findsfa(now)]=findsfa(to);
        }else{
            ++cnt;q.push(cnt);
            int cur=to;
            while(cur!=now){
                add(Top[cur],-glen[cur]);
                Top[cnt]=merge(Top[cnt],Top[cur]);
                fa[cur]=cnt;
                cur=findfa(gfa[cur]);
            }
            add(Top[now],-top(now).len);
            Top[cnt]=merge(Top[cnt],Top[now]);
            fa[now]=cnt;
            sfa[cnt]=findsfa(now);
        }
    }
    cout<<ans<<'\n';
    return 0;
}
```
