模拟赛场上过了，纪念一下。

一种可以从 $x_0$ 先向左，回到 $x_0$ 再向右，也可以反过来走。所以我们只用 $f_{0/1,0/1}$ 维护从 $x_0$ 向左或向右，返回 $x_0$ 或不返回的最小开销。然后拼一下即可。每一种 $f$ 的求解本质相同。

对于一个 $t$，答案具有凸性，且是单谷函数，无论是打表还是推式子都不难证明。且 $t$ 越大，这个人越不会走远，故谷底横坐标会更接近 $x_0$。

将询问离线，并按 $t$ 从小到大依次考虑。这样每个询问的答案的取值点会越来越接近 $x_0$。

对于走到一个 $x$ 的代价，前面是一段平方和，后面的答案是一个定值，还要加上走到 $x$ 的代价。从远到近考虑，直接维护这个分段函数，一定是 $ax^2+bx+c$ 的形式，其中 $x$ 有一个取值范围。由于凸性，我们只用看下一段分段函数的极值是否能变小，能变小就向走向下一段即可。

复杂度 $O(n\log n)$ 瓶颈在于排序。

```cpp
#include<bits/stdc++.h>
#define int long long
#define Int __int128
using namespace std;
const int N=3e5+5,M=6e5+5;
int n,m,x0,d,a[N];
int n1,n2,b[N],c[N],val[N];
Int ans[M][2][2],sx2[N],sx1[N],sum[N],tot[N];
struct ques{int x,id;}q[M];
int nl(int x){
    if(x>=x0)return x0+(x-x0)/d*d;
    else return x0-(x0-x+d-1)/d*d;
}int nr(int x){
    if(x<=x0)return x0-(x0-x)/d*d;
    else return x0+(x-x0+d-1)/d*d;
}Int f(Int a,Int b,Int c,Int l,Int r){
    if(a==0)return min(a*l*l+b*l+c,a*r*r+b*r+c);
    if(1.0*l<=-1.0*b/a/2&&-1.0*b/a/2<=1.0*r){
        Int x1=floor(-1.0*b/a/2),x2=ceil(-1.0*b/a/2);
        return min(a*x1*x1+b*x1+c,a*x2*x2+b*x2+c);
    }return min(a*l*l+b*l+c,a*r*r+b*r+c);
}signed main(){
    ios::sync_with_stdio(0);
    cin.tie(0),cout.tie(0);
    cin>>n;
    for(int i=1;i<=n;++i)
        cin>>a[i];
    cin>>x0>>d>>m;
    sort(a+1,a+n+1);
    for(int i=1;i<=n;++i){
        if(a[i]<x0)b[++n1]=nl(a[i]);
        if(a[i]>x0)c[++n2]=nr(a[i]);
    }b[++n1]=x0,c[++n2]=x0;
    sort(b+1,b+n1+1);n1=unique(b+1,b+n1+1)-b-1;
    sort(c+1,c+n2+1);n2=unique(c+1,c+n2+1)-c-1;
    for(int i=1;i<=m;++i)
        cin>>q[i].x,q[i].id=i;
    for(int i=1;i<=n;++i)
        val[i]=min((a[i]-nl(a[i]))*(a[i]-nl(a[i])),
        (a[i]-nr(a[i]))*(a[i]-nr(a[i])));
    sort(q+1,q+m+1,[](ques x,ques y){return x.x<y.x;});
    for(int i=1;i<=n;++i)
        if(a[i]<=x0)sum[0]+=val[i];
    for(int i=1,j=1;i<=n1;++i){
        sx2[i]=sx2[i-1],sx1[i]=sx1[i-1],sum[i]=sum[i-1];
        while(j<=n&&a[j]<b[i])
            sx2[i]+=(x0-a[j])*(x0-a[j]),sx1[i]+=x0-a[j],sum[i]-=val[j],++j;
        tot[i]=j-1;
    }for(int i=1,j=1,k=1;i<=m;++i){
        while(j<n1){
            if(f(tot[j]*d*d,q[i].x-2*d*sx1[j],sx2[j]+sum[j],
                (x0-b[j])/d,(j==1?1000000000:(x0-b[j-1])/d-1))>=
               f(tot[j+1]*d*d,q[i].x-2*d*sx1[j+1],sx2[j+1]+sum[j+1],
                (x0-b[j+1])/d,(x0-b[j])/d-1))++j;
            else break;
        }while(k<n1){
            if(f(tot[k]*d*d,q[i].x*2-2*d*sx1[k],sx2[k]+sum[k],
                (x0-b[k])/d,(k==1?1000000000:(x0-b[k-1])/d-1))>=
               f(tot[k+1]*d*d,q[i].x*2-2*d*sx1[k+1],sx2[k+1]+sum[k+1],
                (x0-b[k+1])/d,(x0-b[k])/d-1))++k;
            else break;
        }ans[q[i].id][0][0]=f(tot[j]*d*d,q[i].x-2*d*sx1[j],sx2[j]+sum[j],
            (x0-b[j])/d,(j==1?1000000000:(x0-b[j-1])/d-1));
        ans[q[i].id][0][1]=f(tot[k]*d*d,2*q[i].x-2*d*sx1[k],sx2[k]+sum[k],
            (x0-b[k])/d,(k==1?1000000000:(x0-b[k-1])/d-1));
    }memset(sx2,0,sizeof(sx2)),memset(sx1,0,sizeof(sx1));
    memset(sum,0,sizeof(sum)),memset(tot,0,sizeof(tot));
    for(int i=1;i<=n;++i)
        if(a[i]>=x0)sum[n2+1]+=val[i];
    for(int i=n2,j=n;i>=1;--i){
        sx2[i]=sx2[i+1],sx1[i]=sx1[i+1],sum[i]=sum[i+1];
        while(j>=1&&a[j]>c[i])
            sx2[i]+=(a[j]-x0)*(a[j]-x0),sx1[i]+=a[j]-x0,sum[i]-=val[j],--j;
        tot[i]=n-j;
    }for(int i=1,j=n2,k=n2;i<=m;++i){
        while(j>1){
            if(f(tot[j]*d*d,q[i].x-2*d*sx1[j],sx2[j]+sum[j],
                (c[j]-x0)/d,(j==n2?1000000000:(c[j+1]-x0)/d-1))>=
               f(tot[j-1]*d*d,q[i].x-2*d*sx1[j-1],sx2[j-1]+sum[j-1],
                (c[j-1]-x0)/d,(c[j]-x0)/d-1))--j;
            else break;
        }while(k>1){
            if(f(tot[k]*d*d,q[i].x*2-2*d*sx1[k],sx2[k]+sum[k],
                (c[k]-x0)/d,(k==n2?1000000000:(c[k+1]-x0)/d-1))>=
               f(tot[k-1]*d*d,q[i].x*2-2*d*sx1[k-1],sx2[k-1]+sum[k-1],
                (c[k-1]-x0)/d,(c[k]-x0)/d-1))--k;
            else break;
        }ans[q[i].id][1][0]=f(tot[j]*d*d,q[i].x-2*d*sx1[j],sx2[j]+sum[j],
            (c[j]-x0)/d,(j==n2?1000000000:(c[j+1]-x0)/d-1));
        ans[q[i].id][1][1]=f(tot[k]*d*d,2*q[i].x-2*d*sx1[k],sx2[k]+sum[k],
            (c[k]-x0)/d,(k==n2?1000000000:(c[k+1]-x0)/d-1));
    }for(int i=1;i<=m;++i)
        cout<<(int)min(ans[i][0][1]+ans[i][1][0],ans[i][0][0]+ans[i][1][1])<<'\n';
    return 0;
}
```
