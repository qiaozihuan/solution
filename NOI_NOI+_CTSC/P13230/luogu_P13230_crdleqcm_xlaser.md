鹌鹑一定会分成两部分，一部分往左跑，一部分往右跑。按距离排个序，把左右两边有哪些鹌鹑找出来。

手玩一下会发现，最优策略一定是先抓右边某些跑的很快的鹌鹑，再跑到左边抓某些跑的很快的鹌鹑，一直重复。

:::info[关于抓鹌鹑的顺序]{open}
以右边的鹌鹑为例，这里抓的显然会是一个按速度排序后的前缀，左边同理。但是，如果这里按照离原点距离排序，也是对的，这里的代码就是用了这种方法。

如果一只鹌鹑又离原点更近，又跑的更慢，删掉显然不影响答案。现在的鹌鹑离原点越远，跑的越慢。

所以，在去掉没用的鹌鹑之后，两种排序其实是等价的。注意代码中不用去掉没用的鹌鹑，因为不影响答案。
:::

考虑 DP 算这个东西，定义 $dp_{i,j}$ 为抓了左边的 $i$ 只右边的鹌鹑，$j$ 只左边的鹌鹑，**还跑回了原点**的最少时间。

转移就比较容易了。以抓右边的鹌鹑为例，枚举 $k$，记录一个抓走 $i+1$ 到 $k$ 所有鹌鹑需要的时间，然后直接转移。

这里需要注意的是，大部分转移代价要乘个 $2$，因为还要走回原点。但是如果把所有鹌鹑都抓走了就不用走回去了，只需要一倍的代价。

要是看不懂就看代码吧。

:::success[代码]
```cpp
#include <iostream>
#include <algorithm>
#include <cstring>
using namespace std;

struct node{
    int p,s;   //鹌鹑位置，速度
}a[510];

int T,m,n;
double dp[510][510];

double calc(int y,int s,int p,double t){   //我的速度，鹌鹑速度，鹌鹑初始位置，已经过了几秒
    /*
    xy=p+(x+t)s
    xy-sx=p+st
    x=(p+st)/(y-s)
    */
    return double(abs(p)+s*t)/double(y-s);
}

bool cmp(node x,node y){
    return x.p<y.p;
}

int main(){
    cin>>T;
    for(int Case=1;Case<=T;Case++){
        cin>>m>>n;
        for(int i=1;i<=n;i++){
            cin>>a[i].p;
        }
        for(int i=1;i<=n;i++){
            cin>>a[i].s;
        }
        sort(a+1,a+n+1,cmp);
        int pos=n;
        for(int i=1;i<=n;i++){
            if(a[i].p>0){
                pos=i-1;
                break;
            }
        }
        for(int i=0;i<=pos;i++){
            for(int j=0;j<=n-pos;j++){
                dp[i][j]=1e18;
            }
        }
        double ans=1e18;
        dp[0][0]=0;
        for(int i=0;i<=pos;i++){
            for(int j=0;j<=n-pos;j++){
                double maxn=0;
                for(int k=i+1;k<=pos;k++){
                    maxn=max(maxn,calc(m,a[pos-k+1].s,a[pos-k+1].p,dp[i][j]));
                    if(k==pos && j==n-pos){
                        dp[k][j]=min(dp[k][j],dp[i][j]+maxn);
                    }else{
                        dp[k][j]=min(dp[k][j],dp[i][j]+maxn*2);
                    }
                }
                maxn=0;
                for(int k=j+1;k<=n-pos;k++){
                    maxn=max(maxn,calc(m,a[pos+k].s,a[pos+k].p,dp[i][j]));
                    if(k==n-pos && i==pos){
                        dp[i][k]=min(dp[i][k],dp[i][j]+maxn);
                    }else{
                        dp[i][k]=min(dp[i][k],dp[i][j]+maxn*2);
                    }
                }
            }
        }
        printf("Case #%d: %.6f\n",Case,dp[pos][n-pos]);
    }
    return 0;
}
```
:::
