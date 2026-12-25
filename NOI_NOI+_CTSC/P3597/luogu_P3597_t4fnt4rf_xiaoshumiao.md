有一个性质，就是把邻接矩阵乘 $p$ 次就相当于在图上走了 $p-1$ 条边。可以通过矩阵乘法的公式来推算。

对于这道题，因为边权只有 $3$，可以把每个点拆成三个点去建边，这样边权都是 $1$ 了。可以直接用上面的公式去算。

但 $k$ 到了 $10^{18}$ 数量级，因此考虑倍增。每次倍增一下就检查当前所有路径是否有 $k$ 条来计算答案。

具体实现见代码。
```cpp
#include<bits/stdc++.h>
using namespace std;
const int N=150;
struct Matrix {
    int n,m; unsigned long long a[N][N];
    Matrix() { memset(a,0,sizeof(a)); }
}a[70];
Matrix operator *(Matrix a,Matrix b) {
    Matrix c; c.n=a.n,c.m=b.m;
    for(int i=0;i<=a.n;i++) for(int j=0;j<=b.m;j++) for(int k=0;k<=a.m;k++) c.a[i][j]+=a.a[i][k]*b.a[k][j];
    return c;
}
int main() {
    ios::sync_with_stdio(false),cin.tie(nullptr);
    int n,m; long long k; cin>>n>>m>>k,a[0].n=a[0].m=3*n,a[0].a[0][0]=1;
    for(int i=1;i<=n;i++) a[0].a[i][0]=a[0].a[i][i+n]=a[0].a[i+n][i+(n<<1)]=1;//拆点
    int u,v,w;
    while(m--) cin>>u>>v>>w,a[0].a[u+n*(w-1)][v]++;
    int p=0;
    //倍增
    for(int i=1;i<=64;i++) {
        a[i]=a[i-1]*a[i-1]; unsigned long long sum=0;
        for(int j=1;j<=n;j++) sum+=a[i].a[j][0]-1;
        if(sum>=k) { p=i; break; }
    }
    if(!p) return cout<<"-1",0;
    long long ans=0; Matrix q; q.n=q.m=3*n;
    for(int i=0;i<=q.n;i++) q.a[i][i]=1;
    for(int i=p-1;i>=0;i--) {
        Matrix t=q*a[i]; unsigned long long sum=0;
        for(int j=1;j<=n;j++) sum+=t.a[j][0]-1;
        if(sum<k) q=t,ans|=(1ll<<i);
    }
    cout<<ans;
    return 0;
}
```
