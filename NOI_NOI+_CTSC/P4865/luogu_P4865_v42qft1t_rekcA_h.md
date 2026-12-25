# P4865 Samcompu Loves Water
[P4865 Samcompu Loves Water](https://www.luogu.com.cn/problem/P4865)

## 暴力做法

看一下数据范围的限制，很容易想到一个 $O(T \times N)$ 的暴力做法。具体来说，对于每个询问，重置并查集，并进行暴力加边。我们能写出这样的代码。

```cpp
#include<bits/stdc++.h>
using namespace std;

struct DSU{
    int n;
    vector<int> fa;
    vector<int> sz;

    DSU(const int &maxn){
        n = maxn;
        fa.resize(n + 1);
        sz.resize(n + 1);
        iota(fa.begin(),fa.end(),0);
        fill(sz.begin(),sz.end(),1);
    }

    int find(int x){
        if(fa[x] == x) return x;
        return fa[x] = find(fa[x]);
    }
    bool merge(int x,int y){
        int rx = find(x);
        int ry = find(y);
        if(rx != ry){
            if(sz[rx] < sz[ry]){
                fa[rx] = ry;
                sz[ry] += sz[rx];
            }
            else{
                fa[ry] = rx;
                sz[rx] += sz[ry];
            }
            return 1;
        }
        return 0;
    }
    int size(int x){
        return sz[find(x)];
    }
};

int main(){
    int t,n;
    cin>>t>>n;
    struct Edge{
        int u,v,w;
    };
    vector<Edge> e(n - 1);
    for(auto &[u,v,w] : e){
        cin>>u>>v>>w;
    }
    while(t--){
        DSU d(n);
        int tim,k;
        cin>>tim>>k;
        for(int i = 0;i < n - 1;i++){
            auto [u,v,w] = e[i];
            if(i + 1 != k && w < tim){
                d.merge(u,v);
            }
        }
        int ans = 0;
        vector<bool> vis(n + 1);
        for(int i = 1;i <= n;i++){
            if(!vis[d.find(i)] && d.size(i) > 1){
                int x = d.size(i);
                ans += x * (x - 1);
                vis[d.find(i)] = 1;
            }
        }
        cout<<ans<<'\n';
    }
    return 0;
}
```

然后你就会喜提 [TLE](https://www.luogu.com.cn/record/272049792)。

## 常数优化

如何优化呢？注意到题面中有这样一句话：

> 数据保证不同的 $K_i$ 最多只有 $10^3$ 个。

这启发我们，如果两个 $K_i$ 相同，完全没必要全部重置并查集，只需要根据 $tim_i$ 的限制加边或减边就可以了。

但是 $tim_i$ 的限制仍然需要重置并查集，怎么规避呢？

显然，对于 $K_i$ 的限制，我们需要把所有询问离线下来来让相同的 $K_i$ 在一起。那对于一堆相同的 $K_i$，我们就可以在这一堆中对 $tim_i$ 进行排序，在并查集中单调增加边就可以了。

> 关注到这样做实质的复杂度并没有变，但是本来 $10^8$ 次运算理论上就可以过，仅仅是代码常数过大，所以不进行进一步优化。

> 如何进一步优化？是最后统计答案导致的 $O(T \times N)$，考虑从这方面入手。对于相同的 $K_i$，可以在并查集内部进行增量更新，然后就做完了。

这里给出的是**没有优化**统计答案部分的代码。

```cpp
#include<bits/stdc++.h>
using namespace std;

struct DSU{
    int n;
    vector<int> fa;
    vector<int> sz;

    DSU(const int &maxn){
        n = maxn;
        fa.resize(n + 1);
        sz.resize(n + 1);
        iota(fa.begin(),fa.end(),0);
        fill(sz.begin(),sz.end(),1);
    }

    int find(int x){
        if(fa[x] == x) return x;
        return fa[x] = find(fa[x]);
    }
    bool merge(int x,int y){
        int rx = find(x);
        int ry = find(y);
        if(rx != ry){
            if(sz[rx] < sz[ry]){
                fa[rx] = ry;
                sz[ry] += sz[rx];
            }
            else{
                fa[ry] = rx;
                sz[rx] += sz[ry];
            }
            return 1;
        }
        return 0;
    }
    int size(int x){
        return sz[find(x)];
    }
    void reset(){
        iota(fa.begin(),fa.end(),0);
        fill(sz.begin(),sz.end(),1);
    }
};

int main(){
    ios::sync_with_stdio(0);cin.tie(0);
    int t,n;
    cin>>t>>n;
    struct Edge{
        int u,v,w,id;
    };
    vector<Edge> e(n - 1);
    int tp = 0;
    for(auto &[u,v,w,id] : e){
        cin>>u>>v>>w;
        id = ++tp;
    }
    sort(e.begin(),e.end(),[](Edge x,Edge y) -> bool {return x.w < y.w;});
    vector<tuple<int,int,int>> opt(t);
    tp = 0;
    for(auto &[tim,k,id] : opt){
        cin>>tim>>k;
        id = ++tp;
    }
    vector<int> ans(t + 1);
    sort(opt.begin(),opt.end(),[](tuple<int,int,int> x,tuple<int,int,int> y) -> bool {
        auto [a1,b1,c1] = x;
        auto [a2,b2,c2] = y;
        if(b1 == b2) return a1 < a2;
        return b1 < b2;
    });
    int lst = 0;
    DSU d(n);
    int pos = 0;
    for(auto [tim,k,id] : opt){
        if(k != lst){
            d.reset();
            pos = 0;
            for(int i = 0;i < n - 1;i++){
                auto [u,v,w,id] = e[i];
                if(w < tim && id != k){
                    d.merge(u,v);
                }
                if(w >= tim) break;
                pos = i + 1;
            }
            lst = k;
        }
        else{
            for(int i = pos;i < n - 1;i++){
                auto [u,v,w,id] = e[i];
                if(w < tim && id != k){
                    d.merge(u,v);
                }
                if(w >= tim) break;
                pos = i + 1;
            }
        }
        int tmp = 0;
        vector<bool> vis(n + 1);
        for(int i = 1;i <= n;i++){
            if(!vis[d.find(i)] && d.size(i) > 1){
                int x = d.size(i);
                tmp += x * (x - 1);
                vis[d.find(i)] = 1;
            }
        }
        ans[id] = tmp;
    }
    for(int i = 1;i <= t;i++) cout<<ans[i]<<'\n';
    return 0;
}
```
