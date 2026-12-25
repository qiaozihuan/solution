## 思路
考虑洞的性质，发现在八联通状态下联通的洞可以看作一个整体，因为走的路线不能通过联通的洞区分。

发现如果洞在边界，则由于路线只能向下或向右，那么因为边界有洞挡着，所以一些地方是无法到达的，所以我们可以把无法到达的地方当成洞。

1. 左边：

```
. .
# .
. .
```
该洞的下边都不能到达

2. 右边：

```
. .
. #
. .
```
该洞的上边可以到达，但到达后无法到达终点，所以我们当作这里无法到达。

3. 上边

```
. # .
. . .
```
该洞的右边无法到达。

4. 下边

```
. . .
. # .
```

该洞的左边边可以到达，但到达后无法到达终点，所以我们当作这里无法到达。

把联通的洞合并起来后，我们考虑计数，因为除了边界的洞其他洞都可以走上边和下边，所以每个不在边界的洞的贡献都为 $1$，然后考虑交叉路径的情况，发现只要都贴着边走，一定不会相交，直接计数即可。

## code
```cpp
int n,m,vis[N][N],tx,ty,ans;
int dx[8]={1,1,1,-1,-1,-1,0,0};
int dy[8]={1,-1,0,1,-1,0,1,-1};
char a[N][N];
struct node{int x,y;};
queue<node> q;
void solve(int i,int j){
    if(!vis[i+tx][j+ty]){
        vis[i+tx][j+ty]=1;
        q.push({i+tx,j+ty});
        a[i+tx][j+ty]='#';
    }
}
bool bfs(int x,int y){
    q.push({x,y});
    bool fl=1;
    a[x][y]='.';
    while(!q.empty()){
        tx=q.front().x,ty=q.front().y;q.pop();
        if(tx==n||ty==m||tx==1||ty==1) fl=0;
        rep(i,0,7){
            int qx=tx+dx[i],qy=ty+dy[i];
            if(qx>0&&qy>0&&qx<=n&&qy<=m&&a[qx][qy]=='#'){
                a[qx][qy]='.';
                q.push({qx,qy});
            }
        }
    }
    return fl;
}
signed main(){
    read(n,m);
    rep(i,1,n)rep(j,1,m){
        read(a[i][j]);
        if(a[i][j]=='#'){
            q.push({i,j});
            vis[i][j]=1;
        }
    }
    while(!q.empty()){
        tx=q.front().x,ty=q.front().y;q.pop();
        if(tx==1&&ty<m) solve(0,1);
        if(tx==n&&ty>1) solve(0,-1);
        if(tx<n&&ty==1) solve(1,0);
        if(tx>1&&ty==m) solve(-1,0);
        if(a[tx+1][ty-1]=='#') solve(0,-1),solve(1,0);
        if(a[tx-1][ty+1]=='#') solve(-1,0),solve(0,1);
    }
    while(q.size()) q.pop();
    if(a[1][1]=='#'||a[n][m]=='#') return cout<<0,0;
    rep(i,1,n)rep(j,1,m)if(a[i][j]=='#'&&bfs(i,j)) ans++;
    cout<<ans+1;
    return 0;
}
```
