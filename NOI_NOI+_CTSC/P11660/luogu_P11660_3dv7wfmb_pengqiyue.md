## 前言
  主要是介绍这里的思路，与可以借鉴的 trick，细节可以自己思考补充。

# 思路
  首先数据范围发现 $b$，比较小 $(b\le500)$ 可以考虑枚举不同的 $b$，关注式子 $\operatorname{f(x)}=\lfloor \frac{x+a}{b} \rfloor$，当 $\operatorname{f(x)}=\operatorname{f(y)}$ 时，$| \frac{x}{b}-\frac{y}{b}|\le1$ 而 $a$ 在模意义下处在 $[l,r]$ 的范围中，这个范围取决于 $x$ 与 $y$ 的值，此时问题转化为一个二维数点的问题，但是二维数点的时间复杂度初始化是 $O(n\log n)$，每次查询是 $O(\log n)$，总的时间复杂度就是 $O(bn\log n+m\log n)$ 这样的时间复杂度是不可接受的，此时本题的超绝 trick 来了。

  **初始化的时间复杂度太大了，但是查询的时间复杂度较小，考虑是否可以均衡一下两者的时间复杂度**，使用分块的方法，用差分数组来记录区间范围，初始化 $O(1)$，查询 $O(\sqrt{n})$。

# 总结
  这样一种均衡修改（初始化）与查询的 trick 可以做到优化整体的时间复杂度，最终时间复杂度是初始化 $O(b(n+\frac{n}{B}b))$，查询是 $O(m(\frac{n}{B}+B))$，这里 $B$ 取 $\sqrt{n}$，大概是 $2.5\times10^5+3.1\times10^7$，完全没问题。

## code
```cpp
#include<bits/stdc++.h>
// #define int ll
#define all(op) op.begin(),op.end()
#define all1(op) op.begin()+1,op.end()
using namespace std;
using ll=long long;
using i128=__int128_t;
const int inf=1e9+7,N=1e5+100,B=500,G=400;
const ll INF=1e18+7,mod=998244353;
short ac[B+5][300][B+5];//short主要是为了空间卡常
void solve(){
    int n,m;cin>>n>>m;
    int zs=(n-1)/G+1;
    vector<int> a(n+1);
    vector<int> posl(zs+10),posr(zs+10);
    for(int i=1;i<=n;i++){
        cin>>a[i];
        int ks=((i-1)/G)+1;
        if(!posl[ks])posl[ks]=i;
        posr[ks]=i;
    }

    vector<int> lp(B+10);

    auto calc=[&](int l,int r,int v)->void {
        for(int k=l;k<=r;k++){
            int c=a[k]/v-a[k-1]/v;
            if(abs(c)>1)continue;//大于1就不可能了(最多只能进1)
            if(c==0){
                lp[0]++;lp[v-max(a[k]%v,a[k-1]%v)]--;
                lp[v-min(a[k]%v,a[k-1]%v)]++;lp[v]--;//中间不同，两端一样
            }else if(c==-1){
                if(a[k]%v<=a[k-1]%v)continue;
                lp[v-a[k]%v]++;lp[v-a[k-1]%v]--;
            }else if(c==1){
                if(a[k]%v>=a[k-1]%v)continue;
                lp[v-a[k-1]%v]++;lp[v-a[k]%v]--;
            }//+1-1两种情况
        }
    };
    //处理出每块内部的值

    for(int i=1;i<=B;i++){
        for(int j=1;j<=zs;j++){
            fill(all(lp),0);
            calc(posl[j]+1,posr[j],i);
            for(int k=0;k<B;k++){
                if(k!=0)lp[k]+=lp[k-1];
                ac[i][j][k]=lp[k];
            }
        }
    }


    int ans=0;
    for(int i=1;i<=m;i++){
        int l,r,u,v;cin>>l>>r>>u>>v;
        l^=ans;r^=ans;u^=ans;v^=ans;
        int lk=(l-1)/G+1,rk=(r-1)/G+1;
        ans=0;
        if(lk==rk){
            for(int j=l+1;j<=r;j++)if((a[j-1]+u)/v==(a[j]+u)/v)ans++;
        }else{
            for(int j=l+1;j<=posr[lk];j++)if((a[j-1]+u)/v==(a[j]+u)/v)ans++;
            for(int j=posl[rk]+1;j<=r;j++)if((a[j-1]+u)/v==(a[j]+u)/v)ans++;    
        }//两端直接暴力
        for(int j=lk+1;j<=rk;j++)if((a[posl[j]-1]+u)/v==(a[posl[j]]+u)/v)ans++;//中间也直接暴力
        for(int j=lk+1;j<=rk-1;j++)ans+=ac[v][j][u%v];
        cout<<ans<<"\n";
    }
}

signed main(){
    ios::sync_with_stdio(0);
    cin.tie(0);
    int T=1;
    // cin>>T;
    while(T--)solve();
}

```
