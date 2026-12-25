环的形状可以表示为四个顶点的大小关系。确定每一个 $2\times 2$ 方格的内部大小关系后，难点变为每个 $2\times 2$ 方格之间的大小关系。

我们考虑钦定值是一直递增的，即每一行从左到右递增、每一列从上到下递增。因为形状只关心相对顺序，不关心绝对值。题目保证有解，而我们可以证明：在任意合法的形状矩阵下，必定存在一个解同时满足这两个单调性质。

现在得知了元素间的大小关系而且图又是一个 DAG，那么就直接用拓扑排序求解了。

::::success[code]
```cpp line-numbers
#include<bits/stdc++.h>
#define int long long
using namespace std;
const int N=505;
int n,m,id[N][N],tot,in[N*N],ans[N][N];
vector<int> edge[N*N];
string s[N];
void add(int x,int y)
{
    edge[x].push_back(y);
    in[y]++;
}
void topo()
{
    queue<int> q;
    for(int i=1;i<=tot;i++)
    {
        if(in[i]==0)
            q.push(i);
    }
    int rk=0;
    while(!q.empty())
    {
        int u=q.front();
        q.pop();
        rk++;
        int x=(u-1)/m+1,y=(u-1)%m+1;
        ans[x][y]=rk;
        for(int v:edge[u])
        {
            in[v]--;
            if(in[v]==0)
                q.push(v);
        }
    }
}
signed main()
{
    ios::sync_with_stdio(false);
    cin.tie(0);
    cout.tie(0);
    cin>>n>>m;
    for(int i=1;i<n;i++)
        cin>>s[i];
    for(int i=1;i<=n;i++)
    {
        for(int j=1;j<=m;j++)
            id[i][j]=++tot;
    }
    for(int i=1;i<=n;i++)
    {
        for(int j=1;j<m;j++)
            add(id[i][j],id[i][j+1]);
    }
    for(int i=1;i<n;i++)
        add(id[i][1],id[i+1][1]);
    for(int i=1;i<n;i++)
    {
        int st=1;
        for(int j=1;j<m;j++)
        {
            int a=id[i][j],b=id[i][j+1],c=id[i+1][j],d=id[i+1][j+1];
            if(s[i][j-1]=='1')
            {
                if(st==1)
                    add(a,d),add(b,c),add(b,d);
                else
                    add(c,b),add(d,a),add(d,b);
            }
            else if(s[i][j-1]=='2')
            {
                if(st==1)  
                    add(a,d),add(c,b),add(d,b);
                else
                    add(a,d),add(c,b),add(b,d);
                st^=1;
            }
            else
            {
                if(st==1)
                    add(a,d),add(c,b),add(b,d);
                else
                    add(a,d),add(c,b),add(d,b);
            }
        }
    }
    topo();
    for(int i=1;i<=n;i++)
    {
        for(int j=1;j<=m;j++)
            cout<<ans[i][j]<<" ";
        cout<<"\n";
    }
    return 0;
}
::::
