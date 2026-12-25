
正常的费用流被卡了啊。。。

那就祭出 cdq 分治优化建图吧

---

路径不能相交看起来很难做。

考虑如果两条路径在 $A \to B$ 与 $C \to D$ 处相交，那么可以将这个方案改成 $A \to D$ 和 $C \to B$，这样就解决了相交的问题。

然后只有每个点只能走一次的限制了。

考虑费用流，对于每个点建边 $(u, u + n)$，费用为 $1$，容量为 $1$，于是就完成了只能走一次的限制。

源点 $S$ 连上另一个源点 $S'$，费用为 $0$，容量为 $2$，限制了只有 $2$ 个 PACMAN。

对于所有点连边 $(S', u), (u + n, T)$，费用为 $0$，容量为 $+ \infin$。

然后就是枚举点对 $(u, v)$，如果 $v$ 在 $u$ 的右上角，那么建边 $(u + n, v)$，费用为 $0$，容量为 $+ \infin$。

然后图就建完了。但是 $O(n^2)$ 的边数，会喜提 TLE。

边数太多所以考虑优化建图。

先将所有坐标以 $x, y$ 为第一，二关键字排序，这样就保证编号小的点连向编号大的点。

然后 cdq 分治，然后对于编号 $a \in [l, mid]$，应该连向所有 $b \in [mid + 1, r]$ 且 $y_b \ge y_a$ 的点。所以 $[mid + 1, r]$ 的点按照 $y$ 排序一下，就变成了 $a$ 向一段后缀区间连边，直接前后缀优化即可。

边数只有 $O(n \log n)$，于是就不 T 了。跑的飞快，最后一个点 $1.2s \to 50ms$。

```cpp
#include<queue>
#include<cstdio>
#include<vector>
#include<cstring>
#include<algorithm>
const int M=5e5+10;
const int inf=1e9+7;

int n;

int head[M],cnte=1;
struct Edge{
    int to,nxt,cap,flow,cost;
}e[M];
void add(int u,int v,int w,int c){
    e[++cnte]=(Edge){v,head[u],w,0,c};
    head[u]=cnte;
}
void Add(int u,int v,int w,int c){
    // printf("Add(%d, %d, %d, %d)\n",u,v,w,c);
    add(u,v,w,c),add(v,u,0,-c);
}

int tot,s,t,s0;
int dis[M],infl[M],pre[M];
bool vis[M];

std::deque<int>q;
inline bool SPFA(){
    for(int i=0;i<=tot;i++) dis[i]=-inf,infl[i]=inf;
    q.push_back(s),dis[s]=0;
    while(!q.empty()){
        int u=q.front();
        vis[u]=false,q.pop_front();
        for(int i=head[u];i;i=e[i].nxt){
            int v=e[i].to;
            if(e[i].cap>e[i].flow&&dis[v]<dis[u]+e[i].cost){
                dis[v]=dis[u]+e[i].cost,pre[v]=i;
                infl[v]=std::min(infl[u],e[i].cap-e[i].flow);
                if(!vis[v]){
                    if(q.empty()||dis[v]>dis[q.front()]) q.push_front(v);
                    else q.push_back(v);
                }
            }
        }
    }
    return dis[t]!=-inf;
}

int cost;
inline int dfs(int u,int in){
    if(u==t) return in;
    vis[u]=true;
    int out=0;
    for(int i=head[u];i;i=e[i].nxt){
        int v=e[i].to;
        if(vis[v]||e[i].cap<=e[i].flow) continue;
        if(dis[v]==dis[u]+e[i].cost){
            int res=dfs(v,std::min(in,e[i].cap-e[i].flow));
            e[i].flow+=res,e[i^1].flow-=res;
            cost+=res*e[i].cost,in-=res,out+=res;
            if(!in) break;
        }
    }
    if(!out) dis[u]=-23333;
    vis[u]=false;
    return out;
}

struct Position{
    int x,y;
    bool operator<(const Position &o)const{
        return x<o.x||(x==o.x&&y<o.y);
    }
}ps[M];
int lsh[M],len;

int id[M],tmp[M],y[M];
bool cmp(int A,int B){
    return ps[A].y<ps[B].y;
}
void cdq(int l,int r){
    if(l==r) return;
    int mid=(l+r)>>1;
    
    for(int i=mid+1;i<=r;i++) y[i]=ps[i].y;
    std::sort(y+mid+1,y+r+1);
    int len=std::unique(y+mid+1,y+r+1)-y-1;
    for(int i=mid+1;i<=len;i++) id[i]=++tot;
    for(int i=mid+1;i<=r;i++){
        int pos=std::lower_bound(y+mid+1,y+len+1,ps[i].y)-y;
        Add(id[pos],i,inf,0);
    }
    for(int i=mid+1;i<len;i++) Add(id[i],id[i+1],inf,0);
    for(int i=l;i<=mid;i++){
        int pos=std::lower_bound(y+mid+1,y+len+1,ps[i].y)-y;
        if(pos>len) continue;
        Add(i+n,id[pos],inf,0);
    }
    cdq(l,mid),cdq(mid+1,r);
}

int main(){
    scanf("%d",&n);
    for(int i=1;i<=n;i++)
        scanf("%d%d",&ps[i].x,&ps[i].y);
    std::sort(ps+1,ps+1+n);
    s=0,s0=2*n+1,t=tot=2*n+2;
    Add(s,s0,2,0);
    for(int i=1;i<=n;i++)
        Add(s0,i,1,0),Add(i+n,t,1,0),Add(i,i+n,1,1);
    cdq(1,n);

    while(SPFA()) dfs(s,inf);
    printf("%d",cost);
    return 0;
}
```
