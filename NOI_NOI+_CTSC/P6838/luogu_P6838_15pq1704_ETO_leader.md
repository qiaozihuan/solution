~~你谷什么时候才能修好通信题评测啊。~~

### 题意简述

这是一道通信题。

给定一棵 $n$ 个点的节点的树，每个点有在 $0 \sim k-1$ 的 **互不相同的序号**，你需要实现一下两个功能：

1. 给树的每个节点赋一个 **互不相同的非负整数编号** ，要求任意编号均 $< k$。
2. 给定编号 $u$ 和 $v$，以及和 $u$ 有边相连的点的编号集合，问 $u$ 到 $v$ 的路径上与 $u$ 的邻域的编号集合。

对于 $100$ 分做法，$2 \le n \le k \le 10^3$。

### Solution

考虑一个简化版的问题：假如我们令序号为 $0$ 的点为根，令 $u$ 为 $v$ 的祖先节点，怎么做。

我们可以考虑按照 dfn 序给树标号。

询问就很好处理了，直接找到 $\le v$ 的最小邻域编号即可。

现在我们没有这个性质了，但是我们发现按照 dfn 标号时父亲的是好找的，于是我们的问题转化为了如何去判断 $v$ 是否在 $u$ 的子树里，剩下的处理很简单：如果不在就往父亲走，否则转化为简化版问题。

如果 $k$ 的限制比较松（$10^6$），则这个问题是好做的。

令 $\text{mx}(u)$ 表示 $u$ 子树内的最大 dfn，我们将每个点的标号设为 $\text{dfn}(u) \times 10^3+\text{mx}(u)$，这样判断是否在子树内是好做的。

然后我们发现这样做很唐，因为我们根本没有用到当前节点的信息。不难发现奇数层储存 $\text{mx}(u)$，偶数层储存 $\text{dfn}(u)$ 是可以还原出信息的。

但是这样并没有保证互不相同，但总数已经是 $O(n)$ 的了，剩下的处理也很简单。

完结撒花 QwQ。

### Code

[QOJ AC 记录](https://qoj.ac/submission/982675)

```cpp
#include"stations.h"
#include<bits/stdc++.h>
#define cir(i,a,b) for(int i=a;i<b;++i)
using namespace std;

class encode_function{
private:
    class tree{
    private:
        vector<vector<int>> gr;
        vector<int> id;
        auto dfs(int u,auto&cdfn,int utype=true,int f=-1)->void{
            if(utype) id[u]=++cdfn;
            for(auto&i:gr[u]) if(i!=f) dfs(i,cdfn,utype^1,u);
            if(!utype) id[u]=++cdfn;
        }
    public:
        auto link(int u,int v){
            gr[u].emplace_back(v);
            gr[v].emplace_back(u);
        }
        auto encode(){
            auto cdfn=-1;
            dfs(0,cdfn);
            return id;
        }
        tree(int _n):gr(_n),id(_n){}
    };
public:
    static auto encode(vector<int> u,vector<int> v){
        const auto n=(int)(u.size())+1;
        tree gr(n);
        cir(i,0,n-1) gr.link(u[i],v[i]);
        return gr.encode();
    }
};

class decode_function{
private:
    enum node_type{uODD,uEVEN};
    static auto get_type(int u,vector<int> v){
        for(auto&x:v) if(u<x) return uEVEN;
        return uODD;
    }
    static auto noderange(int u,vector<int> v){
        const auto utype=get_type(u,v);
        if(utype==uEVEN){
            const auto l=u;
            v.erase(ranges::max_element(v));
            const auto r=v.empty()?l:*ranges::max_element(v);
            return pair(l,r);
        }else{
            const auto r=u;
            v.erase(ranges::min_element(v));
            const auto l=v.empty()?r:*ranges::min_element(v);
            return pair(l,r);
        }
    }
    static auto father(int u,vector<int> v){
        const auto utype=get_type(u,v);
        return utype==uEVEN?*ranges::max_element(v):*ranges::min_element(v);
    }
    static auto child(int u,int t,vector<int> v){
        const auto utype=get_type(u,v);
        if(utype==uEVEN){
            v.emplace_back(u);
            ranges::sort(v);
            for(auto i=(int)(v.size())-1;i;--i) if(v[i-1]<t){
                return v[i];
            }
            return u;
        }else{
            v.emplace_back(u);
            ranges::sort(v);
            cir(i,0,(int)(v.size())-1) if(v[i+1]>t) return v[i];
            return u;
        }
    }
public:
    static auto decode(int u,int t,vector<int> v){
        const auto[l,r]=noderange(u,v);
        if(t>l-1&&t-1<r) return child(u,t,v);
        return father(u,v);
    }
};

vector<int> label(int,int,vector<int> u,vector<int> v){
    return encode_function::encode(u,v);
}

int find_next_station(int u,int t,vector<int> v){
    return decode_function::decode(u,t,v);
}

```

### 后记

这题为啥有黑来着。
