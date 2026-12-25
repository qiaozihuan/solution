## 前言

我为什么要来吃这一坨使啊。

## Description

> 给出范围 $[L,R]$，选择一个范围内的 $n$，构造出一个 $n$ 个点的简单无向 4-正则图。
>
> 随后交互库会随机一个映射 $f:[1,n]\to [1,n]$，将点的编号打乱后返回边集，你需要还原交互库所使用的 $f$。
> 
> $10\le L\le R\le 50$。

## Solution

根据一些群论知识我们可以发现，这道题的核心是要构造出一张简单无向 4-正则图，满足其不存在非平凡自同构，即自同构群大小为 $1$。

如果我们能够构造出这样一张图，不难发现一定存在一些神秘方式，使得我们能够还原出**唯一的**映射 $f$。

但是这个 $n$ 不止有上界，还有下界，而且题目中提示了我们，对于 $n=6$ 是不存在这样的图的。

所以我们不妨大胆猜猜猜：对于 $n\ge 10$，**随机**的简单无向 4-正则图的自同构群大小为 $1$ 的概率不会很低。

事实上，我们有结论，对于所有 $3\le k\le n-4$，随机 $k$-正则图**几乎必然**没有非平凡自同构。

---

因此考虑随机一张这样的图，检查其自同构群的大小是否为 $1$ 即可。

现在的问题是如何检查其不存在平凡自同构。

---

然后就要引入我们的神秘科技了——Weisfeiler-Leman（WL）算法。

考虑一张一般无向图，初始对所有节点打上颜色 $c_x=0$。

接下来每轮迭代：

- 对于节点 $x$，找出所有与 $x$ 相邻的节点 $y$，记可重集 $S_x = \{c_x\}\cup\left(\  \large\cup_y \normalsize\{ c_y \}\right)$。
- 对所有的集合 $S_x$ 进行哈希或其他映射，对每个 $S_x$ 分配唯一编号 $\operatorname{id}(S_x)$ ，作为新一轮的 $c_x$。

持续迭代，直到某次迭代后颜色数不再增加，或颜色数达到 $n$ 为止。

最后得到的每个点的颜色是一个唯一性的标记，且不难发现这样的标记**与点的编号无关**。

---

这样的算法如果最后收束到了 $n$ 种颜色，则这张图是一定不存在非平凡自同构的。

但问题在于，如果最后没有收束成 $n$ 种颜色，则这张图也不一定就存在非平凡的自同构。也就是这个算法得到的结果是充分非必要条件。

当然，如果是在一般的图上，这个算法倒是可以大展身手，可惜这张图是 4-正则图。注意到不管迭代多少次，点上的颜色仍然都是 $0$。

我们需要一个在正则图上也能跑的算法——二维 WL 算法。

---

二维 WL（2-WL），就是把对点求邻域可重集变成对点对求邻域可重集。

具体地，对于点对 $(x,y)$，初始颜色 $c_{x,y}$ 有以下定义：

$$
c_{x,y} = \begin{cases}
    0 && x=y, \\
    1 && (x,y)\in E, \\
    2 && (x,y)\notin E, x\ne y.
\end{cases}
$$

对于多重集的定义稍微改一下：$S_{x,y} =\large\cup_w \normalsize\{ (c_{x,w},c_{w,y}) \}$。

随后还是对所有多重集唯一编号，因为我们只需要关注点的情况，所以当所有的 $c_{x,x}$ 互不相同时，或一次迭代没有再增添新的颜色时，就可以退出了。

最终的 $c_{x,x}$ 和 1-WL 算法得到的一样，都是一个与编号无关，且唯一的标记。

同样的，2-WL 算法也是一个充分非必要条件，即有可能随机出了一张不存在非平凡自同构的图，但 2-WL 无法区分其中的一些点。

尽管存在假阳性的可能，但这个算法的错误率反倒是可以被接受的。

---

每轮复杂度 $O(n^3\log n)$，理论上界要跑 $O(n^2)$ 轮。但很显然，在随机图上我们是跑不到这个上界的。

一次随机能让这个算法跑超过五轮都算运气差了我觉得。

