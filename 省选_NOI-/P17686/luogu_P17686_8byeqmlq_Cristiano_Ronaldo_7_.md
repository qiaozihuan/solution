首先要求最小值最大，不难想到二分答案。

$\text{check}$ 中只用 $\text{bfs}$ 判断是否存在所有路径上的点到达最近的狐狸的距离大于等于 $mid$ 的路径即可。

难点在于怎么求出每个点到最近的狐狸的**欧几里得距离**。

一种错误的做法是用 $\text{bfs}$，~~也许是我的做法不够优~~，反正要么错了，要么就 T 飞了。

那么我们只能将**欧几里得距离**的式子转化。

记 $d_{i,j}$ 表示点 $(i,j)$ 到最近的狐狸的距离，是狐狸就初始化为 $0$，否则初始化为 $inf$。 

观察式子，因为最后的结果要平方，因此就不考虑根号：
$$
(x-a)^2+(y-b)^2
$$
可以发现把式子拆开了计算，先考虑计算 $(y-b)^2$ 的贡献。

我们一行一行的计算，对于一行中，可以得到转移为
$$
d_{i,j}=\min_{1\le k\le m} d_{i,k}+(k-j)^2 
$$
显然这样转移是 $\mathcal{O}(nm^2)$，显然没法通过此题。

因此我们要优化这个 DP 式子。

可以先把括号拆开，就能将转移看成一个二次函数，还都是下凸的。

我们拿出两个点 $x,y$，且 $x<y$。那么对某个点 $s$ 的贡献分别为：
$$
(s-x)^2+d_{i,x}
$$
$$
(s-y)^2+d_{i,y}
$$
我们求这两个函数的交点，即
$$
(s-x)^2+d_{i,x}=(s-y)^2+d_{i,y}
$$
移向得到：
$$
s=\frac{d_{i,x}+x-d_{i,y}-y}{2(x-y)}
$$
因为 $x<y$，所以 $x$ 的对称轴会靠左一些，因此越往右会越不优，我们到点 $s$ 之后就不用 $x$ 转移了，然后只用从左扫一遍即可。

只用给每一行做一次，每一列做一次就能计算好贡献了。

详细的细节就参考代码了。

:::success[cpp]
```
#include<bits/stdc++.h>
using namespace std;
using ll=long long;
using pii=pair<int,int>;
const int N=1510,inf=1e9;
int n,m,sx,sy,tx,ty;
int a[N][N],d[N][N],tmp[N],f[N],v[N];
double z[N];
int dx[4]={1,-1,0,0};
int dy[4]={0,0,1,-1};
bool vis[N][N];
queue<pii> q;
void js(int a[],int n){
    int k=0;
    v[0]=0;
    z[0]=-1e18;
    z[1]=1e18;
    for(int i=1;i<n;i++){
        double s;
        while(1){
            s=((double)(a[i]+i*i)-(a[v[k]]+v[k]*v[k]))/(2.0*(i-v[k]));
            if(s>z[k]) break;
            k--;
        }
        k++;
        v[k]=i;
        z[k]=s;
        z[k+1]=1e18;
    }
    k=0;
    for(int i=0;i<n;i++){
        while(z[k+1]<i) k++;
        f[i]=(i-v[k])*(i-v[k])+a[v[k]];
    }
    for(int i=0;i<n;i++) a[i]=f[i];
}
int main(){
    ios::sync_with_stdio(0),cin.tie(0),cout.tie(0);
    cin>>n>>m>>sx>>sy>>tx>>ty;
    memset(a,0x3f,sizeof a);
    int num; cin>>num;
    while(num--){
        int x,y;
        cin>>x>>y;
        a[x][y]=0;
    }
    for(int i=1;i<=n;i++){
        for(int j=1;j<=m;j++) tmp[j-1]=a[i][j];
        js(tmp,m);
        for(int j=1;j<=m;j++) a[i][j]=tmp[j-1];
    }
    for(int j=1;j<=m;j++){
        for(int i=1;i<=n;i++) tmp[i-1]=a[i][j];
        js(tmp,n);
        for(int i=1;i<=n;i++) d[i][j]=tmp[i-1];
    }
    auto check=[&](int k){
        memset(vis,0,sizeof vis);
        while(!q.empty()) q.pop();
        if(d[sx][sy]<k) return false;
        q.push({sx,sy});
        vis[sx][sy]=1;
        while(!q.empty()){
            pii z=q.front(); q.pop();
            int x=z.first,y=z.second;
            if(x==tx&&y==ty) return true;
            for(int i=0;i<4;i++){
                int nx=x+dx[i],ny=y+dy[i];
                if(nx<1||ny<1||nx>n||ny>m) continue;
                if(vis[nx][ny]||d[nx][ny]<k) continue;
                vis[nx][ny]=1;
                q.push({nx,ny});
            }
        }
        return false;
    };
    int l=0,r=n*n+m*m,res=0;
    while(l<=r){
        int mid=(l+r)>>1;
        if(check(mid)) res=mid,l=mid+1;
        else r=mid-1;
    }
    cout<<res<<"\n";
    return 0;
}
```
:::
