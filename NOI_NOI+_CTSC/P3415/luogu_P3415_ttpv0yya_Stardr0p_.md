定义一个空点的贡献为它**上下左右水晶柱个数的最小值**，则题目可以转化为要求我们计算所有空点贡献的最大值及其个数。

发现直接维护并计算答案非常难做，所以考虑二分答案 $k$，每次二分计算有多少个空点满足贡献 $\geq k$。

我们可以用类似扫描线的思路，按 $x$ 坐标从左到右扫描，并维护每一列的点的贡献。

在每列 $y$ 内定义如下变量：$avl_x$ 表示点 $(x,y)$ 处是否有水晶柱，$dn_x$ 表示点 $(x,y)$ 左边的点数。

然后就可以用一棵线段树（或者树状数组）来维护区间内的合法点数（满足左右点数最小值 $\geq k$ 且 $avl$ 值为 $1$ 的点数）。每次将上一列的所有点置为可用并归入左边点中，当前列的所有点置为不可用，便可以维护左右最小值满足条件的点数，线段树单点修改调用次数 $\mathcal{O}(n)$。

上下最小值如何维护？其实只需要给每行的 $x$，每次累加答案的时候只累加合法区间内的答案即可，也就是该行内从上往下数第 $k$ 个点和从下往上数第 $k$ 个点之间的这部分区域（不包含两端）。

总时间复杂度 $\mathcal{O}(n\log^2{n})$，可以跑过。

AC 代码：
```cpp
#include<bits/stdc++.h>
#define int long long
#define N 100005
#define inf 1000000000
#define mod 998244353
#define eps 1e-9
using namespace std;
int tot[N],x[N],y[N]; //tot 存行的总点数
vector<int> line[N];  //存放每列的所有点
int tr[N<<2],dn[N];   //如题解所述
bool avl[N];
void build(int u,int l,int r)
{
    if(l==r)
    {
        dn[l]=tr[u]=0;
        avl[l]=1;
        return;
    }
    int mid=(l+r)>>1;
    build(u<<1,l,mid);
    build(u<<1|1,mid+1,r);
    tr[u]=tr[u<<1]+tr[u<<1|1];
}
int curk=0;
void mdf1(int u,int l,int r,int c)
{
    if(l==r)
    {
        avl[l]=!avl[l]; //这里采用反转标记的思路，可以在一个函数内完成所有修改
        if(avl[l]==0) tr[u]=0;
        else
        {
            dn[l]++; //归入下方点
            if(min(dn[l],tot[l]-dn[l])>=curk) tr[u]=1; //判断合法
        }
        return;
    }
    int mid=(l+r)>>1;
    if(c<=mid) mdf1(u<<1,l,mid,c);
    else mdf1(u<<1|1,mid+1,r,c);
    tr[u]=tr[u<<1]+tr[u<<1|1];
}
int qry(int u,int l,int r,int cl,int cr)
{
    if(l>=cl && r<=cr) return tr[u];
    int mid=(l+r)>>1;
    int ans=0;
    if(mid>=cl) ans+=qry(u<<1,l,mid,cl,cr);
    if(mid<cr) ans+=qry(u<<1|1,mid+1,r,cl,cr);
    return ans;
}
signed main()
{
    int n;
    cin>>n;
    for(int i=1;i<=n;i++)
    {
        cin>>x[i]>>y[i];
        tot[x[i]]++;
        line[y[i]].push_back(x[i]);
    }
    for(int i=0;i<=n;i++) sort(line[i].begin(),line[i].end()); //预处理排序
    int l=0,r=n/4; //上界只能顶到 n/4
    int ans=0;
    while(l<r)
    {
        curk=(l+r+1)>>1;
        build(1,0,n);
        int maxk=0;
        for(int i=0;i<=n;i++)
        {
            if(i) for(auto j:line[i-1]) mdf1(1,0,n,j);
            for(auto j:line[i]) mdf1(1,0,n,j);
            if(line[i].size()<=curk) continue;
            int lk=line[i][curk-1]+1,rk=line[i][line[i].size()-curk]-1;
            if(lk>rk) continue;
            maxk+=qry(1,0,n,lk,rk);
        }
        if(maxk) l=curk,ans=maxk;
        else r=curk-1;
    }
    if(l==0) cout<<"0\n0";
    else cout<<l<<'\n'<<ans<<'\n';
    return 0;
}
```