实践之后发现这东西跑得飞快。

## Code

一个算法是怎么做到又难写又好写的。

:::success[代码]
```cpp
#include<bits/stdc++.h>
#define inf 0x3f3f3f3f
#define infll 0x3f3f3f3f3f3f3f3fll
#define uint unsigned int
#define ulong unsigned long
using namespace std;

mt19937 mtg((unsigned int)chrono::high_resolution_clock().now().time_since_epoch().count());

pair<bool,vector<int> > Weisfeiler_Leman_2D(int n,vector<vector<int> > g){
    vector<vector<int> > color(n,vector<int>(n,0));
    for(int x=0;x<n;x++) for(int y=0;y<n;y++) color[x][y]=(x==y?0:(g[x][y]?1:2));

    int T=n*n,cnt=0;
    while(T--){
        vector<vector<vector<pair<int,int> > > > cls(n,vector<vector<pair<int,int> > >(n));
        vector<vector<pair<int,int> > > nq;
        for(int x=0;x<n;x++) for(int y=0;y<n;y++){
            for(int z=0;z<n;z++) cls[x][y].push_back({color[x][z],color[z][y]});
            sort(cls[x][y].begin(),cls[x][y].end());
            nq.push_back(cls[x][y]);
        }
        sort(nq.begin(),nq.end()),nq.erase(unique(nq.begin(),nq.end()),nq.end());
        for(int x=0;x<n;x++) for(int y=0;y<n;y++) color[x][y]=(int)(lower_bound(nq.begin(),nq.end(),cls[x][y])-nq.begin());
        if((int)nq.size()==cnt) break;
        cnt=(int)nq.size();
    }
    vector<int> color_node(n),nq;
    for(int i=0;i<n;i++) color_node[i]=color[i][i],nq.push_back(color[i][i]);
    sort(nq.begin(),nq.end()),nq.erase(unique(nq.begin(),nq.end()),nq.end());
    if((int)nq.size()==n) return {true,color_node};
    else return {false,{}};
}

pair<vector<vector<int> >,vector<int> > solve(int n){
    int T=100000;
    while(T--){
        vector<vector<int> > g(n,vector<int>(n,0));
        for(int i=0;i<n;i++) g[i][i]=1;

        vector<int> f;
        for(int i=0;i<n;i++) for(int j=0;j<4;j++) f.push_back(i);
        shuffle(f.begin(),f.end(),mtg);

        bool ilg=false;
        for(int i=0;i<n*4&&!ilg;i+=2){
            int x=f[i],y=f[i+1];
            if(g[x][y]) ilg=true;
            g[x][y]=g[y][x]=1;
        }
        if(ilg) continue;

        auto [flg,color]=Weisfeiler_Leman_2D(n,g);
        if(flg) return {g,color};
    }
    return {};
}

int main(){
    cin.tie(0)->sync_with_stdio(false);
    
    int T;cin>>T;
    while(T--){
        int L,R;cin>>L>>R;
        int n=L;

        auto [g,color_r]=solve(n);

        cout<<n<<"\n";
        for(int x=0;x<n;x++) for(int y=0;y<x;y++) if(g[x][y]) cout<<x+1<<" "<<y+1<<"\n";
        cout.flush();

        vector<vector<int> > h(n,vector<int>(n,0));
        for(int i=0;i<n;i++) h[i][i]=1;

        cin>>n;
        for(int i=0;i<n*2;i++){
            int x,y;cin>>x>>y;x--,y--;
            h[x][y]=h[y][x]=1;
        }

        auto [flg,color_now]=Weisfeiler_Leman_2D(n,h);

        map<int,int> mp;
        for(int i=0;i<n;i++) mp[color_now[i]]=i;
        for(int i=0;i<n;i++) cout<<mp[color_r[i]]+1<<" ";
        cout<<endl;
    }
    
    # ifdef KarmaticEnding
    cerr<<"\n\033[1;38;2;234;200;225mUsed time: "<<clock()*1.0/CLOCKS_PER_SEC<<"s.\033[0m\n";
    # endif
    return 0;
}
```
:::
