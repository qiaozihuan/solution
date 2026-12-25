提供一个比较好写的写法。采用异或哈希做法，实现思路由 Deepseek 生成。

怎么做别的题解已经讲得很清楚了。先跑一遍 Tarjan，对于一条树边，如果有 $0$ 条非树边覆盖它，它本身就是割边；如果有 $1$ 条非树边覆盖它，删掉它和覆盖它的非树边，这个连通分量就分裂了。对于以上两种树边，这条边的两侧一定不属于同一个边三连通分量。对于有至少 $2$ 条非树边覆盖的树边，如果存在两条树边，覆盖它们的非树边集合相同，则删掉它们就会分裂出新的连通分量，这时这两条树边一定是在同一条根叶链上，且它们**之间的点**和**外面的点**不在一个边三中。注意这时两侧的点（即除去中间部分的点）可能在一个边三中，例如：
```
5 6
1 2
1 3
1 4
2 5
3 5
4 5
```
这组样例，$1$ 和 $5$ 在同一个边三中，但 $2,3,4$ 各成一个边三。

至于实现，对于非树边覆盖树边，我们采用类似树上差分的方式，给覆盖的树边都异或上一个随机值。我们给一定属于不同边三的点打上不同的随机标记。具体地，对于被 $0$ 或 $1$ 条非树边覆盖的树边，我们给它的子树打上一个随机标记，也就是在这棵子树的根上异或一个随机值，最后 dfs 下传。对于最后一种情况，别的题解都提到了，我们查询这个哈希值上一次在哪里出现。这时我们只要给这两条边中间的点打上一个异或标记即可。

若认为 unordered_map 是 $O(1)$ 修改和查询或者改成手写哈希表，时间复杂度 $O(n+m)$。

详见代码。

:::success[Code：]
```
#include<bits/stdc++.h>
#define ull unsigned long long 
using namespace std;
const int N=5e5+5;
int n,m,tot=1;
int head[N];
struct edge{
    int to,nxt,mark;
}e[N<<1];
void add(int u,int v){e[++tot]={v,head[u],0},head[u]=tot;}
vector<int> roots;
int dfn[N],tim,d[N];
mt19937 rnd(time(0));
ull rndom(){return 1ull*rnd()<<32|rnd();}
ull w[N],tag[N];
unordered_map<ull,int> last;
void Tarjan(int u,int from){
    dfn[u]=++tim;
    for(int i=head[u],v;i;i=e[i].nxt){
        if((i^1)==from) continue;
        v=e[i].to;
        if(!dfn[v]){
            Tarjan(v,i);
            d[u]+=d[v];
            w[u]^=w[v];
            e[i].mark=1; // don't assign i^1
        }else if(dfn[v]<dfn[u]){
            d[u]++,d[v]--;
            ull W=rndom();
            w[u]^=W,w[v]^=W;
        }
    }
    if(from){
        if(d[u]<=1){
            tag[u]^=rndom();
        }else{
            if(last.count(w[u])){
                int v=last[w[u]];
                ull W=rndom();
                tag[u]^=W,tag[v]^=W;
            }else{
                last[w[u]]=u;
            }
        }
    }
}
void dfs(int u,int fa){
    if(fa) tag[u]^=tag[fa];
    for(int i=head[u];i;i=e[i].nxt){
        if(e[i].mark) dfs(e[i].to,u);
    }
}
vector<int> ecc[N];
unordered_map<ull,int> first;
int cnt;
int main(){
    ios::sync_with_stdio(0),cin.tie(0),cout.tie(0);
    cin>>n>>m;
    for(int i=1,u,v;i<=m;i++){
        cin>>u>>v;
        add(u,v),add(v,u);
    }
    for(int i=1;i<=n;i++){
        if(!dfn[i]){
            roots.push_back(i);
            tag[i]^=rndom();
            Tarjan(i,0);
        }
    }
    for(int rt:roots) dfs(rt,0);
    for(int i=1;i<=n;i++){
        if(!first.count(tag[i])) first[tag[i]]=i,ecc[i].push_back(i),cnt++;
        else ecc[first[tag[i]]].push_back(i);
    }
    cout<<cnt<<'\n';
    for(int i=1;i<=n;i++){
        if(ecc[i].size()){
            for(int u:ecc[i]) cout<<u<<' ';
            cout<<'\n';
        }
    }
    return 0;
}
```
:::

最后提供几组自己造的和从讨论区收集来的样例，希望能帮到你。

:::info[in 1]
```
2 3
1 2
1 2
1 2
```
:::
:::info[out 1]
```
1
1 2
```
:::
:::info[in 2]
```
2 2
1 2
1 2
```
:::
:::info[out 2]
```
2
1
2
```
:::

:::info[in 3]
```
3 4
1 2
2 3
3 1
3 1
```
:::
:::info[out 3]
```
2
1 3
2
```
:::

:::info[in 4]
```
5 6
1 2
1 3
1 4
2 5
3 5
4 5
```
:::
:::info[out 4]
```
4
1 5
2
3
4
```
:::
:::info[in 5]
```
10 22
2 2
1 3
4 4
5 5
4 6
1 7
2 8
2 9
3 10
4 5
1 8
8 8
7 5
1 7
4 4
4 9
3 5
2 9
7 7
6 8
10 7
7 1
```
:::
:::info[out 5]
```
5
1 3 5 7
2 9
4 8
6
10
```
:::

其中样例 4 和 5 来自 [这篇帖子](https://www.luogu.com.cn/discuss/1027873)。

DeepSeek 生成的参考资料：https://www.luogu.com.cn/article/bxwqesnz 。
