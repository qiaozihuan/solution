考虑把所有点按照除以 $k$ 下取整的值分类。

然后所有边一定是类别为 $x$ 的点连向类别为 $x+1$ 的点，也就是一张分层图。

然后每一层的边数只有 $k$，所以考虑将相邻两层之间的转移矩阵维护出来，那么从点 $u$ 到点 $v$ 的路径就是一个长度为 $k$ 的向量与两点所在层间的转移矩阵乘起来，这里的乘是 $c_{i,j} = \min(a_{i,k} + b_{k,j})$。

由于是静态的，所以考虑线段树先 $O(n k^3)$ 预处理出每一层的矩阵，然后查询时将 $O(\log n)$ 个矩阵与向量依次乘到一起，复杂度是 $O(q \log n k^2)$ 的。

至此本题得到解决。

```cpp
#include<bits/stdc++.h>
#define int long long
using namespace std;
const int inf = 1e13+114;
const int maxn = 1e5+114;
struct Matrix{
    int a[5][5];
    int n,m;
    Matrix(int N=0,int M=0,int C=0){
        n=N,m=M;
        for(int i=0;i<=n;i++)
            for(int j=0;j<=m;j++) a[i][j]=C;
    }
    Matrix operator*(const Matrix &x){
        Matrix res=Matrix(n,x.m,inf);
        for(int i=0;i<=n;i++)
            for(int k=0;k<=m;k++)
                for(int j=0;j<=x.m;j++) res.a[i][j]=min(res.a[i][j],a[i][k]+x.a[k][j]);
        return res;
    }
}e;
vector<int> edge[maxn];
Matrix a[maxn];
int n,k,m,q;
Matrix tr[maxn<<2];
void pushup(int cur){
    tr[cur]=tr[cur<<1]*tr[cur<<1|1];
}
void build(int cur,int lt,int rt){
    if(lt==rt){
        tr[cur]=a[lt];
        return ;
    }
    int mid=(lt+rt)>>1;
    build(cur<<1,lt,mid);
    build(cur<<1|1,mid+1,rt);
    pushup(cur);
    return ;
}
vector<Matrix> nxt;
void ask(int cur,int lt,int rt,int l,int r){
    if(rt<l||r<lt) return ;
    if(l<=lt&&rt<=r){
        nxt.push_back(tr[cur]);
        return ;
    }
    int mid=(lt+rt)>>1;
    ask(cur<<1,lt,mid,l,r);
    ask(cur<<1|1,mid+1,rt,l,r);
    return ;
}
signed main(){
    ios::sync_with_stdio(0);
    cin.tie(0);
    cout.tie(0);
    cin>>k>>n>>m>>q;
    e=Matrix(k-1,k-1,inf);
    for(int i=0;i<=k-1;i++)
        for(int j=0;j<=k-1;j++) e.a[i][j]=0;
    for(int i=1;i<=(n/k)+1;i++) a[i]=Matrix(k-1,k-1,inf);
    for(int i=1;i<=m;i++){
        int u,v,t;
        cin>>u>>v>>t;
        a[(u/k)+1].a[u%k][v%k]=min(a[(u/k)+1].a[u%k][v%k],t);
    }
    build(1,1,(n/k)+1);
    while(q--){
        int u,v;
        cin>>u>>v;
        if((u/k)>=(v/k)) cout<<"-1\n";
        else{
            Matrix now=Matrix(0,k-1,inf);
            now.a[0][u%k]=0;
            nxt.clear();
            ask(1,1,(n/k)+1,(u/k)+1,(v/k));
            for(Matrix x:nxt) now=now*x;
            cout<<(now.a[0][v%k]>=inf?-1:now.a[0][v%k])<<'\n';
        }
    }
    return 0;
}
```
