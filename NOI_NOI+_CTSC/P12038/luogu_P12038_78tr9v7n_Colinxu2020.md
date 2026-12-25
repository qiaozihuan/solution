不妨考虑重心 $u$ 的情况，如果 $u$ 不在我们选择的连通块中，那么不妨将 $u$ 删掉，基于重心的性质，我们所新得到的每个连通块的大小都不超过 $\frac n2$，暴力枚举所得到的每个连通块的子集，复杂度为 $O(k \cdot 2^{\frac nk}) \leq O(2^{\frac n2})$，足以通过。如果 $u$ 在我们选择的连通块中，考虑换根到 $u$。

结论：总是能将 $u$ 的子树分割为两个集合 $S,T$ 使得 $\max(\lvert S \rvert, \lvert T \rvert) \leq \frac 23 n$。

证明 & 构造方法：当 $u$ 的度数 $\leq 3$ 时，显然至少有一个子树的大小 $\geq \frac 13 n$，将这个子树单独放入 $S$，其余子树放入 $T$，则因为重心的性质，$S$ 的大小和 $\leq \frac 12 n$ 且 $T$ 的大小和 $\leq \frac 23 n$。当 $u$ 的度数 $> 3$ 时，最小的和次下的子树的大小和显然 $\leq \frac 12 n$，不妨将这两个子树合并为一个子树，$u$ 仍然是重心，归纳到了度数减一的情况。

不妨分别在 $S,T$ 中枚举所有的连通块，将可能得到的权值和放入集合中，之后变成了经典的有两个集合，分别取出一个元素让和 $\bmod M$ 的值最小的问题，直接枚举第一个集合中的元素，讨论答案是否 $-M$，如果答案不 $-M$，则找 $< M-x$ 中最大的，否则找全局最大的即可。复杂度为 $O(2^{\frac 23 n} \times n)$，足以通过。

参考代码：

```cpp

#include<iostream>
#include<vector>
#include<set>
#include<cassert>
using namespace std;

const int maxn=33+1;
int n,m,sz[maxn],wei[maxn],centroid,ai[maxn],ans;
vector<int> grp[maxn];

void dfs(int cur, int pa){
    sz[cur]=1;
    for(int x:grp[cur])if(x!=pa)dfs(x,cur),sz[cur]+=sz[x],wei[cur]=max(wei[cur],sz[x]);
    wei[cur]=max(wei[cur],n-sz[cur]);
}
set<int> split(int cur){
    set<pair<int,set<int>>> subtrees;
    for(auto x:grp[cur])subtrees.insert({sz[x],{x}});
    while(subtrees.size()>3){
        auto x=*subtrees.begin(); subtrees.erase(subtrees.begin());
        auto y=*subtrees.begin(); subtrees.erase(subtrees.begin());
        x.second.insert(y.second.begin(),y.second.end());
        subtrees.insert({x.first+y.first,x.second});
    }
    //assert(n/3-1<=subtrees.begin()->first);
    //assert(subtrees.begin()->first<=(2*n)/3+1);
    return subtrees.rbegin()->second;
}
pair<set<int>,set<int>> collect(int cur, int pa){
    set<int> res[2]; res[0].insert(ai[cur]);
    set<int> noupload;
    for(auto x:grp[cur])if(x!=pa){
        auto tmp=collect(x,cur);
        for(auto a:res[0])for(auto b:tmp.first)res[1].insert((a+b)%m);
        for(auto a:res[0])res[1].insert(a);
        for(auto a:tmp.second)noupload.insert(a);
        for(auto a:tmp.first)noupload.insert(a);
        swap(res[0],res[1]); res[1].clear();
    }
    return {res[0],noupload};
}
set<int> collect_sp(int cur, set<int> filter, int mask){
    set<int> res[2]; res[0].insert(ai[cur]*mask);
    for(auto x:grp[cur])if(filter.count(x)==mask){
        auto tmp=collect(x,cur).first;
        for(auto a:res[0])for(auto b:tmp)res[1].insert((a+b)%m);
        for(auto a:res[0])res[1].insert(a);
        swap(res[0],res[1]); res[1].clear();
    }
    return res[0];
}
int main(){
    cin>>n>>m;
    for(int i=2;i<=n;i++){
        int pa; cin>>pa;
        grp[pa].push_back(i);
        grp[i].push_back(pa);
    }
    for(int i=1;i<=n;i++)cin>>ai[i];
    if(n==1){
        cout<<ai[1]<<endl;
        return 0;
    }
    dfs(1,0);
    for(int i=1;i<=n;i++)if(wei[i]<=n/2)centroid=i;
    dfs(centroid,0);
    for(auto x:grp[centroid]){
        auto tmp=collect(x,centroid);
        ans=max(ans,*(--tmp.first.end()));
        if(tmp.second.size())ans=max(ans,*(--tmp.second.end()));
    }
    //cout<<split(centroid).size()<<endl;
    auto filter=split(centroid),a=collect_sp(centroid,filter,0),b=collect_sp(centroid,filter,1);
    //cout<<a.size()<<' '<<b.size()<<endl;
    for(auto x:a){
        auto y=b.lower_bound(m-x);
        if(y==b.begin())continue;
        ans=max(ans,(x+*(--y))%m);
    }
    ans=max(ans,(*(--a.end())+*(--b.end()))%m);
    cout<<ans<<endl;
}
```
