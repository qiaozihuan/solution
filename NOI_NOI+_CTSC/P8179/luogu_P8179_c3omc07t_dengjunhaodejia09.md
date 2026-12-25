听同学介绍了冷门算法部分贪心后写。

考虑若是选一个轮胎一次两次等等，每次代价都递增，那么很显然可以堆贪心，就是把每个轮胎塞进堆，每次选代价最小的。

但是当 $t>0$ 时第一次与第二次之间是没有单调性的，但是到了第 $\lceil\sqrt{t}\rceil$ 次时又与第一个有了单调性，考虑 $dp$ 处理前   $\lceil\sqrt{t}\rceil$ 个，后续堆贪心，记得堆贪心从 $\lceil\sqrt{t}\rceil+1$ 个开始，不用加 $t$，因为若是前面的没选选了后面的，那么是不如选前面的更优。

```cpp
#include <bits/stdc++.h>
using namespace std;
#define int long long
const int L=25;
int dp[150005],ldp[150005];
int a[505],b[505];
int f[200005],Sum[30];
inline int get(int id,int tim){
    return a[id]+b[id]*(tim-1)*(tim-1);
}
signed main(){
    // freopen("1.in","r",stdin);
    // freopen("1.out","w",stdout);
    int T=1;
    while(T--){
        memset(dp,0,sizeof(dp));
        memset(ldp,0,sizeof(ldp));
        memset(a,0,sizeof(a));
        memset(b,0,sizeof(b));
        memset(f,0,sizeof(f));
        memset(Sum,0,sizeof(Sum));
        int n,m,t;
        cin>>n>>m>>t;
        for(int i=0;i<=n*L;i++){
            dp[i]=4e18;
        }
        dp[0]=0;
        for(int i=1;i<=n;i++){
            cin>>a[i]>>b[i];
            memcpy(ldp,dp,sizeof(dp));
            memset(Sum,0,sizeof(Sum));
            for(int j=1;j<=L;j++){
                Sum[j]=Sum[j-1]+a[i]+(j-1)*(j-1)*b[i];
            }
            for(int j=L*n;j>=0;j--){
                for(int k=1;k<=L;k++){
                    if(j-k<0){
                        break;
                    }
                    dp[j]=min(dp[j],ldp[j-k]+t+Sum[k]);
                }
            }
        }
        priority_queue<pair<int,pair<int,int> > ,vector<pair<int,pair<int,int> > > ,greater<pair<int,pair<int,int> > > > q;
        for(int i=1;i<=n;i++){
            q.push(make_pair(get(i,L+1),make_pair(i,L+1)));
        }
        int cnt=0;
        while(q.size() && cnt<=m){
            ++cnt;
            f[cnt]=f[cnt-1]+q.top().first;
            int it=q.top().second.first,num=q.top().second.second;
            q.pop();
            q.push(make_pair(get(it,num+1),make_pair(it,num+1)));
        }
        int Min=4e18;
        for(int i=0;i<=L*n;i++){
            if(i>m){
                continue;
            }
            Min=min(Min,dp[i]+f[m-i]);
        }
        cout<<Min-t<<'\n';
    }
    
    return 0;
}
```
