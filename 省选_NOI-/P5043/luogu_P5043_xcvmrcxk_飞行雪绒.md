注意到，数据范围很友好，这启发我们回归淳朴。

- 我们可以不用找重心，直接暴力换根做树哈希。
- 合并子树的时候对其哈希值扰动后再累加。
- 两无根树同构，其由步骤二得出的哈希值集合必有交集，直接暴力比对即可。

时间复杂度 $\mathcal{O}(n^2m^2)$，空间复杂度 $\mathcal{O}(nm)$。

```cpp
#include<bits/stdc++.h>
using namespace std;
#define ull unsigned long long
const int N=55;
int m,n;
ull h[N];
vector<ull>ans[N];
vector<int>e[N];
ull shift(ull x)//扰动函数
{x^=x<<13,x^=x>>7,x^=x<<17;return x;}
void dfs(int x,int f)
{
    h[x]=1;//初始值为1
    for(auto y:e[x])
        if(y!=f)dfs(y,x),
        h[x]+=shift(h[y]);
}
int get(int i)
{
    for(auto x:ans[i])
        for(int j=1;j<=i;j++)//从前往后找
            for(auto y:ans[j])
                if(x==y)
                    return j;
}
signed main()
{
    ios::sync_with_stdio(0);
    cin.tie(0);cout.tie(0);
    cin>>m;
    for(int i=1;i<=m;i++)
    {
        cin>>n;
        for(int j=1;j<=n;j++)
            e[j].clear();
        for(int x,y=1;y<=n;y++)
        {   
            cin>>x;if(x)
            e[x].push_back(y),
            e[y].push_back(x);
        }
        for(int x=1;x<=n;x++)//换根
            dfs(x,0),ans[i].push_back(h[x]);
    }
    for(int i=1;i<=m;i++)
        cout<<get(i)<<'\n';
    return 0;
}
```

显然有更优秀的做法，但奈不住它好写啊。
