### [P8394 [BalticOI 2022 Day2] Boarding Passes](https://www.luogu.com.cn/problem/P8394)

先考虑暴力一点的做法。我们枚举第 $i$ 组上船之前已经上船的组的集合 $sta$，依次枚举上船的人 $j$，假设他左边有 $a$ 个 $sta$ 组的，有 $b$ 个 $i$ 组的，右边的分别为 $c,d$，那么他从左侧上船的贡献为 $a+0.5 \times b$，从右侧上船的贡献为 $c+0.5 \times d$。但是这样复杂度太高了，无法接受。

首先，我们看看有没有什么是可以预处理的。不难发现，我们可以求出 $val_{i,j,k}$ 表示第 $i$ 组已经上船，第 $j$ 组有 $k$ 个人从左边上船，其他从右边上船对第 $i$ 组造成的打扰期望是多少。这个很好求，直接枚举 $j$ 的每一个人，不断加上前缀中第 $i$ 组的人数和后缀中第 $i$ 组的人数。

枚举第 $i$ 组上船之前已经上船的组的集合 $sta$ 实际上就是一个状压 $dp$，这个不好优化，考虑优化后面枚举每一个人从哪一侧上船的部分。感性理解一下，我们会发现每一组一定是第一个人到第 $k$ 个人从左边上，然后第 $k+1$ 个人到最后一个人从右边上。那么我们令 $cost_{i,j,k}$ 表示在 $j$ 之前已经上船的组的集合为 $i$，有 $k$ 个人从左边上船的最小打扰期望。打个表可以发现，这是一个关于 $k$ 的凹函数，因此我们可以三分或者倍增找到最小值，这样复杂度就可以接受了。

code 
```
#include <bits/stdc++.h>
using namespace std;
typedef long double ld;
const int N=1e5+10,M=20;
int n,m;
char str[N];
int val[M][M][N];
vector<int> pos[M];
int id[30],sum[N],vis[N];
ld f[1<<15];
inline ld calc(int x)//同组之间造成的打扰
{
    return (ld)x*(x-1)/4;
}
inline ld calc(int sta,int i,int j)
{
    ld res=0;
    for (int k=1;k<=m;++k) if (sta>>(k-1)&1) res+=val[k][i][j];
    int size=(int)pos[i].size();
    res+=calc(j)+calc(size-j);
    return res;
}   
inline ld calc(int sta,int i)
{
    int k=0;
    for (int j=(1<<16);j;j>>=1)
    {
        if (k+j<=(int)pos[i].size()&&calc(sta,i,k+j)<calc(sta,i,k+j-1)) k+=j;
    }
    return calc(sta,i,k);
}
int main()
{
    ios::sync_with_stdio(false);
    cin.tie(0);
    cin>>str+1;
    n=strlen(str+1);
    for (int i=1;i<=n;++i) 
    {
        if (!id[str[i]-'A']) id[str[i]-'A']=++m;
        pos[id[str[i]-'A']].emplace_back(i);
    }
    for (int i=1;i<=m;++i)
    {
        memset(vis,0,sizeof vis);
        for (int j:pos[i]) vis[j]=true;
        for (int j=1;j<=n;++j) sum[j]=sum[j-1]+vis[j];
        for (int j=1;j<=m;++j)
        {
            if (i==j) continue;
            int cur=0;
            for (int k=0;k<(int)pos[j].size();++k)
            {
                cur+=sum[pos[j][k]];
                val[i][j][k+1]+=cur;
            }
            cur=0;
            for (int k=(int)pos[j].size()-1;k>=0;--k)
            {
                cur+=sum[n]-sum[pos[j][k]];
                val[i][j][k]+=cur;
            }
        }
    }
    fill(f,f+(1<<m),1e18);
    f[0]=0;
    for (int i=0;i<(1<<m);++i)
    {
        for (int j=1;j<=m;++j)
        {
            if (i>>(j-1)&1) continue;
            f[i|(1<<j-1)]=min(f[i|(1<<j-1)],f[i]+calc(i,j));
        }
    }
    cout<<setiosflags(ios::fixed)<<setprecision(3);
    cout<<f[(1<<m)-1]<<endl;
    return 0;
}
```
