最近这题很流行。

我是支持“最后的树一定是原图的生成树”这一理论的。

说个显而易见的证据：删除所有的非树边后，$100\%$ 的余下的图就是原图的生成树。于是我们可以遍历生成树（不妨令这个树是 DFS 生成树），遇到返祖边时，先沿着返祖边走，再沿着返祖边回来并删除返祖边，路径长度为 $2m$。

我是支持“减少重复删除边”这一理论的。

说个显而易见的证据。

上面的路径上，$90\%$ 的边都是重复走的边。

删除的边占比只有 $10\%$，因此考虑优化。观察到欧拉回路不重复走边，符合我们要求。图中可能存在奇点，这个问题可以通过允许重复走边（给生成树上加重边，使得不存在奇点）来解决。

同理，题目也会用条件对欧拉回路表示支持。

分析欧拉回路长度。

树边、加的重边、返祖边。

这几类边加起来边数已经到达了 $m+n-1$。

符合了题目要求。

```cpp
#include <bits/stdc++.h>
#define endl '\n'
#define IL inline
using namespace std;
const int N=3e6+10;
const int INF=0x3f3f3f3f;

IL int read()
{
    int x=0,f=1;
    char c=getchar();
    while(c<'0'||c>'9'){if(c=='-') f=-1;c=getchar();}
    while(c>='0'&&c<='9') x=(x<<3)+(x<<1)+c-'0',c=getchar();
    return x*f;
}

void write(int x)
{
    if(x>9) write(x/10);
    putchar(x%10+'0');
}

int n,m,k,s,cur;
int cnt=1,h[N],to[N],nxt[N],num[N],p[N],deg[N];
void add(int u,int v,int id)
{
    to[++cnt]=v;
    num[cnt]=id;
    nxt[cnt]=h[u];
    h[u]=cnt;
}
bool use[N],vis[N];
void dfs(int u,int fa,int id)
{
    vis[u]=1;
    for(int i=h[u];i;i=nxt[i])
    {
        if(vis[to[i]]||i>2*m+1) continue;
        p[num[i]]=1;
        dfs(to[i],u,num[i]);
    }
    if(deg[u]&1)
    {
        add(u,fa,id);
        add(fa,u,id);
        deg[u]++;
        deg[fa]++;
    }
}
struct node
{
    int x, d;
}ans[N];
void euler(int u,int id)
{
    for(int &i=h[u];i;i=nxt[i])
    {
        if(use[i]) continue;
        use[i]=use[i^1]=1;
        euler(to[i],num[i]);
    }
    ans[++cur]={id,p[id]};
}

signed main()
{
    ios::sync_with_stdio(0);
    cin.tie(0);
    cout.tie(0);
    cin>>n>>m>>k>>s;
    for(int i=1;i<=m;i++)
    {
        int u,v;
        cin>>u>>v;
        add(u,v,i);
        add(v,u,i);
        deg[u]++;deg[v]++;
    }
    dfs(s,0,0);
    euler(s,0);
    cout<<cur-1<<endl;
    for(int i=cur-1;i>=1;i--) cout<<ans[i].x<<' '<<ans[i].d<<endl;
    return 0;
}
```
