:::info[我毫无头绪]
无需考虑光是怎么传过去的。

光能通过的充要条件是光学元件没有把通道给堵死。
:::
:::info[该使用什么算法]
问题可以转变成：去除最少的光学元件，使得上下表面不连通。
:::info[灵光乍现]
将相交的光学元件之间建边，然后跑一遍最小割。
:::
::::info[如何判断相交]
:::info[圆圆之间]
圆心距离小于半径之和则相交。
:::
:::info[方方之间]
将矩形转换成 $x$ 和 $y$ 方向上的投影，若两条线段都有交点则两个矩形相交。
:::
:::info[方圆之间]
考虑圆心到达矩形长和宽的距离（若圆心的投影本来就在长或者宽上就不考虑），用勾股定理算出最短距离，若小于半径则相交。
:::
::::
:::warning[该做法的特点]
因为只计算距离，无需用 double 类型。只需注意平方要开 long long 防止溢出。
:::
:::success[AC]
```cpp
#include<bits/stdc++.h>
#define int long long
#define pii pair<int,int>
#define pb push_back
#define mk make_pair
#define gc getchar
using namespace std;
const int N=910,M=800010,mod=1e9+7,inf=1e18;

int rd(){
    int s=0,w=1;
    char ch=gc();
    while(ch<'0'||ch>'9'){
        if(ch=='-') w=-1;
        ch=gc();
    }
    while(ch>='0'&&ch<='9') s=s*10+ch-'0',ch=gc();
    return s*w;
}

struct circle{int x,y,r,pos;}c[N];
struct square{int sx,sy,ex,ey,pos;}s[N];
int x,y,n,st[N];

bool judge(int i,int j){
    int ti=st[i],tj=st[j];
    if(ti==1&&tj==1){
        int dx=c[i].x-c[j].x,dy=c[i].y-c[j].y,rr=c[i].r+c[j].r;
        return dx*dx+dy*dy<=rr*rr;
    }
    if(ti==2&&tj==2) return s[i].ex>=s[j].sx&&s[i].sx<=s[j].ex&&s[i].ey>=s[j].sy&&s[i].sy<=s[j].ey;
    int x,y,r,l,r2,b,t;
    if(ti==1) x=c[i].x,y=c[i].y,r=c[i].r,l=s[j].sx,r2=s[j].ex,b=s[j].sy,t=s[j].ey;
    else x=c[j].x,y=c[j].y,r=c[j].r,l=s[i].sx,r2=s[i].ex,b=s[i].sy,t=s[i].ey;
    int cx=max(l,min(x,r2)),cy=max(b,min(y,t));
    int dx=x-cx,dy=y-cy;
    return dx*dx+dy*dy<=r*r;
}

int head[N],nxt[M],ver[M],edge[M],tot=1;
int dis[N],now[N];
int S=1,T=2;

void add(int x,int y,int z){nxt[++tot]=head[x],head[x]=tot,ver[tot]=y,edge[tot]=z;}
void addn(int x,int y,int z){add(x,y,z),add(y,x,0);}

bool bfs(){
    for(int i=1;i<N;i++) dis[i]=inf;
    queue<int> q;
    q.push(S);
    dis[S]=0,now[S]=head[S];
    while(q.size()){
        int x=q.front();q.pop();
        for(int i=head[x];i;i=nxt[i]){
            int v=ver[i];
            if(edge[i]>0&&dis[v]==inf){
                q.push(v);
                now[v]=head[v];
                dis[v]=dis[x]+1;
                if(v==T) return 1;
            }
        }
    }
    return 0;
}

int dfs(int x,int sm){
    if(x==T) return sm;
    int k,res=0;
    for(int &i=now[x];i&&sm;i=nxt[i]){
        int v=ver[i];
        if(edge[i]>0&&dis[v]==dis[x]+1){
            k=dfs(v,min(sm,edge[i]));
            if(k==0) dis[v]=inf;
            else{
                edge[i]-=k;
                edge[i^1]+=k;
                res+=k;
                sm-=k;
            }
        }
    }
    return res;
}

signed main(){
    x=rd(),y=rd(),n=rd();
    s[1]={-inf,-inf,x,0,1};
    s[2]={0,y,inf,inf,2};
    st[1]=st[2]=2;
    for(int i=3;i<=n+2;i++){
        addn(i,i+n,1);
        int op=rd();
        if(op==1) c[i].x=rd(),c[i].y=rd(),c[i].r=rd(),c[i].pos=i,st[i]=1;
        else s[i].sx=rd(),s[i].sy=rd(),s[i].ex=rd(),s[i].ey=rd(),s[i].pos=i,st[i]=2;
        for(int j=1;j<i;j++){
            if(judge(i,j)){
                if(j==1) addn(1,i,inf);
                else if(j==2) addn(i+n,2,inf);
                else{
                    addn(i+n,j,inf);
                    addn(j+n,i,inf);
                }
            }
        }
    }
    int ans=0;
    while(bfs()) ans+=dfs(S,inf);
    cout<<ans<<endl;
    return 0;
}
```
:::
