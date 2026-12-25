刻画能拿到的信息，一百万个边混在一起查询非常混沌啊，于是容易想到的做法是直接从叶子往上剥，这个时候可以快速查询出来叶子与父亲边的方向。

大概就是，如果东西飞到父亲上面了就是向上的边，否则稳定不动就是向下的边。

但是链直接把这个做法卡成线性，完蛋了。

---

想想其他的做法，我们发现查询一个点的时候其实同时意味着会污染一圈邻域的点。

于是~~不难~~想到这么一个构造，我们查询深度对 $3$ 取模同余的点，如果是叶子判别方式同上。

不是叶子的，先考虑转移进了儿子，因为儿子的儿子必然没有被选中所以如果儿子有东西只能是我转移进去的，于是定向一条边。

如果儿子没有自己也没有，那么就是转移上了父亲，又定向一条边。留在自己身上就是把周围一圈边都定向了。

然后你发现选择一个点就意味着定向一个边。

查询一个点的时候，为了避免已知的边干扰结果，我们通过选择是否反转控制方向使得当前点一定不能通过这个边转出去即可。

如果一个点周围所有边都定向了就给它从这个层删掉。于是你可以在模 $3$ 同余的三层中选择剩下点最多的一层，这样一次操作一定可以定向至少 $\frac13$ 个边，$30$ 次操作可以过。

```cpp
#include<bits/stdc++.h>
#define N 100005
using namespace std;
int n;
vector<int>ve[N];
int dep[N];
int F[N];
void dfs(int x,int fa){
    F[x]=fa;
    for(int i:ve[x])
    if(i!=fa)dep[i]=dep[x]+1,dfs(i,x);
}
int f[N];
set<int>s[3];
map<pair<int,int>,bool>vis;
map<pair<int,int>,int>id;
void solve(int x){
    vector<int>q1(n-1,0),q2(n,0);
    for(int i:s[x]){
        q2[i]=1;
        for(int j:ve[i])
        if(vis[{i,j}])
        q1[id[{i,j}]]=1;
    }
    vector<int>flc=Query(q1,q2);
    for(int i:s[x]){
        if(flc[i]){
            for(int j:ve[i])
            if(!vis[{i,j}]&&!vis[{j,i}]){
                vis[{j,i}]=1;
                f[i]--;
                f[j]--;
            }
            continue;
        }
        bool qwq=0;
        for(int j:ve[i])
        if(F[i]!=j&&flc[j]){
            qwq=1;
            vis[{i,j}]=1;
            f[i]--;
            f[j]--;
            break;
        }
        if(qwq)continue;
        vis[{i,F[i]}]=1;
        f[i]--;
        f[F[i]]--;
    }
}
void Solve(int NN, std::vector<int> A, std::vector<int> B){
    n=NN;
    vis.clear();
    id.clear();
    for(int i=0;i<3;i++)
    s[i].clear();
    for(int i=0;i<n;i++)
    ve[i].clear();
    for(int i=0;i<n-1;i++)
    ve[A[i]].push_back(B[i]),
    ve[B[i]].push_back(A[i]),
    id[{A[i],B[i]}]=id[{B[i],A[i]}]=i;
    dfs(0,-1);
    for(int i=0;i<n;i++)
    f[i]=ve[i].size(),dep[i]%=3,s[dep[i]].insert(i);
    while(!(s[0].empty()&&s[1].empty()&&s[2].empty())){
        if(s[0].size()>=s[1].size()&&s[0].size()>=s[2].size())solve(0);
        else if(s[1].size()>=s[0].size()&&s[1].size()>=s[2].size())solve(1);
        else solve(2);
        for(int i=0;i<n;i++)
        if(!f[i])s[dep[i]].erase(i);
    }
    vector<int>ans;
    for(int i=0;i<n-1;i++)
    if(vis[make_pair(A[i],B[i])])
    ans.push_back(0);
    else ans.push_back(1);
    Answer(ans);
}
//    R.I.P
// 被 otn 压扁了
//    墓志铭
//  咕咕咕咕咕
```
