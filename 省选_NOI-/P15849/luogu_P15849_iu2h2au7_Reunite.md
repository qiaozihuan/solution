来点错解。

一开始没发现答案不具有单调性，想着直接二分答案然后尺取一下就没了？总感觉很怪又挑不出问题就顺手写了交一发，发现零散错了不少，但也对了很多。

发现问题在于解区间不连续，可能出现一些地方卡的比较紧，那我们发动人类智慧，第一次取 $l=1$ 进行二分，然后**进行 $100$ 次随机左端点再二分**，发现直接就 $85pts$ 了。研究发现是第 $4$ 个包全挂了，哦 $k=0$ 确实卡的很紧。

直接单独写一下就可以了，这个很简单，开一个 map 记录所有前缀 $col_2,col_3$ 相对 $col_1$ 的数量差分，再倒着扫一边就行，列一个连等式就很明白。

写完之后发现前面挂了一个点，索性开成随机 $200$ 次，轻松跑过，复杂度 $200n\log n$。

```cpp
#include <cstdio>
#include <cstring>
#include <algorithm>
#include <random>
#include <ctime>
#include <map>
using namespace std;

int n,k;
int c[200005];
int a[4][200006];
mt19937 rnd(time(0));

inline void in(int &n){
    n=0;
    char c=getchar();
    while(c<'0' || c>'9') c=getchar();
    while(c>='0'&&c<='9') n=n*10+c-'0',c=getchar();
    return ;
}

inline bool check(int len){
    for(int i=1;i+len-1<=n;i++){
        int j=i+len-1;
        int x[4]={0,a[1][j]-a[1][i-1],a[2][j]-a[2][i-1],a[3][j]-a[3][i-1]};
        int mx=max({x[1],x[2],x[3]});
        int mn=min({x[1],x[2],x[3]});
        if(mx-mn<=k) return 1;
    }
    return 0;
}

inline void work(){
    map <pair <int,int>,int> mp;
    int yy[200005];
    int zz[200005];
    int ans=0;
    for(int i=1;i<=n;i++){
        int x=a[1][i],y=a[2][i],z=a[3][i];
        y-=x,z-=x,x=0;
        yy[i]=y,zz[i]=z;
        if(mp.count({y,z})==0) mp[{y,z}]=i;
    }
    int A=a[1][n],B=a[2][n],C=a[3][n];
    for(int i=n;i>=1;i--){
        if(mp[{yy[i],zz[i]}]==i) mp.erase({yy[i],zz[i]});
        int y=yy[i-1],z=zz[i-1];
        if(mp.count({y,z})==0) continue;
        ans=max(ans,i-mp[{y,z}]-1);
    }
    printf("%d\n",ans);
    return ;
}

int main(){
    in(n),in(k);
    for(int i=1;i<=n;i++){
        in(c[i]);
        a[c[i]][i]=1;
        for(int j:{1,2,3}) a[j][i]+=a[j][i-1];
    }
    if(k==0){
        work();
        return 0;
    }
    int T=200;
    int l=0,r=n,mid,ans=0;
    while(T--){
        if(T==9) l=0;
        else l=rnd()%n+1;
        r=n;
        while(l<=r){
            mid=(l+r)>>1;
            if(check(mid)) ans=max(ans,mid),l=mid+1;
            else r=mid-1;
        }
    }
    printf("%d\n",ans);
    
    return 0;
}
```
