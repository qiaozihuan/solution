哦牛批这都能做。

## 切入

发现只要可以到达白格，就有无限可能，我们记 $W$ 为白格的个数，$f(i)$ 代表一个白格走到终点的期望次数，故走到白格后，走到终点的期望 $X$ 为：
$$X=\frac{1}{W} \sum_{i \in T}f(i)$$

其中 $T$ 为白格集合。

## 转化

考虑每一个白格的两种到达终点的方式。

第一种是直接走黑格，记 $a_{i}$ 代表 $i$ 只走黑格，走到终点的最小次数。

第二种是尝试走白格，记 $c_{i}$ 代表白格 $i$ 再走到一个白格的最小次数，如果 $i$ 周围有白格，则 $c_i=1$，否则可以走到黑格再走回 $i$，$c_i=2$。

故 $f(i)=\min(a_{i},c_{i}+X)$。

将这个带入原式：
$$X=\frac{1}{W}\sum_{i \in T}\min(a_i,c_i+X)$$

发现如果要求 $X$ 竟然要求 $X$。

## 再转化

上面那个无限递归该怎么办呢，尝试发现一些性质，发现这个最小值是一个分段函数：
$$\min(a_i,c_i+X)=\begin{cases}
a_i & a_i \leq c_i+X \\
c_i+X & a_i> c_i+X
\end{cases}$$

考虑移项：
$$\min(a_i,c_i+X)=\begin{cases}
a_i & a_i-c_i \leq X \\
c_i+X & a_i-c_i> X
\end{cases}$$

于是记 $t_i=a_i-c_i$，可以将所以的 $t_i$ 排序。

此时 $t$ 单调递增，于是可以找出一个分界点 $k$ 使得 $t_k\leq X$ 且 $t_{k+1}>X$，但是要注意不要越界，及分界点为最后一个元素。

考虑枚举 $k$，于是：

$$X=\frac{1}{W}(\sum_{i=1}^{k}a_i+\sum_{i=k+1}^{W}(c_i+X))$$

化简一下，得到：

$$XW=\sum_{i=1}^{k}a_i+\sum_{i=k+1}^{W}c_i+(W-k)X$$

$$kX=\sum_{i=1}^{k}a_i+\sum_{i=k+1}^{W}c_i$$

$$X=\frac{\sum_{i=1}^{k}a_i+\sum_{i=k+1}^{W}c_i}{k}$$

将这个式子回代，需满足 $t_k\leq X$ 且 $t_{k+1}>X$。

就可以求出 $X$ 了。

## 求答案

考虑从起点开始，有两种选择：

- 只走黑格。

- 走到最近的白格，再走到终点。

故，答案 $ans=\min(dis_1,dis_2+X)$，结束。

## 实现细节
注意计算过程中，可能出现在长整形范围外的数。

## 代码

