## 题目分析

这里有一个很好用的技巧——强化问题。经常我们可以通过强化问题来增加限制，从而用简单固定的方法解决问题。不过不是特别常用，这个其实构造题乱钦定一大堆东西就是这个道理，不过这个题也用了这个技巧，我怕忘了这个就先写在这里。

容易注意到仙人掌可以强化成广义串并联图，不知道的可以看[板子](/problem/P6790)和[题解](/article/4jz8nna3)，黑是假的。

于是我们套路的用广义串并联图解决，这里两个点权表示这个点选或不选的贡献，边权记录这个边的两边选或不选的贡献：
1. 删去叶子，直接把叶子和连接这个叶子和父亲的边合并到父亲那（这里新点权的选、不选是随着这个父亲而定的，因为叶子没有任何其他影响了）；
2. 删串联，考虑把二度点和两边的边合并（这里讨论中间的点是否选择，边权取较大值）；
3. 删并联，把两条重边合并（对于两个端点确定是否选中的话那么中间的边可以同时贡献不受影响，直接相加即可）。

复杂度分析和广义串并联图板子是一样的，可以用哈希表做成线性。由于图的特殊性，这里 $m$ 就是 $O(n)$ 级别的，所以总时间复杂度说 $O(n+m)$ 或者 $O(n),O(m)$ 都是可以的我觉得。

## 代码

```cpp
#include<bits/stdc++.h>
#include<bits/extc++.h>
using namespace std;
using __gnu_pbds::cc_hash_table;
constexpr int N=5e4+1,Inf=0x3f3f3f3f;
mt19937_64 rng(chrono::steady_clock::now().time_since_epoch().count());
uniform_int_distribution<size_t>rnd(N,N<<1);
template<>struct tr1::hash<pair<int,int> >{
    size_t hashval=rnd(rng);
    size_t operator()(pair<int,int>H17)const{
        return H17.first*hashval+H17.second;
    }
};
int n,m,deg[N],iserased[N],lst;
pair<int,int>a[N];
cc_hash_table<int,tuple<int,int,int,int> >ed[N];
cc_hash_table<pair<int,int>,int>cnt;
__inline tuple<int,int,int,int>parallel_merge(tuple<int,int,int,int>e1,tuple<int,int,int,int>e2){
    tuple<int,int,int,int>e;
    auto[v10,v11,v12,v13]=e1;
    auto[v20,v21,v22,v23]=e2;
    e=make_tuple(v10+v20,v11+v21,v12+v22,v13+v23);
    return e;
}
__inline pair<int,int>leaf_erase(pair<int,int>a,tuple<int,int,int,int>e,pair<int,int>b){
    auto[a0,a1]=a;
    auto[b0,b1]=b;
    auto[e00,e01,e10,e11]=e;
    int c0=max(a0+e00,a1+e10)+b0,c1=max(a0+e01,a1+e11)+b1;
    pair<int,int>c={c0,c1};
    return c;
}
__inline tuple<int,int,int,int>series_merge(tuple<int,int,int,int>e1,pair<int,int>p,tuple<int,int,int,int>e2){
    auto[p0,p1]=p;
    auto[e100,e101,e110,e111]=e1;
    auto[e200,e201,e210,e211]=e2;
    int e00=max(e100+p0+e200,e101+p1+e210),e01=max(e100+p0+e201,e101+p1+e211),e10=max(e110+p0+e200,e111+p1+e210),e11=max(e110+p0+e201,e111+p1+e211);
    tuple<int,int,int,int>e=make_tuple(e00,e01,e10,e11);
    return e;
}
__inline void add(int u,int v,tuple<int,int,int,int>w){
    if(cnt[{u,v}])
        w=parallel_merge(ed[u][v],w);
    else
        cnt[{u,v}]=1,deg[v]++;
    ed[u][v]=w;
    return;
}
__inline void erase(int u,int v){
    cnt[{u,v}]=0,deg[v]--;
    return;
}
void calc(){
    queue<int>q;
    for(int i=1;i<=n;i++)
        if(deg[i]<=2)
            q.push(i);
    while(!q.empty()){
        int u=q.front();
        q.pop();
        if(iserased[u])
            continue;
        if(deg[u]==1){
            for(auto[v,w]:ed[u]){
                if(iserased[v])
                    continue;
                a[v]=leaf_erase(a[u],w,a[v]);
            }
        }
        else if(deg[u]==2){
            int v1=-1,v2=-1;
            for(auto[v,w]:ed[u]){
                if(iserased[v])
                    continue;
                if(v1==-1)
                    v1=v;
                else
                    v2=v;
            }
            add(v1,v2,series_merge(ed[v1][u],a[u],ed[u][v2])),
            add(v2,v1,series_merge(ed[v2][u],a[u],ed[u][v1]));
        }
        for(auto[v,w]:ed[u]){
            if(iserased[v])
                continue;
            erase(u,v),erase(v,u);
            if(deg[v]<=2)
                q.push(v);
        }
        iserased[lst=u]=1;
    }
    return;
}
int main(){
    cin>>n>>m;
    for(int i=1;i<=n;i++)
        a[i]={0,1};
    for(int i=1,u,v;i<=m;i++){
        cin>>u>>v;
        add(u,v,make_tuple(0,0,0,-Inf)),
        add(v,u,make_tuple(0,0,0,-Inf));
    }
    calc();
    cout<<max(a[lst].first,a[lst].second);
    return 0;
}
```
