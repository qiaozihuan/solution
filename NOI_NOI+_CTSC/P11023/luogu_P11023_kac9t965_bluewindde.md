题意等价于在原点集的凸包上，选择至多 $k$ 个点，组成的凸包的最大面积，要求选择 $x$ 坐标最小和最大的点。

根据题目的特殊要求，可以将凸包切成上下两个凸壳分别处理，最后可以 $O(k^2)$ 地拼接凸壳答案。

:::info[如折叠框内的图片，可以将凸壳切成若干个三角形来计算面积。]{open}
![](https://cdn.luogu.com.cn/upload/image_hosting/1tpnznwr.png)
:::

设 $dp_{t, i}$ 表示前 $i$ 个点中选择了 $t$ 个点，得到的凸壳的最大面积。

有转移 $dp_{t, i} = \max\limits_{2 \leqslant j < i}\{dp_{t-1, j} + S_{\Delta P_1P_iP_j}\}$。

根据向量积知识，$S_{\Delta ABC} = |\overrightarrow{AC} \times \overrightarrow{AB}| = |(x_C-x_A)(y_B-y_A)-(x_B-x_A)(y_C-y_A)|$。

这个 DP 的时间复杂度为 $O(kn^2)$。

观察 + 根据凸包性质猜测可得转移具有决策单调性，分治处理转移点即可。

时间复杂度 $O(kn\log n)$。

```cpp
#include<iostream>
#include<algorithm>
#include<string.h>

#define int long long

using namespace std;

const int inf=4e18;

int n,m,k;
int dp[3005][3005];
int dp2[3005][3005];

struct node{
    int x,y;
    friend inline bool operator<(const node &x,const node &y){
        return x.x==y.x?x.y<y.y:x.x<y.x;
    }
}tmp[3005],a[3005],b[3005];

static inline int cross(int x1,int y1,int x2,int y2,int x3,int y3){
    return (x3-x1)*(y2-y1)-(x2-x1)*(y3-y1);
}
/* AB x AC */
static inline int cross(const node &A,const node &B,const node &C){
    return cross(A.x,A.y,C.x,C.y,B.x,B.y);
}

static inline void solve(int t,int L,int R,int l,int r){
    if(L>R)
        return;
    int mid=(L+R)>>1;
    int pre=l;
    for(int i=l;i<=r&&i<mid;++i){
        int w=dp[t-1][i]+abs(cross(a[1],a[mid],a[i]));
        if(w>dp[t][mid]){
            dp[t][mid]=w;
            pre=i;
        }
    }
    solve(t,L,mid-1,l,pre);
    solve(t,mid+1,R,pre,r);
}
static inline void solve2(int t,int L,int R,int l,int r){
    if(L>R)
        return;
    int mid=(L+R)>>1;
    int pre=l;
    for(int i=l;i<=r&&i<mid;++i){
        int w=dp2[t-1][i]+abs(cross(b[1],b[mid],b[i]));
        if(w>dp2[t][mid]){
            dp2[t][mid]=w;
            pre=i;
        }
    }
    solve2(t,L,mid-1,l,pre);
    solve2(t,mid+1,R,pre,r);
}

signed main(){
    ios::sync_with_stdio(false);
    cin.tie(0);
    cin>>n>>k;
    for(int i=1;i<=n;++i)
        cin>>tmp[i].x>>tmp[i].y;
    sort(tmp+1,tmp+n+1);
    int q=n;
    n=0;
    for(int i=1;i<=q;++i){
        if(tmp[i].y>=0){
            while(n>1&&cross(a[n-1],a[n],tmp[i])>=0)
                --n;
            a[++n]=tmp[i];
        }
        if(tmp[i].y<=0){
            while(m>1&&cross(b[m-1],b[m],tmp[i])<=0)
                --m;
            b[++m]=tmp[i];
        }
    }
    memset(dp,0xc0,sizeof dp);
    memset(dp2,0xc0,sizeof dp2);
    for(int i=2;i<=n;++i)
        dp[2][i]=0;
    for(int i=2;i<=m;++i)
        dp2[2][i]=0;
    for(int t=3;t<=k;++t){
        solve(t,3,n,2,n);
        // for(int i=3;i<=n;++i)
        //     for(int j=2;j<i;++j)
        //         dp[t][i]=max(dp[t][i],dp[t-1][j]+abs(cross(a[1],a[i],a[j])));
    }
    for(int t=3;t<=k;++t){
        solve2(t,3,m,2,m);
        // for(int i=3;i<=m;++i)
        //     for(int j=2;j<i;++j)
        //         dp2[t][i]=max(dp2[t][i],dp2[t-1][j]+abs(cross(b[1],b[i],b[j])));
    }
    int ans=-inf;
    for(int i=2;i<=k&&i<=n;++i)
        for(int j=2;i+j-2<=k&&j<=m;++j)
            ans=max(ans,dp[i][n]+dp2[j][m]);
    if(ans&1)
        cout<<ans/2<<".5"<<endl;
    else
        cout<<ans/2<<endl;
    return 0;
}
```
