### 前言：
典中典题。

相同 trick：[CF875D High Cry](https://www.luogu.com.cn/problem/CF875D)、[CF1847F The Boss's Identity](https://www.luogu.com.cn/problem/CF1847F)、[CF1834E MEX of LCM](https://www.luogu.com.cn/problem/CF1834E)、[P8421 [THUPC 2022 决赛] rsraogps](https://www.luogu.com.cn/problem/P8421)、[P9335 [Ynoi2001] 雪に咲く花](https://www.luogu.com.cn/problem/P9335)、[P9607 [CERC2019] Be Geeks!
](https://www.luogu.com.cn/problem/P9607)。
### 思路：
首先有个经典结论就是对于连续段取 $\gcd$ 最多变化 $O(\log V)$ 次。

然后多组询问显然要离线下来扫描线处理。设当前处理到区间 $[l,r]$。容易发现能对答案产生贡献的区间只能形如 $[l,x]$ 或者 $[x,r]$ 或者之前可能产生过贡献的区间。

前两者直接二分跳即可，“之前可能产生过贡献的区间”用一个树状数组统计一下即可。

### 代码：
```cpp
/*
 * @Author: jianhe
 * @Date: 2026-01-31 09:30:20
 * @LastEditTime: 2026-01-31 10:24:53
 */
#include<bits/stdc++.h>
using namespace std;
#define ll long long
#define pb push_back
#define lowbit(x) (x&(-x))
const ll N=2e5+10;
ll n,m,a[N],l,r,ans[N],sum[N],st[N][22],t[N];
vector<array<ll,2> > e[N];
ll query(ll l,ll r){
    ll k=__lg(r-l+1);
    return __gcd(st[l][k],st[r-(1<<k)+1][k]);
}
void upd(ll x,ll k){while(x) t[x]=max(t[x],k),x-=lowbit(x);}
ll qry(ll x){ll ct=0;while(x<=n) ct=max(ct,t[x]),x+=lowbit(x);return ct;}
int main(){
    ios::sync_with_stdio(false);cin.tie(0);cout.tie(0);
    cin>>n>>m;
    for(int i=1;i<=n;i++) cin>>a[i],st[i][0]=a[i],sum[i]=sum[i-1]+a[i];
    for(int i=1;i<=m;i++) cin>>l>>r,e[r].pb({l,i});
    for(int j=1;j<=20;j++)
        for(int i=1;i+(1<<j)-1<=n;i++)
            st[i][j]=__gcd(st[i][j-1],st[i+(1<<j-1)][j-1]);
    for(int i=1;i<=n;i++){
        ll val=a[i];
        for(int j=i;j;){
            ll l=1,r=j-1,res=0;
            while(l<=r){
                ll mid=l+r>>1;
                if(query(mid,i)!=val) res=mid,l=mid+1;
                else r=mid-1;
            }
            upd(res+1,query(res+1,i)*(sum[i]-sum[res]));
            if(!res) break;
            val=query(res,i),j=res;
        }
        for(auto pp:e[i]){
            ll res=qry(pp[0]);val=a[pp[0]];
            for(int j=pp[0];j<=i;){
                ll l=j+1,r=i,tmp=i+1;
                while(l<=r){
                    ll mid=l+r>>1;
                    if(query(pp[0],mid)!=val) tmp=mid,r=mid-1;
                    else l=mid+1;
                }
                res=max(res,query(pp[0],tmp-1)*(sum[tmp-1]-sum[pp[0]-1]));
                if(tmp==i+1) break;
                val=query(pp[0],tmp),j=tmp;
            }
            ans[pp[1]]=res;
        }
    }
    for(int i=1;i<=m;i++) cout<<ans[i]<<"\n";
    return 0;
}
```
