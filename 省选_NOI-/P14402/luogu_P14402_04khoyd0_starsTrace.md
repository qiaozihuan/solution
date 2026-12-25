这道题如果爆搜肯定过不去，于是我们考虑图论建模。

### 建边方式
* 首先我们把二维的点转成一维的点，网格中的每个非冰块格 $(i, j)$ 对应图中的一个节点，编号为 $(i-1) \times m+j$。
* 从这个点到四个相邻的点，如果无冰块，建一条边权为 2 的边。
* 只要两点之间并且移动方向对面是冰块，那么他们的最短距离就是 1，也就是建一条边权为 1 的边。
边建完之后，跑一遍最短路就行了。
### AC Code
```cpp
#include <bits/stdc++.h>
using namespace std;
#define int long long
#define PI pair<int,int>
#define PII pair<int,pair<int,int>>
struct st{
    int to,next,len;
}a[8000005];
int n,m,k,pre[1000005],s1,s2,e1,e2,d[1000005];
char s[1005][1005];
bool f[1000005];
void add(int u,int v,int len){
    k++;
    a[k].to=v;
    a[k].next=pre[u];
    a[k].len=len;
    pre[u]=k;
}
int fun(int i,int j){
    return (i-1)*m+j;
}//转一维
priority_queue<PI,vector<PI>,greater<PI>> q;
signed main(){
    memset(d,0x3f,sizeof d);
    memset(pre,-1,sizeof pre);
    cin>>n>>m;
    for(int i=1;i<=n;i++){
        for(int j=1;j<=m;j++){
            cin>>s[i][j];
        }
    }
    cin>>s1>>s2>>e1>>e2;
    if(s1==e1&&s2==e2){
        cout<<0;
        return 0;
    }
    for(int i=1;i<=n;i++){
        for(int j=1;j<=m;j++){
            if(s[i][j]=='#')continue;
            if(i>1){
                if(s[i-1][j]!='#'){
                    add(fun(i,j),fun(i-1,j),2);
                }
            }
            if(j>1){
                if(s[i][j-1]!='#'){
                    add(fun(i,j),fun(i,j-1),2);
                }
            }
            if(i<n){
                if(s[i+1][j]!='#'){
                    add(fun(i,j),fun(i+1,j),2);
                }
            }
            if(j<m){
                if(s[i][j+1]!='#'){
                    add(fun(i,j),fun(i,j+1),2);
                }
            }
        }
    }
    for(int i=1;i<=n;i++){
        for(int j=1;j<=m;j++){
            if(s[i][j]!='#')continue;
            if(i>1){
                if(s[i-1][j]!='#'){
                    for(int x=i-1;x>=1;x--){
                        if(s[x][j]=='.'){
                            add(fun(x,j),fun(i-1,j),1);
                        }else{
                            break;
                        }
                    }
                }
            }
            if(j>1){
                if(s[i][j-1]!='#'){
                    for(int y=j-1;y>=1;y--){
                        if(s[i][y]=='.'){
                            add(fun(i,y),fun(i,j-1),1);
                        }else{
                            break;
                        }
                    }
                }
            }
            if(i<n){
                if(s[i+1][j]!='#'){
                    for(int x=i+1;x<=n;x++){
                        if(s[x][j]=='.'){
                            add(fun(x,j),fun(i+1,j),1);
                        }else{
                            break;
                        }
                    }
                }
            }
            if(j<m){
                if(s[i][j+1]!='#'){
                    for(int y=j+1;y<=m;y++){
                        if(s[i][y]=='.'){
                            add(fun(i,y),fun(i,j+1),1);
                        }else{
                            break;
                        }
                    }
                }
            }
        }
    }
    q.push({0,fun(s1,s2)});
    d[fun(s1,s2)]=0;
    while(!q.empty()){
        PI h=q.top();
        q.pop();
        int dis=h.first,u=h.second;
        if(f[u])continue;
        f[u]=1;
        for(int i=pre[u];~i;i=a[i].next){
            int to=a[i].to,len=a[i].len;
            if(d[to]>d[u]+len){
                d[to]=d[u]+len;
                q.push({d[to],to});
            }
        }
    }//最短路
    if(d[fun(e1,e2)]==0x3f3f3f3f3f3f3f3f){
        cout<<-1;
    }else{
        cout<<d[fun(e1,e2)];
    }
    return 0;
}
```
