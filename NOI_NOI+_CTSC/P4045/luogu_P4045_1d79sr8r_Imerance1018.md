## Description
[传送门](https://www.luogu.com.cn/problem/P4045)

## Solution

看到多个字符串，先把 AC 自动机建出来。发现 $n$ 很小，考虑对 $n$ 进行状压，标准的 AC 自动机上 DP。

套路地定义 $f_{i,j,S}$ 表示走到 AC 自动机上节点 $i$，已填字符串长度为 $j$，表示包含字符串集合的二进制数为 $S$ 的方案数。使用刷表法，枚举下一步填哪个字母进行转移。

需要在 AC 自动机上处理出走到第 $i$ 个节点时新包含了哪些字符串，显然为 fail 树上该节点所有祖先节点的状态按位或的结果，对 fail 树进行一遍 dfs 即可。

由于答案还要输出方案，可以先 dfs 处理出所有最后对答案有贡献（即能直接或间接转移到满足 $j=L$ 且 $S=2^n-1$ 的状态）的状态，然后递归输出答案。将字母从小到大选择即可解决字典序的问题。

时空复杂度 $O(L\sum \left| s_i \right|2^n)$。

## Code
```cpp
#include<bits/stdc++.h>
#define int long long
using namespace std;
const int N=110;


namespace ACAM
{
    struct node
    {
        int son[26],fail,cnt;
        node(){memset(son,0,sizeof(son));fail=cnt=0;}
    }t[N];
    int tot,idx;
    int q[N],head,tail;
    vector<int>G[N];

    void init(){tot=0;head=1,tail=0;}
    void insert(string x,int idx)
    {
        int u=0;
        for(int i=0;i<(int)x.size();i++)
        {
            int &v=t[u].son[x[i]-'a'];
            if(!v)v=++tot;
            u=v;
        }
        t[u].cnt|=(1<<(idx-1));
    }
    void build()
    {
        for(int i=0;i<26;i++)
        {
            int v=t[0].son[i];
            if(!v)continue;
            q[++tail]=v;
            G[0].emplace_back(v);
        }
        while(head<=tail)
        {
            int u=q[head++];
            for(int i=0;i<26;i++)
            {
                int &v=t[u].son[i],f=t[t[u].fail].son[i];
                if(v)
                {
                    t[v].fail=f;
                    G[f].emplace_back(v);
                    q[++tail]=v;
                }
                else v=f;
            }
        }
    }
    void dfs(int x)
    {
        for(auto y:G[x])
        {
            t[y].cnt|=t[x].cnt;
            dfs(y);
        }
    }
};
using namespace ACAM;

int n,L;
int f[110][26][1<<10];
bool vis[110][26][1<<10],pd[110][26][1<<10];
void make_tag(int x,int y,int z)
{
    if(!f[x][y][z]||pd[x][y][z]==1)return;
    pd[x][y][z]=1;
    if(y==L)
    {
        vis[x][y][z]=(z==(1<<n)-1);
        return;
    }
    for(int l=0;l<26;l++)
    {
        int nxt=t[x].son[l];
        make_tag(nxt,y+1,z|t[nxt].cnt);
        vis[x][y][z]|=vis[nxt][y+1][z|t[nxt].cnt];
    }
}
void solve(int x,int y,int z,string res)
{
    if(!vis[x][y][z])return;
    if(y==L)
    {
        cout<<res<<"\n";
        return;
    }
    for(int l=0;l<26;l++)
    {
        int nxt=t[x].son[l];
        solve(nxt,y+1,z|t[nxt].cnt,res+(char)(l+'a'));
    }
}
signed main()
{
    init();
    cin>>L>>n;
    for(int i=1;i<=n;i++)
    {
        string x;
        cin>>x;
        insert(x,i);
    }
    build();
    dfs(0);
    f[0][0][0]=1;
    for(int j=0;j<L;j++)
        for(int i=0;i<(1<<n);i++)
            for(int k=0;k<=tot;k++)
            {
                if(!f[k][j][i])continue;
                for(int l=0;l<26;l++)
                {
                    int nxt=t[k].son[l];
                    f[nxt][j+1][i|t[nxt].cnt]+=f[k][j][i];
                }
            }
    int sum=0;
    for(int i=0;i<=tot;i++)sum+=f[i][L][(1<<n)-1];
    cout<<sum<<"\n";
    if(sum>42)return 0;
    make_tag(0,0,0);
    solve(0,0,0,"");
    return 0;
}
······
``````
