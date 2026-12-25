方便起见，称公司为法人，个人为自然人，统称为人。

首先考虑处理所有自环，即自己给自己分配，这个可以考虑用无穷级数求和。比如说，一个法人，如果给自己分配 $p$，那么对于一个持有 $q$ 的人来说，第一次分配的就是 $q$，第二次分配的就是 $pq$，第三次分配的就是 $p^2q$，以此类推，可以得到这个人最后可以得到的就是 $\sum\limits_{i=0}^{\infin}p^iq=\frac q{1-p}$，即和这个人原本得到的在所有非自身的股东中占比是一样的。

然后由于行业这种东西的存在，所以可以有环。换句话说一个行业可以对应一个 SCC。先缩点，然后考虑一个点内部是怎么分的。考虑对每个点都列一个方程，即这个点的直接分配给某个自然人和这个点分配到某个公司分配给某个自然人，可以据此列方程，由于每个点列一个，未知数和点数一样，所以这个方程是可解的。而对于每个自然人都能列出一个方程组，注意到方程组未知数的系数都是一样的，所以可以在高斯消元的时候顺带处理。

那么没了行业，就是 DAG 了，直接平方模拟分钱过程即可。

时间复杂度为 $O(c^2+cp)$。
```cpp
#include<bits/stdc++.h>
using namespace std;
#define __MY_TEST__ 0
inline int read()
{
    int re=0,f=1;
    char ch=getchar();
    while(!isdigit(ch)){if(ch=='-') f=-1; ch=getchar();}
    while( isdigit(ch)) re=(re<<3)+(re<<1)+(ch^48),ch=getchar();
    return re*f;
}
const int N=2e3+5;
int n,m;
vector<pair<int,double> >gra[N];
double P[N][N],ans[N][N],g[N][N];
int dfn[N],low[N],tot;
int st[N],top;
bool vis[N];
int num[N];
void Gauss(vector<int>vec)
{
    // for(auto x:vec) cout<<x<<' ';
    // cout<<endl;
    int tot=0;
    for(auto x:vec) num[x]=++tot;
    for(int i=1;i<=tot;i++) for(int j=1;j<=tot+m;j++) g[i][j]=0;
    for(auto x:vec)
    {
        g[num[x]][num[x]]=1;
        for(int i=1;i<=m;i++) g[num[x]][tot+i]+=P[x][i];
        for(auto xx:gra[x])
        {
            int v=xx.first;
            double w=xx.second;
            if(num[v]) g[num[x]][num[v]]-=w;
            else for(int i=1;i<=m;i++) g[num[x]][tot+i]+=ans[v][i]*w;
        }
    }
    // for(int i=1;i<=tot;i++) for(int j=1;j<=tot+m;j++) cout<<g[i][j]<<" \n"[j==tot+m];
    for(int i=1;i<=tot;i++)
    {
        for(int j=i;j<=tot;j++) if(g[j][i])
        {
            swap(g[j],g[i]);
            break;
        }
        for(int j=tot+m;j>=i;j--) g[i][j]/=g[i][i];
        for(int j=1;j<=tot;j++) if(j!=i) for(int k=tot+m;k>=i;k--)
        {
            g[j][k]-=g[i][k]*g[j][i];
        }
    }
    for(auto x:vec) for(int i=1;i<=m;i++) ans[x][i]=g[num[x]][i+tot];
    for(auto x:vec) num[x]=0;
}
void tarjan(int u)
{
    dfn[u]=low[u]=++tot;
    vis[u]=1;
    st[++top]=u;
    for(auto x:gra[u])
    {
        int v=x.first;
        double w=x.second;
        if(!dfn[v])
        {
            tarjan(v);
            low[u]=min(low[u],low[v]);
        }
        else if(vis[v]) low[u]=min(low[u],dfn[v]);
    }
    if(low[u]==dfn[u])
    {
        vector<int>vec;
        while(st[top]!=u) vec.push_back(st[top]),vis[st[top--]]=0;
        vis[u]=0;
        top--;
        vec.push_back(u);
        Gauss(vec);
    }
}
signed main(){
#if __MY_TEST__
    freopen(".in","r",stdin);
    freopen(".out","w",stdout);
#endif
    n=read(),m=read();
    for(int i=1;i<=n;i++)
    {
        int k=read();
        while(k--)
        {
            char ch=getchar();
            while(!isalpha(ch)) ch=getchar();
            if(ch=='C')
            {
                int num=read();
                double p;
                cin>>p;
                gra[i].emplace_back(num,p/100.00);
            }
            else
            {
                int num=read();
                cin>>P[i][num];
                P[i][num]/=100.00;
                // cout<<i<<' '<<num<<' '<<P[i][num]<<endl;
            }
        }
    }
    // for(int i=1;i<=n;i++) for(auto x:gra[i]) cout<<i<<' '<<x.first<<' '<<x.second<<'\n';
    for(int i=1;i<=n;i++) if(!dfn[i]) tarjan(i);
    for(int i=1;i<=n;i++)
    {
        for(int j=1;j<=m;j++) cout<<fixed<<setprecision(6)<<ans[i][j]<<' ';
        cout<<'\n';
    }
}

```
