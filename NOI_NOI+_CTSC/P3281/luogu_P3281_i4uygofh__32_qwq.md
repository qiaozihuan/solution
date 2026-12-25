考虑算每一位的贡献，容易发现第 $i$ 位的贡献可以递推算。

转移的时候只关心后面有多少位，并不关心具体值，直接前缀和加一下即可。

但是注意到这个位置的贡献还根前面有多少位有关，而这个显然是不能放状态里的，所以我们转移的时候需要把每个位置的贡献也转移回去。

转移比较繁琐，需要同时维护方案数/贡献/答案，但是还是比较好想的。

```cpp
#include<bits/stdc++.h>
#define pii pair<int,int>
#define int long long
using namespace std;
const int N=1e5+5,mod=20130427;
int B,n,m,a[N],b[N],c[N],pw[N];
bool vis[N];
struct node{ int a,b,c; }dp[N];
node dfs(int now,bool flg1,bool flg2){
    if(!now) return node({0,0,1});
    if(flg1&&!flg2&&vis[now]) return dp[now];
    node res=node({0,0,0});
    int up=(flg1?B-1:c[now]);
    if(flg2) res.a=dfs(now-1,flg1|c[now],1).a;
    else{
        node p=dfs(now-1,flg1|c[now],0);
        res.a=(res.a+p.b+p.a)%mod;
        res.b=(res.b+p.b)%mod;
        res.c=(res.c+p.c)%mod;
    }
    if(up){
        node p=dfs(now-1,1,0);
        res.a=(res.a+up*(up-1)/2*pw[now-1]%mod*p.c%mod+p.b*(up-1)+p.a*(up-1))%mod;
        res.b=(res.b+up*(up-1)/2*pw[now-1]%mod*p.c%mod+p.b*(up-1))%mod;
        res.c=(res.c+p.c*(up-1))%mod;
        p=dfs(now-1,flg1,0);
        res.a=(res.a+up*pw[now-1]%mod*p.c%mod+p.b+p.a)%mod;
        res.b=(res.b+up*pw[now-1]%mod*p.c%mod+p.b)%mod;
        res.c=(res.c+p.c)%mod;
    }
    if(flg1&&!flg2){
        dp[now]=res;
        vis[now]=1;
    }
    return res;
}
int solve(int n,const int *a){
    memcpy(c,a,sizeof(c));
    reverse(c+1,c+n+1);
    return dfs(n,0,1).a;
}
signed main(){
    ios::sync_with_stdio(false);
    cin.tie(0),cout.tie(0);
    memset(dp,-1,sizeof(dp));
    cin>>B;
    cin>>m;
    for(int i=1;i<=m;++i) cin>>b[i];
    cin>>n;
    for(int i=1;i<=n;++i) cin>>a[i];
    pw[0]=1;
    for(int i=1,sum=1,s=1;i<=max(n,m);++i){
        s=s*B%mod;
        pw[i]=(pw[i-1]+s)%mod;
    }
    if(m==1&&!b[1]){
        cout<<solve(n,a)<<endl;
        return 0;
    }
    for(int i=m;i;--i)
        if(b[i]){
            --b[i];
            break;
        } else b[i]=B-1;
    cout<<(solve(n,a)-solve(m,b)+mod)%mod<<endl;
    return 0;
}
```
