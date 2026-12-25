注意到所有水域格子构成一个连通的海洋，所以我们可以把陆地变成这样![image.png](https://cdn.luogu.com.cn/upload/image_hosting/r8vi1j0w.webp)或者![image.png](https://cdn.luogu.com.cn/upload/image_hosting/x4m3dkxu.webp)这样，惊人的发现这两个东西居然都是树形的，于是我们只要搞两个 LCA 即可。  
## 代码
```cpp
#include<bits/stdc++.h>
using namespace std;
string s[1010];
int a,ci,shu,bj1[1010][1010],bj2[1010][1010],f[1000010][34],g[1000010][34],shen[1000010],shen1[1000010];
vector<int>v1[1000010],v[1000010];
map<int,int>pan[1000010],pan1[1000010];
void dfs(int x,int _1987)
{
    shen[x]=shen[_1987]+1;
    f[x][0]=_1987;
    for(auto s:v[x])
    {
        if(s==_1987)
            continue;
        dfs(s,x);
    }
}
void dfs1(int x,int _1987)
{
    shen1[x]=shen1[_1987]+1;
    g[x][0]=_1987;
    for(auto s:v1[x])
    {
        if(s==_1987)
            continue;
        dfs1(s,x);
    }
}
void init()
{
    for(int i = 1;i<=25;i++)
    {
        for(int j = 1;j<=ci;j++)
        {
            f[j][i]=f[f[j][i-1]][i-1];
        }
    }
    for(int i = 1;i<=25;i++)
    {
        for(int j = 1;j<=shu;j++)
        {
            g[j][i]=g[g[j][i-1]][i-1];
        }
    }
}
int lca(int x,int y)
{
    if(shen[x]<shen[y])
        swap(x,y);
    for(int i = 25;i>=0;i--)
    {
        if(shen[f[x][i]]>=shen[y])
            x=f[x][i];
    }
    if(x==y)
        return x;
    for(int i = 25;i>=0;i--)
    {
        if(f[x][i]!=f[y][i])
        {
            x=f[x][i];
            y=f[y][i];
        }
    }
   return f[x][0];
}
int ju(int x,int y)
{
    return shen[x]+shen[y]-2*shen[lca(x,y)];
}
int lcaa(int x,int y)
{
    if(shen1[x]<shen1[y])
        swap(x,y);
    for(int i = 25;i>=0;i--)
    {
        if(shen1[g[x][i]]>=shen1[y])
            x=g[x][i];
    }
    if(x==y)
        return x;
    for(int i = 25;i>=0;i--)
    {
        if(g[x][i]!=g[y][i])
        {
            x=g[x][i];
            y=g[y][i];
        }
    }
   return g[x][0];
}
int ju1(int x,int y)
{
    return shen1[x]+shen1[y]-2*shen1[lcaa(x,y)];
}
int main()
{
    int T;
    cin>>a>>T;
    for(int i = 1;i<=a;i++)
    {
        cin>>s[i];
        s[i]=" "+s[i];
    }
    int sum = 0;
    for(int i = 1;i<=a;i++)
    {
        if(sum==0&&s[1][i]=='#')
        {
            ci++;
            bj1[1][i]=ci;
            sum=1;
        }
        else if(s[1][i]=='#')
        {
            bj1[1][i]=ci;
        }
        else
        {
           sum=0; 
        }
    }
    for(int i = 2;i<=a;i++)
    {
        sum=0;
        for(int j = 1;j<=a;j++)
        {
            if(sum==0&&s[i][j]=='#')
            {
                ci++;
                bj1[i][j]=ci;
                sum=1;
                if(s[i-1][j]=='#'&&pan[bj1[i][j]][bj1[i-1][j]]==0)
                {
                    pan[bj1[i][j]][bj1[i-1][j]]=pan[bj1[i-1][j]][bj1[i][j]]=1;
                    v[bj1[i][j]].push_back(bj1[i-1][j]);
                    v[bj1[i-1][j]].push_back(bj1[i][j]);
                }
            }
            else if(s[i][j]=='#')
            {
                bj1[i][j]=ci;
                if(s[i-1][j]=='#'&&pan[bj1[i][j]][bj1[i-1][j]]==0)
                {
                    pan[bj1[i][j]][bj1[i-1][j]]=pan[bj1[i-1][j]][bj1[i][j]]=1;
                    v[bj1[i][j]].push_back(bj1[i-1][j]);
                    v[bj1[i-1][j]].push_back(bj1[i][j]);
                }
            }
            else
            {
                sum=0; 
            }
        }
    }
    sum=0;
    for(int i = 1;i<=a;i++)
    {
        if(sum==0&&s[i][1]=='#')
        {
            shu++;
            bj2[i][1]=shu;
            sum=1;
        }
        else if(s[i][1]=='#')
        {
            bj2[i][1]=shu;
        }
        else
        {
           sum=0; 
        }
    }
    for(int j = 2;j<=a;j++)
    {
        sum=0;
        for(int i = 1;i<=a;i++)
        {
            if(sum==0&&s[i][j]=='#')
            {
                shu++;
                bj2[i][j]=shu;
                sum=1;
                if(s[i][j-1]=='#'&&pan1[bj2[i][j]][bj2[i][j-1]]==0)
                {
                    pan1[bj2[i][j]][bj2[i][j-1]]=pan1[bj2[i][j-1]][bj2[i][j]]=1;
                    v1[bj2[i][j]].push_back(bj2[i][j-1]);
                    v1[bj2[i][j-1]].push_back(bj2[i][j]);
                }
            }
            else if(s[i][j]=='#')
            {
                bj2[i][j]=shu;
                if(s[i][j-1]=='#'&&pan1[bj2[i][j]][bj2[i][j-1]]==0)
                {
                    pan1[bj2[i][j]][bj2[i][j-1]]=pan1[bj2[i][j-1]][bj2[i][j]]=1;
                    v1[bj2[i][j]].push_back(bj2[i][j-1]);
                    v1[bj2[i][j-1]].push_back(bj2[i][j]);
                }
            }
            else
            {
                sum=0; 
            }
        }
    }
    dfs(1,0);
    dfs1(1,0);
    init();
    while(T--)
    {
        int x,y,z,w;
        cin>>x>>y>>z>>w;
        cout <<ju(bj1[x][y],bj1[z][w])+ju1(bj2[x][y],bj2[z][w])<<"\n";
    }
    return 0;
}
```
