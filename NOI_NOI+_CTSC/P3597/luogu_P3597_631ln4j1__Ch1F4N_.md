调了一个半小时，原来是快读寄了。

考虑拆点，每个点拆成 $(u_1,u_2,u_3)$ 然后连边 $(u_2,u_1),(u_3,u_2)$ 就可以处理 $1,2,3$ 的边权，然后写出图对应的矩阵，做 $k$ 次乘法得到走 $k$ 步的方案数，然后建出超级汇点 $0$，对于每个不是拆出来的点 $u$ 连边 $(u,0)$，然后连边 $(0,0)$ 就可以在 $0$ 处计算走不大于 $p$ 步的方案数，然后预处理矩阵从大往小倍增求出最大的 $d$ 使得做不大于 $d$ 步的方案数小于 $k$ 即可。

时间复杂度 $O((n \max(c))^3 \log P)$。

这里 $P$ 是最长路，最长路不存在的话至多为 $k$。也就是其实是 $O(nw)^3 \log \max(m,k))$。

```cpp
#include<bits/stdc++.h>
using namespace std;
#define int long long
const __int128 inf = 1e18+114;
const int maxn = 200;
//µã i -> 3*i 3*i-1 3*i-2
int n,m,k;
struct Matrix{
    int n,m;
    __int128 a[maxn][maxn];
    Matrix(int N=0,int M=0,int C=0){
        n=N,m=M;
        for(int i=0;i<=n;i++)
            for(int j=0;j<=m;j++) a[i][j]=C;
    }
    Matrix operator*(const Matrix &x)const{
        Matrix res=Matrix(n,x.m,0);
        for(int i=0;i<=n;i++)
            for(int k=0;k<=m;k++)
                for(int j=0;j<=x.m;j++){
                    res.a[i][j]=min(res.a[i][j]+a[i][k]*x.a[k][j],inf);
                }
        return res;
    }
}e;
Matrix _pow[maxn];
int P[maxn];
signed main(){
    cin>>n>>m>>k;
    Matrix c=Matrix(3*n,3*n,0);
    e=Matrix(3*n,3*n,0);
    for(int i=0;i<=3*n;i++) e.a[i][i]=1;
    c.a[0][0]=1;
    for(int i=1;i<=n;i++) c.a[3*i][0]=1,c.a[3*i-2][3*i-1]=1,c.a[3*i-1][3*i]=1;
    for(int i=1;i<=m;i++){
        int u,v,w;
        cin>>u>>v>>w;
        if(w==1) c.a[3*u][3*v]++;
        else if(w==2) c.a[3*u][3*v-1]++;
        else if(w==3) c.a[3*u][3*v-2]++;
    }
    _pow[0]=c;
    P[0]=1;
    for(int i=1;i<=65;i++) _pow[i]=_pow[i-1]*_pow[i-1],P[i]=P[i-1]*2;
    Matrix x=Matrix(0,3*n,0);
    for(int i=1;i<=n;i++) x.a[0][3*i]=1;
    Matrix lwx=x*_pow[65];
    if(lwx.a[0][0]-n<k){
        cout<<-1<<"\n";
        return 0;
    }
    int ans=0;
    for(int i=65;i>=0;i--){
        Matrix New=x*_pow[i];
        if(New.a[0][0]-n<k){
            x=x*_pow[i],ans=ans+P[i];
        }
    }
    cout<<ans<<"\n";
    return 0;
}

```
