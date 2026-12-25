### 题解：P12104 [NERC2024] Managing Cluster 
### 题意
给你 $2 \times n$ 个点，每个点一个权值，你可以将一些点的权值交换，使得权值的相同的点直接相连的数量最多，输出一种交换方案。  
### 思路
我同学说一眼树形 dp 即可，但是我太菜了，手玩了一下发现其实直接贪心即可，然后我觉得从根开始不知道子树的形状可能不是最优的，于是类似拓扑从叶子节点开始往上贪心，遇到可以匹配的父节点就匹配。  
至于证明，我是感性理解加手玩，但是我们的 [@Geometry_jhx](https://www.luogu.com.cn/user/1437339) 大佬提出说可以把边当成点进行多色染色，答案显然是颜色数量的最大值，然后发现无论从哪个叶子开始，虽然颜色集合可能不同，但是取最大值是一样的，也就是说可能原本染 $2$ 有 $3$ 个，染 $3$ 有 $2$ 个，现在变成了染 $3$ 有 $3$ 个，染 $2$ 有 $2$ 个。  
然后统计答案就是将要交换的点连边遍历一边就可以了。但是交换过后要沿着链继续往下传递。具体实现可以看代码。
### Code
```cpp
#include <bits/stdc++.h>
using namespace std;
const int N=2e5+5;

int t;
int n;
int a[N];
int head[N],cnt;
int out[N];
int tmp[N],num;
int tot;
int col[N];
int idx=0;
int father[N];
//pair<int,int> jhx[N],ans[N],match[N];
int vis[N];
struct node{
    int u,to,next;
}e[N*2],E[N*2];

struct edge{
    int first,second;
}jhx[N],ans[N],match[N];

namespace Flower{
    inline int read(){
        int x=0,f=1;char c=getchar();
        while (c<'0'||c>'9') {if (c=='-') f=-1;c=getchar();}
        while (c>='0'&&c<='9') {x=x*10+c-'0';c=getchar();}
        return x*f;
    }
    
    inline void write(int x){
        if (x<0){putchar('-');x=-x;}
        if (x>9) write(x/10);
        putchar(x%10+'0');
        return ;
    }
}using namespace Flower;

inline void adde(int u,int v){
    e[++cnt].u=u;
    e[cnt].to=v;
    e[cnt].next=head[u];
    head[u]=cnt;
}

inline void topu(){
    queue<int> q;
    for (int i=1;i<=n;i++){
        //cout <<"check:: "<<i<<" "<<out[i]<<endl;
        if (!out[i])
            q.push(i);
    }
    while (!q.empty()){
        int u=q.front();
        q.pop();
        if (vis[u])
            continue;
        for (int i=head[u];i!=-1;i=e[i].next){
            int v=e[i].to;
            if (vis[v])
                continue;
            vis[u]=vis[v]=1;
            match[++idx]={u,v};
            col[u]=col[v]=idx;
            int fa=father[v];
            if (fa>0&&!vis[fa]){
                out[fa]--;
                if (!out[fa])
                    q.push(fa);
            }
            break;
        }
    }
}

inline void dfs2(int u,int fa){
    father[u]=fa;
    for (int i=head[u];i!=-1;i=e[i].next){
        int v=e[i].to;
        if (v==fa)
            continue;
        out[u]++;
        dfs2(v,u);
    }
}

int main(){
    t=read();
    while (t--){
        n=read();
        n*=2;
        for (int i=1;i<=n;i++){
            head[i]=-1;
            vis[i]=0;
            out[i]=0;
            jhx[i]={0,0};
            col[i]=0;
        }
        cnt=num=0;
        tot=0;
        idx=0;
        for (int i=1;i<=n;i++){
            a[i]=read();
            if (!jhx[a[i]].first)
                jhx[a[i]].first=i;
            else
                jhx[a[i]].second=i;
        }
        for (int i=1;i<n;i++){
            int x=read(),y=read();
            adde(x,y);
            adde(y,x);
        }
        dfs2(1,0);
        topu();
        for (int i=1;i<=n;i++)
            if (!vis[i])
                tmp[++num]=i;
        for (int i=1;i<=num;i+=2)
            match[++idx]={tmp[i],tmp[i+1]},col[tmp[i]]=idx,col[tmp[i+1]]=idx;
        //cout <<"cehck:: "<<endl;
        for (int i=1;i<=idx;i++){
            int x=match[i].first,y=match[i].second;
            while (a[x]!=a[y]){
                int cc=a[x];
                int z=(jhx[cc].first==x?jhx[cc].second:jhx[cc].first);
                ans[++tot]={y,z};
                int ny=a[y];
                if (jhx[cc].first==z)
                    jhx[cc].first=y;
                else
                    jhx[cc].second=y;
                if (jhx[ny].first==y)
                    jhx[ny].first=z;
                else
                    jhx[ny].second=z;
                swap(a[y],a[z]);
                x=z;
                int w=col[z];
                y=(match[w].first==z?match[w].second:match[w].first);
            }
        }
        write(tot),puts("");
        for (int i=1;i<=tot;i++)
            write(ans[i].first),printf(" "),write(ans[i].second),puts("");
    }
    return 0;
}
//Love Flower
//死亡不是終點 遺忘才是
```
