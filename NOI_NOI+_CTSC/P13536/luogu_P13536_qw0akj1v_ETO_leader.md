### Solution

只会 Part I /ll

分成两种情况计数。

1. 存在至少一对点 $u$ 和 $v$ 满足 $H_u=|u-v|$。
2. 不存在如上点对。

对于情况 $1$，合法的 $(i,j,k)$ 数量只有 $O(n)$ 对，可以暴力枚举。

考虑情况 $2$，显然只有如下图的组成方式。

```
i--H(k)--j--H(i)--k
|                 |
\-------H(j)------/
```

枚举 $k$，移项后发现需要满足如下条件：

1. $H_i+i=k-H_k$
2. $H_j+j=k+H_k$
3. $j-i=H_k$

发现 $j-i$ 是固定的，启发我们使用 `std::bitset` 分别维护满足 $1$ 和 $2$ 中合法的 $i$，$j$ 集合 $S_i$ 和 $S_j$，而条件 $3$ 可以看成计数 $|S_i\cap \{j-H_k | j \in S_j\}|$，可以使用 `std::bitset` 的左移操作和 `count` 函数计算。

还有一个小问题是去重，我们直接枚举满足情况 $1$ 的 $O(n)$ 组三元组，排除掉满足情况 $2$ 的即可。

时间复杂度 $O(\frac{n^2}{w})$，空间复杂度 $O(\frac{n^2}{w})$。

现在我们考虑优化一下空间，设定一个阈值 $B\in O(\frac{n}{w})$，对于每个 $H_i+i$，如果这个集合的大小 $\le B$，我们维护一个 `std::unordered_set` 并在计算时暴力求交，否则维护 `std::bitset`。

这样在时间复杂度不变的情况下空间复杂度优化到了 $O(nw)$。

洛谷 $1.75$s，QOJ $997$ms。

### Code

代码勿喷。

```cpp
#include"triples.h"
#include<bits/stdc++.h>
#define cir(i,a,b) for(int i=a;i<b;++i)
using namespace std;

using lint=long long;

template<const size_t len,const uint k=300>
class ext_bitset{
private:
    bitset<len>*info;
    unordered_set<int> cur;
    auto type(){return info!=nullptr;}
    auto check(){
        if(type()||cur.size()*k<len) return;
        info=new bitset<len>();
        info->reset();
        for(auto&x:cur) info->set(x); 
    }
public:
    static auto count_and(ext_bitset<len,k>&a,ext_bitset<len,k>&b,int delta){
        if(a.type()&&b.type()) return (int)(((*(a.info))&((*(b.info))>>delta)).count());
        if(a.type()){
            auto res=0;
            for(auto&x:b.cur) if(x>delta-1) res+=a.info->test(x-delta);
            return res;
        }else if(b.type()){
            auto res=0;
            for(auto&x:a.cur) if(x+delta<len) res+=b.info->test(x+delta);
            return res;
        }else{
            auto res=0;
            for(auto&x:a.cur) res+=b.cur.contains(x+delta);
            return res;
        }
    }
    auto set(int p){
        if(type()) info->set(p);
        else cur.emplace(p),check();
    }
    ext_bitset():info(nullptr){}
    ~ext_bitset(){if(info) delete info;}
};

static constexpr auto maxn=(int)(2e5+7);

lint count_triples(vector<int> H){
    const auto n=(int)(H.size());
    vector<set<array<int,3>>> vaild(n);
    auto test=[&](int i,int j,int k){
        auto a=array<int,3>({H[i],H[j],H[k]});
        auto b=array<int,3>({abs(i-j),abs(i-k),abs(j-k)});
        ranges::sort(a);
        ranges::sort(b);
        auto p=array<int,3>({i,j,k});
        ranges::sort(p);
        if(a==b) vaild[min({i,j,k})].emplace(p);
    };
    cir(i,0,n){
        if(i-H[i]>-1){
            const auto j=i-H[i];
            if(i-H[j]>-1){
                const auto k=i-H[j];
                test(i,j,k);
            }
            if(i+H[j]<n){
                const auto k=i+H[j];
                test(i,j,k);
            }
            if(j-H[j]>-1){
                const auto k=j-H[j];
                test(i,j,k);
            }
            if(j+H[j]<n){
                const auto k=j+H[j];
                test(i,j,k);
            }
        }
        if(i+H[i]<n){
            const auto j=i+H[i];
            if(i-H[j]>-1){
                const auto k=i-H[j];
                test(i,j,k);
            }
            if(i+H[j]<n){
                const auto k=i+H[j];
                test(i,j,k);
            }
            if(j-H[j]>-1){
                const auto k=j-H[j];
                test(i,j,k);
            }
            if(j+H[j]<n){
                const auto k=j+H[j];
                test(i,j,k);
            }
        }
    }
    auto ans=0ll;
    for(auto&x:vaild) for(auto&[i,j,k]:x){
        ans+=(!(j-i==H[k]&&k-j==H[i]&&k-i==H[j]));
    }
    unordered_map<int,ext_bitset<maxn>> c;
    cir(k,0,n){
        ans+=ext_bitset<maxn>::count_and(c[k-H[k]],c[H[k]+k],H[k]);
        c[H[k]+k].set(k);
    }
    return ans;
}

```
