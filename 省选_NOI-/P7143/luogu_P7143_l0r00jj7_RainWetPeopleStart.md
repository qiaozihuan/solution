一种较劣的解法。

首先，先考虑分治，记 $f_x$ 表示当前考虑的结点长度为 $x$ 的答案，发现这样不好转移。

再记 $p_x$ 表示长度为 $x$ 的结点只考虑所有前缀的答案，类似的，记 $s_x$ 表示所有后缀的答案。

考虑转移，记 $l_x$，$r_x$ 分别表示长度为 $x$ 的结点的左右儿子的长度。

此时，有 $p_x=p_{l_x}+p_{r_x}+r_x-1$，$s_x=s_{l_x}+s_{r_x}+l_x-1$。

依此，可推得 $f_x=f_{l_x}+f_{r_x}+p_{r_x}l_x+s_{l_x}r_x-1$。

直接记忆化搜索即可，复杂度 $O(T\log^2n)$。

代码：


```cpp
#include<bits/stdc++.h>
#define PII pair<int,int>
#define mk make_pair
#define fi first
#define se second
#define ll long long
using namespace std;
const int mod=1e9+7;
map<ll,ll> f,pre,suf,vis;
void dfs(ll p){
    if(vis[p]) return;
    vis[p]=1;
    if(p==1){
        pre[p]=1,suf[p]=1,f[p]=1;
        return ;
    }
    dfs((p+1)/2);dfs(p/2);
    ll L=(p+1)/2,R=p/2;
    pre[p]=(pre[L]+pre[R]+R+mod-1)%mod;
    suf[p]=(suf[L]+suf[R]+L+mod-1)%mod;
    f[p]=(f[L]+f[R]+pre[R]*(L%mod)%mod+suf[L]*(R%mod)%mod+mod-1)%mod;
}
int main(){
    int t;cin>>t;
    while(t--){
        ll x;cin>>x;f.clear(),pre.clear(),suf.clear(),vis.clear();
        dfs(x);
        cout<<f[x]<<endl;
    }
    return 0;
}
```
