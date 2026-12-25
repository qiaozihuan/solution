考虑枚举高度与距离的对应关系那么一共有六种情况：

$$
H_i=j-i,H_j=k-j,H_k=k-i\\
H_i=j-i,H_j=k-i,H_k=k-j\\
H_i=k-j,H_j=j-i,H_k=k-i\\
H_i=k-i,H_j=j-i,H_k=k-j\\
H_i=k-i,H_j=k-j,H_k=j-i\\
H_i=k-j,H_j=k-i,H_k=j-i\\
$$

注意到前五种情况我们都可以暴力枚举其中一个值来将当前情况的备选答案数量缩减至 $O(n)$，于是现在只需考虑第六种情况。

我们对式子做个变形可以得到：

$$
i+H_i=k-H_k\\
i-H_i=j-H_j\\
H_j+j=H_k+k\\
$$

发现将每座山峰 $x$ 视作连接 $H_x-x$ 和 $H_x+x$ 的边则 $i,j,k$ 一定对应图上一个三元环，所以我们将所有三元环视作备选答案一定是不漏的。\
而我们又可以在 $O(n\sqrt n)$ 内找出所有 $O(n\sqrt n)$ 个三元环（不会三元环计数的可以看[这里](https://www.luogu.com.cn/problem/solution/P1989)）\
最后我们把所有备选答案去重后暴力 check 一遍即可（注意到 $n\le 2\times 10^5$ 而时限有整整 2s，于是直接 sort 去重即可）。\
最终复杂度 $O(n\sqrt n\log n)$。

:::info[内含代码]
```cpp
#include<bits/stdc++.h>
using namespace std;

map<int,int>mp;
int cnt,deg[400001],vis[400001];
vector<pair<int,int>>Map[400001];
vector<array<int,3>>vec;

long long count_triples(vector<int>H)
{
    int n=H.size();
    for(int i=0;i<n;i++)
    {
        int u=i-H[i],v=i+H[i];
        if(!mp.count(u))
            mp[u]=++cnt;
        if(!mp.count(v))
            mp[v]=++cnt;
        ++deg[mp[u]];
        ++deg[mp[v]];
    }
    for(int i=0;i<n;i++)
    {
        int u=mp[i-H[i]],v=mp[i+H[i]];
        if(deg[u]>deg[v]||(deg[u]==deg[v]&&u>v))
            swap(u,v);
        Map[u].push_back({v,i});
    }
    for(int i=1;i<=cnt;i++)
        vis[i]=-1;
    for(int u=1;u<=cnt;u++)
    {
        for(auto[v,a]:Map[u])
            vis[v]=a;
        for(auto[v,a]:Map[u])
            for(auto[w,b]:Map[v])
                if(~vis[w])
                    vec.push_back({a,b,vis[w]});
        for(auto[v,a]:Map[u])
            vis[v]=-1;
    }
    for(int i=0;i<n;i++)
    {
        int j=H[i]+i;
        if(0<=j&&j<n)
        {
            int k=H[j]+j;
            if(0<=k&&k<n)
                vec.push_back({i,j,k});
        }
    }
    for(int i=0;i<n;i++)
    {
        int j=H[i]+i;
        if(0<=j&&j<n)
        {
            int k=H[j]+i;
            if(0<=k&&k<n)
                vec.push_back({i,j,k});
        }
    }
    for(int j=0;j<n;j++)
    {
        int i=j-H[j];
        if(0<=i&&i<n)
        {
            int k=H[i]+j;
            if(0<=k&&k<n)
                vec.push_back({i,j,k});
        }
    }
    for(int i=0;i<n;i++)
    {
        int k=H[i]+i;
        if(0<=k&&k<n)
        {
            int j=k-H[k];
            if(0<=j&&j<n)
                vec.push_back({i,j,k});
        }
    }
    for(int i=0;i<n;i++)
    {
        int k=H[i]+i;
        if(0<=k&&k<n)
        {
            int j=H[k]+i;
            if(0<=j&&j<n)
                vec.push_back({i,j,k});
        }
    }
    for(auto&i:vec)
        sort(i.begin(),i.end());
    sort(vec.begin(),vec.end());
    vec.erase(unique(vec.begin(),vec.end()),vec.end());
    int ans=0;
    for(auto&[i,j,k]:vec)
    {
        if(!(0<=i)||!(i<j)||!(j<k)||!(k<n))
            continue;
        array<int,3>a{j-i,k-i,k-j},b{H[i],H[j],H[k]};
        sort(a.begin(),a.end());
        sort(b.begin(),b.end());
        if(a==b)
            ++ans;
    }
    return ans;
}。
```
:::
