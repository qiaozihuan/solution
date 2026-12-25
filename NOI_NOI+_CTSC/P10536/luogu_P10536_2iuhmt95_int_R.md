设 $f_{x,i}$ 为以 $x$ 为根的子树中，以 $i$ 字符为开头的最长不下降子序列的长度。朴素 DP：

$$f_{x,i}=\max\limits_{y\in son(x),i\in\Sigma} f_{y,i}$$

对于 $i=c_x$，额外有 $f_{x,c_x}=1+\max\limits_{y\in son(x),i\geq c_x} f_{y,i}$。

问题相当查询在 $x$ 子树中，所有深度为 $dep_x+p_x$ 的点 $y$ 的 $f_{y,i}(i\in\Sigma)$ 的最大值，同时对于 $i\geq c_x$ 的值可以加一。

所以需要对于每个深度每个 $i$ 维护一个数据结构，考虑对于每个点在 `dfs` 遍历完其子树后，回溯到 $x$ 时进行查询。这样问题转化成查某一深度 `dfs` 序不小于 $dfn_x$ 的点中最大值，数据结构只需支持后缀插入，后缀查最大值，单调栈加二分即可。

时间复杂度是 $O(n\log n\vert\Sigma\vert)$。

```cpp
#include<stdio.h>
#include<iostream>
#include<algorithm>
#include<vector>
using namespace std;
const int MAXN=1e5+10;
int n,dfn[MAXN],tot,dep[MAXN],p[MAXN],f[MAXN][26];
int ANS[MAXN];char c[MAXN];typedef pair<int,int> P;
vector <int> v[MAXN];
struct ds//单调栈加二分
{
    vector <int> v,num;
    inline void I(int x,int y)
    {
        while(!num.empty()&&num.back()<=y)
            v.pop_back(),num.pop_back();
        v.push_back(x),num.push_back(y);
    }
    inline int Q(int x)
    {
        if(v.empty()||x>v.back()) return 0;
        int k=(lower_bound(v.begin(),v.end(),x))-v.begin();
        return num[k];
    }
}t[MAXN<<1][26];
void dfs(int x,int fa=0)
{
    dfn[x]=++tot,dep[x]=dep[fa]+1;int now=0,D=dep[x]+p[x];
    for(int y:v[x])
    {
        if(y==fa) continue;dfs(y,x);
        for(int i=0;i<26;++i)
            f[x][i]=max(f[x][i],f[y][i]);
    }
    for(int i=c[x]-'a';i<26;++i) now=max(now,f[x][i]);f[x][c[x]-'a']=now+1;
    for(int i=0;i<26;++i) t[dep[x]][i].I(dfn[x],f[x][i]);
    for(int i=0;i<26;++i)
        ANS[x]=max(ANS[x],t[D][i].Q(dfn[x])+(i>=c[x]-'a'));
}
int main()
{
#ifndef ONLINE_JUDGE
    freopen("in.in","r",stdin);
    freopen("out.out","w",stdout);
#endif
    cin.tie(0),cout.tie(0);
    ios::sync_with_stdio(0);
    cin>>n;for(int i=1;i<=n;++i) cin>>p[i];
    for(int i=1;i<=n;++i) cin>>c[i];
    for(int i=1,x,y;i<n;++i)
        cin>>x>>y,v[x].push_back(y),v[y].push_back(x);
    dfs(1);for(int i=1;i<=n;++i) cout<<ANS[i]<<'\n';return 0;
}
```
