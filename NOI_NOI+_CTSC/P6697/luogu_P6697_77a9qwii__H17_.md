## 题目分析

首先容易发现最小化应该是简单的。你考虑对于一个菊花图怎么做，显然进行一个轮换就拿下了。你尝试在 DFS 时对当前节点儿子做这个操作，同时删除这个点。如果删点之后没有孩子那就留给祖先匹配它，根随便找其中一个儿子换一下就行。正确性的话感性理解一下，把贡献拆成 $dep_x+dep_y-2\times dep_{\operatorname{lca}(x,y)}$，前面两项固定，你希望第三项尽量大，显然一个很深的和一个很浅的就很劣。

最大化看起来比较困难。其实观察答案可以发现答案就是每条边都被贡献尽量多次之后的结果。你尝试让每个边都贡献满，考虑一边把树分成两部分，其中两两匹配恰好可行，那么你发现此时所有边都恰好卡满贡献了。进一步地，你把中心当作根，剩下的点向自己 DFS 序位置向后滚动 $\frac{n}{2}$ 的点连起来即可。

::anti-ai[本文由自己编写，这里只是自己做的总结，保留做题痕迹。https://chatgpt.com/c/6aa9378c-40e0-83e8-b1c9-55b801e39ae0 变成排列是容易的，但是没把贡献扔边上，我在思考拆成深度的加减；也许仔细观察能发现答案是啥；和 `siz,n-siz` 有关的东西可以考虑重心？；发现上界首先思考能不能卡满。]

## 代码

```cpp
#include<bits/stdc++.h>
#define int long long
using namespace std;
constexpr int N=1e5+1;
int n,siz[N],val1,val2,ans1[N],ans2[N],curw=N,rt,dtot,pos[N];
vector<int>e[N];
bool dfs(int u,int fath){
    int maxw=0;
    vector<int>pts;
    siz[u]=1;
    for(auto v:e[u]){
        if(v==fath)
            continue;
        if(dfs(v,u))
            pts.push_back(v);
        siz[u]+=siz[v],maxw=max(maxw,siz[v]);
        val2+=2*min(siz[v],n-siz[v]);
    }
    maxw=max(maxw,n-siz[u]);
    if(maxw<curw)
        curw=maxw,rt=u;
    if(pts.empty()){
        if(!fath){
            ans1[u]=u;
            swap(ans1[u],ans1[e[u][0]]);
            val1+=2;
        }
        return 1;
    }
    for(int lst=u;auto p:pts)
        ans1[p]=lst,lst=p;
    ans1[u]=pts.back();
    val1+=2*pts.size();
    return 0;
}
void dfsw(int u,int fath){
    pos[dtot++]=u;
    for(auto v:e[u]){
        if(v==fath)
            continue;
        dfsw(v,u);
    }
    return;
}
string program(){
    cin>>n;
    for(int i=1,u,v;i<n;i++){
        cin>>u>>v;
        e[u].push_back(v),e[v].push_back(u);
    }
    dfs(1,0),dfsw(rt,0);
    for(int i=0;i<n;i++)
        ans2[pos[i]]=pos[(i+(n/2))%n];
    println("{} {}",val1,val2);
    for(int i=1;i<=n;i++)
        print("{}{}",ans1[i]," \n"[i==n]);
    for(int i=1;i<=n;i++)
        print("{}{}",ans2[i]," \n"[i==n]);
    return"H17";
}
string H17=program();
signed main(){
    return 0;
}
```
