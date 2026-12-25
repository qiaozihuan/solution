随机化大法好。

我们可以先用 $n-1$ 次询问得到深度，再在每个节点上都询问一次子树，就会获得一个 TLE。

考虑优化 2 操作的使用次数。

在树 $u$ 中，如果我们知道 $u$ 和 $siz_u-1$ 棵子树的情况，那么剩下的一颗子树就能反推出来。其中 $siz_u$ 为 $u$ 子树中除去根节点的节点数。

怎么反推？

显然，把 $u$ 树和 $siz_u-1$ 棵子树的节点集作集合减法即可。

这样，我们就剩下了 $1$ 次 2 操作。并且这个优化会随着重链传递：当递归进入重儿子内部时，它又可以选一个自己的重儿子，继续免问。总询问次数可以控制在 $n\log n$ 次左右。

不过，我们如何在未知结构的树中选择被反推的点？

随机化。

于是就写完了。

:::success[code]
```cpp line-numbers
#include <bits/stdc++.h>
typedef long long ll;
using namespace std;
const int N=5e3+10;
int n;
int dep[N]; // 深度
int son[N],fa[N]; // 被反推的儿子 / 答案
bitset<N> vis; // 标记
vector<int> g[N]; // 儿子
mt19937 rd(time(0));
void dfs(int u){
    if(g[u].empty()) return;
    int tmp=g[u][rd()%g[u].size()]; // 随机选择
    shuffle(g[u].begin(),g[u].end(),rd); // 增加随机性，避免被卡
    for(auto& v:g[u]){
        if(dep[v]!=dep[u]+1) continue; // 跳过不是直接儿子的
        cout<<"? 1 "<<v<<' '<<tmp<<endl; // 询问距离
        int dis;
        cin>>dis;
        if(dis==dep[tmp]-dep[v]){ // 在子树范围内
            son[u]=v; // 选择
            break; // 退出循环
        }
    }
    vis.reset();
    for(auto& v:g[u]){
        if(dep[v]!=dep[u]+1||v==son[u]) continue; // 不是直接儿子或者是被反推的点的不能遍历
        cout<<"? 2 "<<v<<endl;
        int size;
        cin>>size;
        for(int j=1;j<=size;++j){
            int x;
            cin>>x;
            vis[x]=1;
            if(x!=v)
                g[v].push_back(x); // 加入儿子
        }
    }
    g[son[u]].clear();
    for(auto& v:g[u])
        if(!vis[v]&&v!=son[u])
            g[son[u]].push_back(v); // 加入被反推的儿子
    for(auto& v:g[u]){
        if(dep[v]==dep[u]+1){
            fa[v]=u; // 得到答案
            dfs(v); // 递归子树
        }
    }
    return;
}
int main(){
    ios::sync_with_stdio(false),cin.tie(0),cout.tie(0);
    cin>>n;
    for(int i=2;i<=n;++i){
        cout<<"? 1 1 "<<i<<endl; // 得到深度
        cin>>dep[i];
        g[1].push_back(i);
    }
    dfs(1);
    cout<<"! ";
    for(int i=2;i<=n;++i){
        cout<<fa[i]<<' ';
    }
    cout<<endl;
    return 0;
}
```
:::
