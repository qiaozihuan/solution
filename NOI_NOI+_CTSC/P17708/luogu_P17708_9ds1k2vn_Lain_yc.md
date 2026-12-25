不难发现，$b$ 和 $c$ 构成一张二分图，对于一个实力为 $k$ 的队伍，对整体期望的贡献就是 $\frac{1}{n}\times\sum_{a_i<k}$ 如果想要得到的期望最优，就要让 $b+c$ 整体最优，因此选择二分图最大匹配。  

考虑到不要在赛时用 SPFA 的经典理论，这道题我们使用 KM。  
```cpp
#include<bits/stdc++.h>
using namespace std;
typedef long long ll;
ll a[405],p[405],b[405],c[405],as[405],pref[405],cost[405][405],u[405],v[405],match[405],way[405],minv[405],ans;
pair<ll,ll>ap[405];
char used[405];
int n;
const ll inf=(1LL<<62);
int main(){
    ios::sync_with_stdio(0);
    cin.tie(0);cout.tie(0);
    
    cin>>n;
    for(int i=1;i<=n;i++)cin>>a[i];for(int i=1;i<=n;i++)cin>>p[i];
    for(int i=1;i<=n;i++)ap[i]={a[i],p[i]};
    sort(ap+1,ap+n+1);
    // 预处理 A 队：按实力排序声誉前缀和
    for(int i=1;i<=n;i++)cin>>b[i];for(int i=1;i<=n;i++)cin>>c[i];
    
    pref[0]=0;
    for(int i=1;i<=n;i++){
        as[i]=ap[i].first;
        pref[i]=pref[i-1]+ap[i].second;
    }
     //存成负权用最小权 KM
    for(int i=1;i<=n;i++){
        for(int j=1;j<=n;j++){
            ll s=b[i]+c[j];
			ll pos=lower_bound(as+1,as+n+1,s)-(as+1);
            ll w=pref[pos];
            cost[i][j]=-w;
        }
    }
    // KM
    for(int i=1;i<=n;i++){
        u[i]=cost[i][1];
        for(int j=2;j<=n;j++)u[i]=min(u[i],cost[i][j]);
    }
    
    
    for(int i=1;i<=n;i++){
        match[0]=i;
        int j0=0;
        
        for(int j=0;j<=n;j++){
            minv[j]=inf;
            used[j]=0;
        }
        
        while(1){
            used[j0]=1;
            int i0=match[j0],j1=-1;
            ll d=inf;
            for(int j=1;j<=n;j++){
                if(!used[j]){
                    ll cur=cost[i0][j]-u[i0]-v[j];
                    if(cur<minv[j]){
                        minv[j]=cur;
                        way[j]=j0;
                    }
                    if(minv[j]<d){
                        d=minv[j];
                        j1=j;
                    }
                }
            }
            
            for(int j=0;j<=n;j++){
                if(used[j]){
                    u[match[j]]+=d;
                    v[j]-=d;
                }else{
                    minv[j]-=d;
                }
            }
            j0=j1;
            if(!match[j0])break;
        }
        
        while(j0){
            int j1=way[j0];
            match[j0]=match[j1];
            j0=j1;
        }
    }
    
    for(int j=1;j<=n;j++)ans+=cost[match[j]][j];
    //关于我没取答案负数卡了五分钟
    cout<<-ans;
    return 0;//撒花
}
```
