## Description
[传送门](https://www.luogu.com.cn/problem/P15323)

## Solution
考虑在树有根的情况下 $(u,v)$ 的答案怎么求：
1. $(u,v)$ 不为祖先关系。答案为 $sz_u \times sz_v$。
2. $(u,v)$ 为祖先关系。不妨设 $u$ 是 $v$ 的祖先，$k$ 是 $u$ 最靠近 $v$ 的儿子，答案为 $sz_v \times (n-sz_k)$。

求出节点 $1$ 与其余节点间的答案，则使答案取到最小值的节点必然为叶子，将这个节点定为根 $rt$。由于 $rt$ 度数为 $1$，显然有 $\operatorname{query}(x,rt)=sz_x$。

由此可以使用 $1$ 次询问判断 $u$ 是否为 $v$ 的祖先。显然必须 $sz_u>sz_v$。
1. $\operatorname{query}(u,v)\neq sz_u\times sz_v$。由上可得一定可以。
2. $\operatorname{query}(u,v)= sz_u\times sz_v$。此时必须有 $sz_u=n-sz_k$。

把节点按 $sz$ 大小排序，对每个 $i\ge 2$ 倒序枚举 $[1,i-1]$ 判断是否为祖先。注意如果 $i$ 是 $j$ 的祖先，可以直接在 $(i,j)$ 间连边，然后把 $j$ 的子树合并到 $i$ 中，省去多余询问次数。

询问数为 $O(n^2)$ 级别，但实际根本跑不满。

## Code
```cpp
#include<bits/stdc++.h>
#define rep(i,a,b) for(int i=(a);i<=(int)(b);i++)
#define all(v) v.begin(),v.end()
using namespace std;
using pii=std::pair<int,int>;
using vii=vector<int>;
const int N=4010;
int a[N][N];
int query(int u,int v);
int ask(int x,int y){return (x==y||a[x][y]||a[y][x])?(a[x][y]|a[y][x]):a[x][y]=query(x,y);}
vector<pii>guess(int n)
{
    vector<pii>res;
    vii sz,p(n+1,0);
    rep(i,2,n)sz.emplace_back(ask(1,i));
    int rt=min_element(all(sz))-sz.begin()+2;
    sz.resize(1);
    sz[0]=0;
    rep(i,1,n)sz.emplace_back((i==rt)?n:ask(rt,i));

    iota(all(p),0);
    sort(all(p),[&](int x,int y){return sz[x]<sz[y];});
    int lst=1;
    vector<bitset<N>>vis(n+1);  //vis 存子树信息
    rep(i,1,n)vis[i][i]=1;
    rep(i,2,n)
    {
        int tot=1;
        while(lst<=i&&sz[p[lst]]<sz[p[i]])lst++;// 显然 sz 相等的可以忽略
        for(int j=lst-1;j>=1;j--)
            if(tot+sz[p[j]]<=sz[p[i]]&&!vis[p[i]][p[j]]&&ask(p[i],p[j])!=sz[p[i]]*sz[p[j]])tot+=sz[p[j]],vis[p[i]]|=vis[p[j]],res.emplace_back(make_pair(p[i],p[j]));
        if(tot<sz[p[i]])
            for(int j=lst-1;j>=1;j--)
                if(tot+sz[p[j]]<=sz[p[i]]&&!vis[p[i]][p[j]]&&sz[p[j]]==n-sz[p[i]]&&ask(p[i],p[j])==sz[p[i]]*sz[p[j]])tot+=sz[p[j]],vis[p[i]]|=vis[p[j]],res.emplace_back(make_pair(p[i],p[j]));
    }
    return res;
}
signed main()
{
    int n;
    cin>>n;
    vector<pii>res=guess(n);
    cout<<"!\n";
    for(auto [x,y]:res)cout<<x<<" "<<y<<"\n";
    return 0;
}
int query(int u,int v)
{
    cout<<u<<" "<<v<<"\n";
    int x;
    return cin>>x,x;
}
``````
