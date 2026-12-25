因为每个山洞在一个时间只能出去一个人，考虑将一个山洞拆成 $T$ 个山洞，代表每一个时间的山洞。

~~网络流特有的哲学问题：过去的我不是现在的我。~~

然后由每一个时间的山洞连向汇点，流量为 $1$，这样就保证了同一时间一个山洞只能出去一个人。

接下来将人和山洞连边，这里用 Floyd 求出人和山洞的距离，对于每一个时间的每一个山洞，如果人能在这个时间内到达山洞，那么连一条流量为 $1$ 的边。最后将源点与每个人连一条流量为 $1$ 的边，跑一遍最大流即可求出答案。

```cpp
#include<iostream>
#include<cstdio>
#include<vector>
#include<queue>
#define int long long
using namespace std;
int n,m,t,S,T,dis[100005],now[100005],ans,dist[205][205],tot;
char v[100005];
struct edge{
    int x,v,id;
};
vector<edge>s[100005];
vector<int>cv,pp;
bool bfs(){
    for(int i=1;i<=tot;i++) dis[i]=1e18;
    dis[S]=0;now[S]=0;
    queue<int>q;q.push(S);
    while(q.size()){
        int x=q.front();q.pop();
        for(int i=0;i<s[x].size();i++){
            int y=s[x][i].x,w=s[x][i].v;
            if(w>0&&dis[y]==1e18){
                q.push(y);now[y]=0;dis[y]=dis[x]+1;
                if(y==T) return 1;
            }
        }
    }
    return 0;
}
int dfs(int x,int sum){
    if(x==T) return sum;
    int k,res=0;
    for(int i=now[x];i<s[x].size();i++){
        if(sum==0) break;
        now[x]=i;
        int y=s[x][i].x,w=s[x][i].v,id=s[x][i].id;
        if(w>0&&dis[y]==dis[x]+1){
            k=dfs(y,min(sum,w));
            s[x][i].v-=k;s[y][s[x][i].id].v+=k;
            res+=k;sum-=k;
        }
    }
    if(res==0) dis[x]=0;
    return res;
}
signed main(){
    cin>>n>>m>>t;
    for(int i=1;i<=n*m;i++) for(int j=1;j<=n*m;j++) dist[i][j]=1e18;
    for(int i=1;i<=n*m;i++) dist[i][i]=0;
    for(int i=1;i<=n;i++){
        for(int j=1;j<=m;j++){
            int p=(i-1)*m+j;
            cin>>v[p];
            if(v[p]=='O') cv.push_back(p);
            if(v[p]=='P') pp.push_back(p);
            if(j>1&&v[p]!='*'&&v[p-1]!='*') dist[p][p-1]=dist[p-1][p]=1;
            if(i>1&&v[p]!='*'&&v[p-m]!='*') dist[p][p-m]=dist[p-m][p]=1;
        }
    }
    for(int k=1;k<=n*m;k++){
        for(int i=1;i<=n*m;i++){
            if(dist[k][i]==1e18) continue;
            for(int j=1;j<=n*m;j++){
                if(dist[k][j]==1e18) continue;
                dist[i][j]=min(dist[i][j],dist[i][k]+dist[k][j]);
            }
        }
    }
    S=n*m+1,T=n*m+2,tot=n*m+2;
    for(int i=1;i<=t;i++){
        for(int j=0;j<cv.size();j++){
            int x=cv[j];
            tot++;
            for(int k=0;k<pp.size();k++){
                int y=pp[k];
                if(dist[x][y]<=i){
                    s[y].push_back({tot,1,(int)s[tot].size()});
                    s[tot].push_back({y,0,(int)s[y].size()-1});
                }
            }
            s[tot].push_back({T,1,(int)s[T].size()});
            s[T].push_back({tot,0,(int)s[tot].size()-1});
        }
    }
    for(int i=0;i<pp.size();i++){
        int x=pp[i];
        s[S].push_back({x,1,(int)s[x].size()});
        s[x].push_back({S,0,(int)s[S].size()-1});
    }
    while(bfs()){
        ans+=dfs(S,1e18);
    }
    cout<<ans<<endl;
    return 0;
}
```
