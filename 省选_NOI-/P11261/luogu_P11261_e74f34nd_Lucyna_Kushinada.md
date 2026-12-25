目前还没有最值分治的题解，来贡献一篇。

对于当前分治区间 $[l,r]$，取出最小值下标 $mid$，用其划分为了两个区间，选取较小的一个区间进行枚举，可以保证分治框架的复杂度为 $O(n\log n)$。

假设选取了 $[l,mid]$，枚举左端点 $i$，对于每个 $i$，二分出（当然也可以直接算）出最小的下标 $j$ 满足 $\lceil \frac{p}{j-i+1} \rceil \le m$（当前长度下矩形高的下界），然后就可以直接算贡献了。

$[mid,r]$ 是同理的，就不说了。

偷懒写了双 $\log$，喜提最劣解倒二。

```cpp
#include<bits/stdc++.h>
using namespace std;

#define rep(i,l,r) for(int i=(l);i<=(r);++i)
#define per(i,l,r) for(int i=(r);i>=(l);--i)
#define pr pair<int,int>
#define fi first
#define se second
#define pb push_back
#define all(x) (x).begin(),(x).end()
#define sz(x) (int)(x).size()
#define bg(x) (x).begin()
#define ed(x) (x).end()

#define N 102509
#define M 18
#define int long long

int n,m,a[N],mn[N][M],lg[N],s[N],ans;

inline int chk(int x,int y){
    return a[x]<a[y]?x:y;
}

inline void init(){
    rep(i,2,n){
        lg[i]=lg[i>>1]+1;
    }

    rep(j,1,17){
        rep(i,1,n){
            if(i+(1<<j)-1>n){
                break;
            }

            mn[i][j]=chk(mn[i][j-1],mn[i+(1<<(j-1))][j-1]);
        }
    }
}

inline int calc(int l,int r){
    return s[r]-s[l-1];
}

inline int ask(int l,int r){
    int t=lg[r-l+1];

    return chk(mn[l][t],mn[r-(1<<t)+1][t]);
}

inline int bs_l(int i,int h){
    int l=i,r=n,ans=1e9;

    while(l<=r){
        int mid=(l+r)>>1;

        if((m-1)/(mid-i+1)+1<=h){
            ans=mid;
            r=mid-1;
        }
        else{
            l=mid+1;
        }
    }

    return ans;
}

inline int bs_r(int i,int h){
    int l=1,r=i,ans=0;

    while(l<=r){
        int mid=(l+r)>>1;

        if((m-1)/(i-mid+1)+1<=h){
            ans=mid;
            l=mid+1;
        }
        else{
            r=mid-1;
        }
    }

    return ans;
}

inline void sol(int l,int r){
    if(l>r){
        return;
    }

    int mid=ask(l,r),h=a[mid];

    sol(l,mid-1);
    sol(mid+1,r);

    if(mid-l<r-mid){
        rep(i,l,mid){
            int p=max(bs_l(i,h),mid);

            if(p>r){
                continue;
            }

            ans+=(r-p+1)*(h+1)-calc(p-i+1,r-i+1);
        }

        return;
    }

    rep(i,mid,r){
        int p=min(bs_r(i,h),mid);

        if(p<l){
            continue;
        }

        ans+=(p-l+1)*(h+1)-calc(i-p+1,i-l+1);
    }
}

signed main(){
    // freopen(".in","r",stdin);
    // freopen(".out","w",stdout);
    ios::sync_with_stdio(0);
    cin.tie(0);cout.tie(0);

    cin>>n>>m;

    rep(i,1,n){
        s[i]=s[i-1]+(m-1)/i+1;
    }

    rep(i,1,n){
        cin>>a[i];
        mn[i][0]=i;
    }

    init();

    // cout<<ask(1,n);

    // return 0;

    sol(1,n);

    cout<<ans;

    return 0;
}
```
