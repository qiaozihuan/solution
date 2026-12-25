## 前言

昨天把代码写成【数据删除】了，调了半天。今天重构代码拿下了。

## 题目分析

首先确定一颗菊花只需要知道这个菊花的中心。我们发现对距离的贡献只有 $0,1,2$ 三种，$0$ 贡献只存在于 $x\to x$，否则如果任意端点时菊花中心那么贡献是 $1$，否则是 $2$。

考虑一个去除 $x\to x$ 的 $a$，这个序列的贡献是 $2+2\times len-2\max\limits_{i=1}^{n} cnt_i$。你先默认每次移动造成 $2$ 的影响，其中菊花中心会在此基础上对左右两边各造成 $-1$ 的影响。

容易发现一个序列除了开头结尾的位置都是确定的，不需要决策，我们先对答案（这里暂时不考虑菊花中心影响）和 $cnt$ 统计这部分。

接下来有一些 $(u,v)$ 表示一个序列开头结尾分别是 $u,v$，你需要把他们首尾相连，使得出现相邻相等的数。

考虑 $u\to v$ 连接有向边。对形成的若干连通块分别考虑不会有影响，不妨每一个连通块一起考虑。如果这个连通块存在至少一个点满足 $ind_i\ne oud_i$，那么这个连通块最优情况应该被划分成 $\frac{1}{2}\sum \lvert ind_i- oud_i\rvert$ 个不同的链，其中这些链首尾一定不同（证明的话考虑对入度多的点匹配一个出度多的点，中间随便挑选一条路径连起来，并且给所有点入度出度更新。最后剩下所有点都满足是 $ind_i=oud_i$，一定存在可以插入进原路径的路径，证明见下）；否则存在一个欧拉回路能使所有边经过一次（每个点入度出度相同时欧拉回路的充要条件），但是由于我们需要找链还需要断开这个环造成额外影响。

具体的如果在存在入度出度不等的连通块中，一个点的贡献次数时 $\max(ind_i,oud_i)$；否则如果这个点时断开位置的点，贡献次数为 $\max(ind_i,oud_i)+1$，如果不是那就是 $\max(ind_i,oud_i)$。原因如上。

我们现在只需要考虑断开哪个点，其它连通块拼起来的方式也是确定的，可以直接更新进 $cnt,ans$ 里。其实你考虑上面的式子无论断开哪个点对答案的影响都一样，只是会对 $cnt$ 有 $1$ 的影响。也就是只对菊花中心选取有影响。具体怎么选菊花中心呢？考虑如果选到了处于确定好的连通块那就直接把 $cnt$ 代入；如果需要决策断点那就让菊花中心当作断点，这样 $cnt$ 大，对答案的减小作用强。

时间复杂度 $O(n+m+k)$，严格的没有并查集。

## 代码

```cpp
#include<bits/stdc++.h>
using namespace std;
constexpr int N=1e6+1;
int k,n,is1[N],ind[N],oud[N],cnt[N],vis[N],ans=2;
vector<int>e[N],points;
void add(int u,int v){
    e[u].push_back(v);
    ind[v]++,oud[u]++;
    return;
}
void dfs(int u){
    vis[u]=1;
    points.push_back(u);
    for(auto v:e[u]){
        if(vis[v])
            continue;
        dfs(v);
    }
    return;
}
string program(){
    cin>>k>>n;
    for(int i=1,len;i<=k;i++){
        vector<int>vec;
        cin>>len;
        for(int p;len;len--){
            cin>>p;
            if(vec.empty()||vec.back()!=p)
                vec.push_back(p);
        }
        if(vec.size()==1)
            is1[vec[0]]=1;
        else{
            for(int i=1;i+1<vec.size();i++)
                cnt[vec[i]]++,ans+=2;
            add(vec.front(),vec.back());
        }
    }
    for(int i=1;i<=n;i++){
        if(!ind[i]&&!oud[i]){
            vis[i]=1;
            if(is1[i])
                cnt[i]++,ans+=2;
        }
    }
    for(int i=1;i<=n;i++)
        if(ind[i]!=oud[i]){
            int buff=max(ind[i],oud[i]);
            cnt[i]+=buff,ans+=2*buff;
            if(!vis[i])
                dfs(i);
        }
    for(int i=1;i<=n;i++)
        if(ind[i]==oud[i]&&vis[i]){
            int buff=max(ind[i],oud[i]);
            cnt[i]+=buff,ans+=2*buff;
        }
    for(int i=1;i<=n;i++){
        if(ind[i]!=oud[i]||vis[i])
            continue;
        points.clear();
        dfs(i);
        for(auto p:points){
            int buff=max(ind[p],oud[p]);
            cnt[p]+=buff+1,ans+=2*buff;
        }
        ans+=2;
    }
    print("{}",ans-2*(*max_element(cnt+1,cnt+n+1)));
    return"H17";
}
string H17=program();
int main(){
    return 0;
}
```
