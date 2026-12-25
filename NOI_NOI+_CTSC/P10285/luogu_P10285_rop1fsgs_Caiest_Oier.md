# [P10285](https://www.luogu.com.cn/problem/P10285)    

数据范围一眼状压。考虑要记录的状态，记当前哪些机器人被放置了（第一个机器人必须被放置），然后再记录一下当前和哪个机器人在一起。状态数是 $O(R\times2^R)$ 的。记录到达这样的状态，所需要的最短时间。这个状态显然是根据新的机器人的放置来转移的。因为记录了最短时间，与当前所在的机器人位置，于是可以算出当前在哪个激活点上。     

对于转移，枚举下一个激活的机器人位置，最优的操作显然是先走到那个机器人的预定位置上，然后和机器人圈一起旋转，直到转到一个激活点，放置机器人。走过去所需要的最短时间可以 $O(1)$ 计算，但是要计算下一个激活点的位置的话，需要一个二分，复杂度就变成 $O(2^RR^2\log n)$ 了，不是很能过的样子。       

为了降低复杂度，我们预处理一点东西。上述的情况相当于，当前自身在一个激活点 $i$ 上，需要走到顺时针第 $j$ 个机器人的预定位置后，跟着转到激活点上。发现状态数是 $O(nR)$ 的，于是可以 $O(nR\log n)$ 预处理，所以复杂度就降到了 $O(nR\log n+2^RR^2)$。      

代码：   

```cpp
#include<bits/stdc++.h>
#define int long long
using namespace std;
int L,R,n,k,a[300003],dis[100003][21],dp[(1<<20)][21],lft,rgt,mid,wz,k1,k2,k3,k4,k5,ans;
double tim;
int sqz(int X,int Y){
    if(X%Y!=0)return (X/Y)+1;
    return (X/Y);
}
signed main(){
    ios::sync_with_stdio(false);
    cin>>L>>R>>n>>k;
    for(int i=1;i<=n;i++){
        cin>>a[i];
    }
    sort(a+1,a+n+1);
    for(int i=n+1;i<=3*n;i++)a[i]=a[i-n]+L;
    for(int i=0;i<=n;i++){
        for(int j=0;j<=R;j++){
            if(k!=1)wz=a[i]+j*(L/R)+min(sqz((R-j)*(L/R),k+1),sqz(j*(L/R),k-1));
            else wz=a[i]+j*(L/R)+sqz((R-j)*(L/R),k+1);
            lft=1;
            rgt=3*n;
            while(lft<rgt){
                mid=((lft+rgt)>>1);
                if(a[mid]>=wz)rgt=mid;
                else lft=mid+1;
            }
            dis[i][j]=k*(a[lft]-(a[i]+j*(L/R)));
        }
    }
    memset(dp,-1,sizeof(dp));
    dp[1][1]=0;
    for(int i=1;i<(1<<R)-1;i+=2){
        for(int j=1;j<=R;j++){
            if((i&(1<<j-1))==0)continue;
            if(dp[i][j]==-1)continue;
            wz=(L/R)*(j-1)+dp[i][j]/k;
            while(wz>=L)wz-=L;
            lft=1;
            rgt=n+1;
            while(lft<rgt){
                mid=((lft+rgt)>>1);
                if(a[mid]>=wz)rgt=mid;
                else lft=mid+1;
            }
            wz=lft;
            if(wz>n)wz-=n;
            if(i==1&&j==1)wz=0;
            for(int u=1;u<=R;u++){
                if((i&(1<<(u-1)))!=0)continue;
                if(u>j)k1=u-j;
                else k1=(u+R-j);
                if(dp[i+(1<<(u-1))][u]==-1||dp[i+(1<<(u-1))][u]>dp[i][j]+dis[wz][k1])dp[i+(1<<(u-1))][u]=dp[i][j]+dis[wz][k1];
            }
        }
    }
    ans=dp[(1<<R)-1][1];
    for(int i=2;i<=R;i++){
        if(dp[(1<<R)-1][i]==-1)continue;
        if(ans==-1||dp[(1<<R)-1][i]<ans)ans=dp[(1<<R)-1][i];
    }
    cout<<ans;
    return 0;
}
```
