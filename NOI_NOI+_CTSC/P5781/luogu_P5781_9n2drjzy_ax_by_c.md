讲一个不需要 stl 的 $O(nm)$ 做法。

对于每行找出内部严格小于两侧的 $(l,r)$，直接上单调栈即可 $O(nm)$ 找出，列同理。

视作二维平面上的边，则要求二维网格数。枚举左上角横边竖边判断，但枚举量是错的。

由于是单调栈求出的，容易定向使得每个点的出边数 $\le 4$，分讨不同为入边的红色位置：

![](https://cdn.luogu.com.cn/upload/image_hosting/k0tq1cw0.webp)

枚举绿色位置易知时间复杂度 $O(nm)$，再对于每条边维护右方和下方连续同形边即可判断。

全程只需要用到数组，稍微快一点？好吧还是很慢，不管了。

```cpp
#include<bits/stdc++.h>
#define rep(i,l,r) for(int qwp=(r),i=(l);i<=qwp;i++)
#define per(i,r,l) for(int qwp=(l),i=(r);i>=qwp;i--)
using namespace std;
constexpr int N=2505;
int n,m,a[N][N],stk[N],top,xl[N][N],xr[N][N],yl[N][N],yr[N][N],wxl[N][N],wxr[N][N],wyl[N][N],wyr[N][N];
inline int gx(int y,int l,int r){if(xr[l][y]==r)return wxr[l][y];if(xl[r][y]==l)return wxl[r][y];return 0;}
inline int gy(int x,int l,int r){if(yr[x][l]==r)return wyr[x][l];if(yl[x][r]==l)return wyl[x][r];return 0;}
inline bool check(int xl,int xr,int yl,int yr){return 1<xl&&xr&&xr<n&&1<yl&&yr&&yr<m&&gx(yl,xl,xr)>=yr&&gy(xl,yl,yr)>=xr;}
int main(){
    // [[maybe_unused]]auto bot1=freopen("rectangles.in","r",stdin);
    // [[maybe_unused]]auto bot2=freopen("rectangles.out","w",stdout);
    cin.tie(0)->sync_with_stdio(0);
    cin>>n>>m;rep(i,1,n)rep(j,1,m)cin>>a[i][j];
    rep(i,1,n){
        top=0;rep(j,1,m){
            while(top&&a[i][stk[top]]<a[i][j])top--;
            int l=top?stk[top]+1:1,r=j-1;if((!top||a[i][stk[top]]>a[i][j])&&l<=r)yl[i][r]=l;
            stk[++top]=j;
        }
        top=0;per(j,m,1){
            while(top&&a[i][stk[top]]<a[i][j])top--;
            int l=j+1,r=top?stk[top]-1:m;if((!top||a[i][stk[top]]>=a[i][j])&&l<=r)yr[i][l]=r;
            stk[++top]=j;
        }
    }
    rep(j,1,m){
        top=0;rep(i,1,n){
            while(top&&a[stk[top]][j]<a[i][j])top--;
            int l=top?stk[top]+1:1,r=i-1;if((!top||a[stk[top]][j]>a[i][j])&&l<=r)xl[r][j]=l;
            stk[++top]=i;
        }
        top=0;per(i,n,1){
            while(top&&a[stk[top]][j]<a[i][j])top--;
            int l=i+1,r=top?stk[top]-1:n;if((!top||a[stk[top]][j]>=a[i][j])&&l<=r)xr[l][j]=r;
            stk[++top]=i;
        }
    }
    per(j,m,1)rep(i,1,n){
        if(xl[i][j]){wxl[i][j]=gx(j+1,xl[i][j],i);if(!wxl[i][j])wxl[i][j]=j;}
        if(xr[i][j]){wxr[i][j]=gx(j+1,i,xr[i][j]);if(!wxr[i][j])wxr[i][j]=j;}
    }
    per(i,n,1)rep(j,1,m){
        if(yl[i][j]){wyl[i][j]=gy(i+1,yl[i][j],j);if(!wyl[i][j])wyl[i][j]=i;}
        if(yr[i][j]){wyr[i][j]=gy(i+1,j,yr[i][j]);if(!wyr[i][j])wyr[i][j]=i;}
    }
    int ans=0;rep(x,1,n)rep(y,1,m){
        ans+=check(x,xr[x][y],y,yr[x][y])+check(xl[x][y],x,y,yr[xl[x][y]][y])+check(x,xr[x][yl[x][y]],yl[x][y],y);
        if(xl[x][yl[xl[x][y]][y]]==xl[x][y])ans+=check(xl[x][y],x,yl[xl[x][y]][y],y);if(xl[xr[x][y]][yl[x][y]]==x)ans+=check(x,xr[x][y],yl[x][y],y);
    }cout<<ans<<'\n';
    return 0;
}
/*
ulimit -s 1048576
g++ -O2 -std=c++14 -static rectangles.cpp -o %;size %;time ./%
*/
```
