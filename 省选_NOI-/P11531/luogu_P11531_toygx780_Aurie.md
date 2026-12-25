# P11531 [THUPC2025 初赛] 检查站【题解】

题面要求**通知最少的分部，使得火车站 $1$ 到火车站 $n$ 的所有可能路线上都有一个有检查站的铁路**，等价于**删除最少分部，使 $1$ 到 $n$ 不连通**。此时可以想到最小割算法。

在原图跑最小割显然是错误的，因为并不是每删一条边都有代价，所以要建一些辅助边。对于一个分部，删除其整个分部只有一的代价，所以可以把原图的边的流量都建成无穷，然后建 $c$ 个边也就是 $2c$ 个点代表所有的分部，流量均为 $1$。让同一个分部的每一条边中间都插入一条代表该分部的边，因为同一分部的所有边起点或终点都相同，所以让这些边都连在一条边上不会影响正确性。

## 代码（ISAP）

```cpp
#include<bits/stdc++.h>
using namespace std;
template<typename T>
void read(T &x){x=0;char ch=getchar();int f=1;while(!isdigit(ch)){if(ch=='-'){f=-1;}ch=getchar();}while(isdigit(ch)){x=x*10+ch-'0';ch=getchar();}x*=f;}
template<typename T>
void print(const T &x){if(x>9){print(x/10);}putchar(x%10|0x30);}
template<typename T>
void printcs(const T &x){if(x<0){print(-x);}else{print(x);}putchar(' ');}
template<typename T>
void println(const T &x){if(x<0){print(-x);}else{print(x);}putchar('\n');}

const int N = 3e5+10,M = 4e5+10,INF = 0x3f3f3f3f;

int n,m,c,x,y,r,hd[N],ed[M],nxt[M],val[M],idx=1,s,t,now[N];
void add(int x,int y,int v){
    ed[++idx] = y;
    val[idx] = v;
    nxt[idx] = hd[x];
    hd[x] = idx;

    ed[++idx] = x;
    nxt[idx] = hd[y];
    hd[y] = idx;
}
int dis[N],gap[N];
void bfs(){
    queue<int> q;
    q.push(t);
    for(int i = 1;i<=n+c*2;++i)dis[i]=-1;
    dis[t] = 0;
    gap[0] = 1;
    while(q.size()){
        int u = q.front();
        q.pop();
        for(int i = hd[u];i;i=nxt[i]){
            int v = ed[i];
            if(~dis[v])continue;
            dis[v]=dis[u]+1;
            ++gap[dis[v]];
            q.push(v);
        }
    }
}
int dfs(int u,int flow){
    if(u==t)return flow;
    int tmp,sum=0;
    for(int i = now[u];i;i=nxt[i]){
        now[u ] = i;
        const int v = ed[i];
        if(val[i]>0&&dis[v]+1==dis[u]){
            tmp = dfs(v,min(val[i],flow));
            val[i]-=tmp;
            val[i^1]+=tmp;
            flow-=tmp;
            sum+=tmp;
            if(!flow)return sum;
        }
    }
    if(--gap[dis[u]]==0)dis[s]=n+c*2+1;
    ++dis[u];
    ++gap[dis[u]];
    return sum;
}
int ans = 0;
int main(){
    read(n),read(m),read(c);
    for(int i = 1;i<=c;++i){
        read(x);
        add(n+i,n+i+c,1);
    }
    for(int i = 1;i<=m;++i){
        read(x),read(y),read(r);
        add(x,r+n,1);//实际流量无需建成正无穷，建成 1 也是一样的，但跑的更快。
        add(r+n+c,y,1);
    }
    s=1;
    t=n;
    bfs();
    while(dis[s]<n+c*2){
        for(int i = 1;i<=n+c*2;++i){
            now[i] = hd[i];
        }
        ans+=dfs(s,INF);
    }
    print(ans);
    return 0;
}
```
