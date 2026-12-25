大家好，因为我非常喜欢 dsu，于是我用 dsu 过了这题。

启发式合并怎么就不是 dsu 了呢。

---

看到异或路径，想到根链。

显然路径 $x\to 1 \to y$ 的异或和与 $x\to y$ 的异或和一致，于是只需要对每个点求出 $1\to x$ 路径上的异或和就好。

定义对于每个点 $x$，我们有 $1\to x$ 路径上的异或和为 $f_x$。

显然的对于 $x\to y$ 的路径，若其异或和为 $0$，其充要条件为 $f_x=f_y$ 且两个点连通。

注意到题目中是删边，维护连通性不是很好做，考虑正难则反，套路的时光倒流考虑加边。

于是这个时候我们利用并查集对连通块进行合并，然后对于每个连通块维护一个 `map` 来统计块内每个 $f_x$ 的出现次数。

合并 `map` 的时候容易计算出新增的答案数量，另外的我们利用启发式合并来处理 `map` 的合并，于是时间复杂度可以做到 $O(n\log^2 n)$。

听说这么写常数起飞了，但是可以过那就不管了。

```cpp
#include<bits/stdc++.h>
#define int long long
using namespace std;
vector<pair<int,int>>ve[100005];
int f[100005];
struct fish{
    int u,v,w;
    int id;
}a[100005];
bool cmp(fish x,fish y){
    return x.id<y.id;
}
vector<int>ret;
int fa[100005];
int find(int x){
    return x==fa[x]?x:fa[x]=find(fa[x]);
}
void dfs(int x,int fa){
    for(int i=0;i<ve[x].size();i++){
        if(ve[x][i].first==fa)continue;
        f[ve[x][i].first]=f[x]^ve[x][i].second;
        dfs(ve[x][i].first,x);
    }
}
map<int,int>mp[100005];
signed main(){
    int n;
    cin>>n;
    for(int i=1;i<=n;i++)fa[i]=i;
    for(int i=1;i<n;i++){
        cin>>a[i].u>>a[i].v>>a[i].w;
        ve[a[i].u].push_back({a[i].v,a[i].w});
        ve[a[i].v].push_back({a[i].u,a[i].w});
    }
    dfs(1,0);
    for(int i=n-1;i;i--){
        int x;
        cin>>x;
        a[x].id=i;
    }
    sort(a+1,a+n,cmp);
    ret.push_back(0);
    for(int i=1;i<=n;i++)mp[i][f[i]]++;
    int ans=0;
    for(int i=1;i<n;i++){
        int u=a[i].u;
        int v=a[i].v;
        u=find(u);
        v=find(v);
        if(mp[u].size()<mp[v].size())swap(u,v);
        for(auto j:mp[v]){
            ans+=j.second*mp[u][j.first];
            mp[u][j.first]+=j.second;
        }
        ret.push_back(ans);
        fa[find(v)]=find(u);
    }
    reverse(ret.begin(),ret.end());
    for(int i:ret)cout<<i<<'\n';
    return 0;
}
//「你好。」

//「啊啊，イレイナ大人，您好……啊，您还在吃面包呢。」
//「是呀，我喜欢吃面包——不过这应该也是最后一次在这里吃了。」

//「……？」
//「我的意思是，你委托给我的工作已经顺利结束了。我今天离开这个国家后，就不打算回到这附近了。」
```