```c++
#include<bits/stdc++.h>
using namespace std;
typedef long long ll;
typedef __int128 i128;
const int N=1e3+10;
const int M=1e6+10;
const ll inf=1e18+10;
ll a[N][N];//hei -> n,m  / bai -> hei -> n,m
int W;
ll n,m,b[N][N],c[N][N],f[N][N];
bool vis[N][N];
pair<ll,ll> t[M];
i128 pre[M],suf[M];
i128 anskX,ansk;
int d[4][2]={{1,0},{0,1},{0,-1},{-1,0}};//偏移量
void chkmn(ll &x,ll y){
    if(x>y)x=y;
}
void init(){
    anskX=inf;
    for(int i=1;i<=n;i++)for(int j=1;j<=m;j++){
        a[i][j]=inf;
        vis[i][j]=0;
        b[i][j]=0;
        c[i][j]=inf;
        f[i][j]=inf;
    }
}
void bfs_to_solve_a(){
    queue<pair<int,int>> q;
    q.push({n,m});
    a[n][m]=0;
    while(q.size()){
        auto u=q.front();q.pop();
        for(int i=0;i<4;i++){
            int nx=u.first+d[i][0],ny=u.second+d[i][1];
            if(nx<1||nx>n||ny<1||ny>m||b[nx][ny])continue;
            chkmn(a[nx][ny],a[u.first][u.second]+1);
            if(vis[nx][ny]==0)q.push({nx,ny});
            vis[nx][ny]=1;
        }
    }
    for(int i=1;i<=n;i++){
        for(int j=1;j<=m;j++){
            if(b[i][j]){
                for(int k=0;k<4;k++){
                    int nx=i+d[k][0],ny=j+d[k][1];
                    if(nx<1||nx>n||ny<1||ny>m||b[nx][ny])continue;
                    chkmn(a[i][j],a[nx][ny]+1);
                }
            }
        }
    }

}
void solve_c(){
    for(int i=1;i<=n;i++){
        for(int j=1;j<=m;j++){
            if(b[i][j]){
                c[i][j]=2;
                for(int k=0;k<4;k++){
                    int nx=i+d[k][0],ny=j+d[k][1];
                    if(nx<1||nx>n||ny<1||ny>m||(!b[nx][ny]))continue;
                    c[i][j]=1;break;
                }                
            }
        }
    }
}
void solve_t(){
    int tot=0;
    for(int i=1;i<=n;i++){
        for(int j=1;j<=m;j++){
            if(b[i][j]){
                t[++tot]={a[i][j]-c[i][j],c[i][j]};
            }
        }
    }
    sort(t+1,t+W+1);
    t[W+1]={inf,0};
    pre[0]=0;
    suf[W+1]=0;
    for(int i=1;i<=W;i++){
        pre[i]=pre[i-1]+t[i].first+t[i].second;
    }
    for(int i=W;i>=1;i--){
        suf[i]=suf[i+1]+t[i].second;
    }
    for(int k=1;k<=W;k++){
        i128 kX=pre[k]+suf[k+1];
        if((i128)k*t[k].first<=kX&&
           (i128)kX<=(i128)k*t[k+1].first){
            ansk=k;
            anskX=kX;
            return;
        }
    }
}
inline int read(){
    int xx=0,f=1;char ch=getchar();
    for(;!isdigit(ch);ch=getchar())if(ch=='-')f=-1;
    for(;isdigit(ch);ch=getchar())xx=xx*10+ch-'0';
    return xx*f;
}
inline void write(i128 x){
    if(x<0)putchar('-'),x=-x;
    if(x>9)write(x/10);
    putchar(x%10+'0');
    return;
}

void solve_f(){
    queue<pair<int,int>> q;
    for(int i=1;i<=n;i++){
        for(int j=1;j<=m;j++){
            if(b[i][j]){
                q.push({i,j});
                f[i][j]=0;
            }
            vis[i][j]=0;
        }
    }
    while(q.size()){
        auto u=q.front();
        q.pop();
        for(int i=0;i<4;i++){
            int nx=u.first+d[i][0],ny=u.second+d[i][1];
            if(nx<1||nx>n||ny<1||ny>m||b[nx][ny])continue;
            chkmn(f[nx][ny],f[u.first][u.second]+1);
            if(vis[nx][ny]==0)q.push({nx,ny});
            vis[nx][ny]=1;
        }
    }
}
void work(){
    n=read();m=read();
    W=0;
    init();
    for(int i=1;i<=n;i++){
        for(int j=1;j<=m;j++){
            char c;
            cin>>c;
            if(c=='C')b[i][j]=0;
            else b[i][j]=1;
            W+=b[i][j];
        }
    }
    bfs_to_solve_a();
    solve_c();
    solve_t();
    solve_f();
    if((i128)f[1][1]*ansk+(i128)anskX<=(i128)ansk*a[1][1]){
        ll d=__gcd((i128)anskX+(i128)f[1][1]*ansk,(i128)ansk);
        write(((i128)anskX+(i128)ansk*f[1][1])/d);
        cout<<"/";
        write(ansk/d);
        cout<<"\n";
    }
    else{
        cout<<a[1][1]<<'/'<<1<<"\n";
    }
}
signed main(){
    int tcase=read();
    while(tcase--)work();
}
```
