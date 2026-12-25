## 题目分析

考虑确定一个叶子为起点，这里出发的蚂蚁会按照确定的方向行进。那不妨考虑到食蚁兽边时恰好为 $k$ 的初始蚂蚁数量。这个可以倒着 DP。

现在每个叶子有 $l,r$，表示 $[l,r]$ 个蚂蚁从这里出发会被吃掉 $k$ 个，否则会被吃掉 $0$ 个。询问就是对每一堆蚂蚁和每一个叶子求和。由于具体是哪一个叶子出发并不重要，可以理解为对 $[l,r]$ 区间加 $k$，可以存差分。同时也对询问排序，扫描线算贡献就行。

时间复杂度 $O(n\log n+g\log g)$，如果基数排序可能可以做到线性。

## 代码

```cpp
#include<bits/stdc++.h>
#define ALL(x) (x).begin(),(x).end()
using namespace std;
constexpr int N=1e6+1;
int n,a,b,q,k,f[N][2];
long long ans;
vector<pair<int,int> >addv;
vector<int>e[N],qval;
void dfs(int u,int fath){
    for(auto v:e[u]){
        if(v==fath)
            continue;
        int deg=e[u].size()-1;
        f[v][0]=min(1ll*f[u][0]*deg,1000000001ll),f[v][1]=min(1ll*(f[u][1]+1)*deg-1,1000000001ll);
        dfs(v,u);
    }
    return;
}
string program(){
    cin.tie(nullptr)->ios::sync_with_stdio(0);
    cin>>n>>q>>k;
    for(int v;q;q--){
        cin>>v;
        qval.push_back(v);
    }
    for(int i=1,u,v;i<n;i++){
        cin>>u>>v;
        e[u].push_back(v),e[v].push_back(u);
        if(i==1)
            a=u,b=v;
    }
    f[a][0]=f[b][0]=f[a][1]=f[b][1]=k;
    dfs(a,b),dfs(b,a);
    for(int i=1;i<=n;i++)
        if(e[i].size()==1)
            addv.push_back({f[i][0],1}),addv.push_back({f[i][1]+1,-1});
    sort(ALL(addv),[](pair<int,int>a,pair<int,int>b)->bool{
        return a.first<b.first;
    }),sort(ALL(qval));
    for(int cur=0,curans=0;int val:qval){
        while(cur<addv.size()&&addv[cur].first<=val)
            curans+=addv[cur++].second;
        ans+=curans;
    }
    print("{}",ans*k);
    return"H17";
}
string H17=program();
int main(){
    return 0;
}
```
