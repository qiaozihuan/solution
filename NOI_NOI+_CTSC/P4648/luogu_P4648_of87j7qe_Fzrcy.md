按 $B$ 的大小分类讨论：

- $B=1$ 时：直接排序，双指针计算即可。
- $B=2$ 时：因为曼哈顿距离不好统计，考虑将曼哈顿距离转为切雪比夫距离，则点 $x$ 可达的位置在一个以 $x$ 为中心、边长为 $2D$ 且平行于坐标轴的正方形。问题变为矩阵求和，差分计算即可，具体的可以看代码。
- $B=3$ 时：将 $y,z$ 维转为切雪比夫距离，由于值域很小，可以对每个点 $s$ 暴力枚举 $x$ 维的值 $i$ ，统计 $x=i$ 且和点 $s$ 的距离小于 $D$ 的点数，因为值域很小，可以对 $x=i$ 的平面二维前缀和预处理。

```cpp
// qwq
#include <bits/stdc++.h>
#define rep(I,A,B) for(int I=(A);I<=(B);I++)
using namespace std;
typedef long long ll;
constexpr int N=5e5+6;
namespace Task1{
    int n,D,a[N],m;
    ll ans;
    int Main(){
        cin>>n>>D>>m;
        rep(i,1,n)cin>>a[i];
        sort(a+1,a+n+1);
        for(int i=1,j=1;i<=n;i++){
            while(a[i]-a[j]>D)j++;
            ans+=i-j;
        }
        cout<<ans;
        return 0;
    }
}
namespace Task2{
    struct SegTree{
        int s[N<<2];
        void ins(int k,int l,int r,int x){
            s[k]++;if(l==r)return;int mid=l+r>>1;
            if(x<=mid)ins(k<<1,l,mid,x);
            else ins(k<<1|1,mid+1,r,x);
        }
        int Q(int k,int l,int r,int x,int y){
            if(x>r||y<l)return 0;
            if(l>=x&&r<=y)return s[k];int mid=l+r>>1,e=0;
            if(x<=mid)e=Q(k<<1,l,mid,x,y);
            if(y>mid)e+=Q(k<<1|1,mid+1,r,x,y);
            return e;
        }
    }tr;
    struct node{int x,y;}a[N];
    int n,m,D,ans[N],c[N];
    vector<int>id[N],Id[N];
    int Main(){
        cin>>n>>D>>m;
        for(int i=1,x,y;i<=n;i++){
            cin>>x>>y,a[i]={x+y,x-y};
            int l=a[i].x-D-1,r=a[i].x+D;
            if(l>0)id[l].push_back(i);
            r=min(r,2*m),id[r].push_back(i);
            Id[a[i].x].push_back(i);
        }
        for(int i=1;i<=2*m;i++){
            for(auto j:Id[i])tr.ins(1,-m,m,a[j].y);
            for(auto j:id[i])
                ans[j]=tr.Q(1,-m,m,a[j].y-D,a[j].y+D)-ans[j];
        }
        ll res=0;
        for(int i=1;i<=n;i++)res+=ans[i]-1;
        cout<<res/2;
        return 0;
    }
}
namespace Task3{
    struct node{int x,y,z;}A[N];
    int a[77][155][155];
    int n,m,D;
    int calc(int g,int x,int y,int r){
        if(r<0)return 0; int X=x+r,Y=y+r;x-=r,y-=r;y+=m,Y+=m;
        x=max(x,1),y=max(y,1),X=min(X,2*m),Y=min(Y,2*m);
        if(X<x||Y<y)return 0;
        return a[g][X][Y]+a[g][x-1][y-1]-a[g][x-1][Y]-a[g][X][y-1];
    }
    int Main(){
        cin>>n>>D>>m;
        for(int i=1,x,y,z;i<=n;i++)cin>>x>>y>>z,A[i]={x,y+z,y-z},a[x][y+z][y-z+m]++;
        for(int i=1;i<=m;i++) for(int j=1;j<=2*m;j++) for(int k=1;k<=2*m;k++)
            a[i][j][k]+=a[i][j][k-1]+a[i][j-1][k]-a[i][j-1][k-1];
        ll ans=0;
        for(int i=1;i<=n;i++)for(int j=1;j<=m;j++)
            ans+=calc(j,A[i].y,A[i].z,D-abs(j-A[i].x));
        ans-=n;ans/=2;
        cout<<ans;
        return 0;
    }
}
int main(){
    int B;
    cin>>B;
    if(B==1)Task1::Main();
    if(B==2)Task2::Main();
    if(B==3)Task3::Main();
    return 0;
}
```
