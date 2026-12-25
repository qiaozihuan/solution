### Solution

注意到 `and` 操作等价于把一部分位置为 $0$，`or` 操作把一部分位置为 $1$。

反着完成所有操作，这样每一位只有第一次操作有效。

显然这样每个操作从 $x_i$ 变成了 $(S_1,S_2)$ 对，表示 $S_1$ 会被错误更改，$S_2$ 会被正确更改。

这样有了一个 $O(4^n\text{poly}(n))$ 的 dp：

- 设 $f(S)$ 表示将 $S$ 集合内全部正确操作
- 枚举所有操作 $(S_1,S_2)$，若 $S_1 \subset S$，则 $f(S\cup S_2) \longleftarrow f(S)$。

现在优化这个 dp。

当 $S_1\cap S_2=\varnothing$ 时，设 $g(S_1,S_2)$ 表示 $S=S_1$ 时，通过一次操作将已覆盖集合从 $S$ 扩展为 $S \cup S_1$ 的方案数，$g$ 的状态数是 $O(3^n)$。

处理 $g$ 的转移，就类似高位前缀和那样转移即可，这部分的复杂度是 $O(n3^n)$。

用 $g$ 去优化 $f$ 的转移是简单的，直接枚举每一个可能的 $S_2$ 就可以完成计算，这部分的复杂度是 $O(3^n)$。

时间复杂度 $O(n3^n)$，空间复杂度 $O(3^n)$。

### Code

赛时代码，不喜勿喷 QwQ。

```cpp
#include<bits/stdc++.h>
#define cir(i,a,b) for(int i=a;i<b;++i)
using namespace std;
using lint=long long;
static constexpr auto _infl=(lint)(1e16+7);
int main(){
    ios::sync_with_stdio(false),cin.tie(nullptr);
    int T;cin>>T;
    while(T--) []{
        int n,k,x,y;cin>>n>>k>>x>>y;
        vector<lint> a(n),b(n),c(n),d(n);
        for(auto&i:a) cin>>i;
        for(auto&i:b) cin>>i;
        for(auto&i:c) cin>>i;
        for(auto&i:d) cin>>i;
        vector<vector<pair<int,int>>> sl(1<<k);
        cir(i,0,n){
            auto invs=0,oks=0;
            cir(p,0,k) if(!((a[i]>>p)&1)){
                if((y>>p)&1) invs|=1<<p;
                else oks|=1<<p;
            }
            sl[invs].emplace_back(oks,c[i]);
        }
        cir(i,0,n){
            auto invs=0,oks=0;
            cir(p,0,k) if((b[i]>>p)&1){
                if((y>>p)&1) oks|=1<<p;
                else invs|=1<<p;
            }
            sl[invs].emplace_back(oks,d[i]);
        }
        vector<lint> f(1<<k,_infl);
        f[0]=0;
        auto ans=_infl;
        vector<lint> vals(1<<k,_infl);
        vector<vector<pair<int,int>>> info(1<<k);
        cir(s,0,(1<<k)){
            info[s].reserve(1<<(k-popcount((uint)(s))));
            for(auto&[v,w]:sl[s]) vals[v]=min<lint>(vals[v],w);
            const auto lst=((1<<k)-1)^s;
            cir(i,0,k) if(s&(1<<i)){
                for(auto&[v,w]:info[s^(1<<i)]) vals[v&lst]=min<lint>(vals[v&lst],w);
            }
            for(auto ns=lst;~ns;ns=(ns?((ns-1)&lst):-1)) if(vals[ns]!=_infl){
                info[s].emplace_back(ns,vals[ns]);
                f[s|ns]=min(f[s|ns],f[s]+vals[ns]);
                vals[ns]=_infl;
            }
            auto ok=true;
            cir(i,0,k) if(!(s&(1<<i))) ok&=(((x>>i)&1)==((y>>i)&1));
            if(ok) ans=min(ans,f[s]);
        }
        cout<<(ans==_infl?-1:ans)<<'\n';
    }();
    return 0;
}
```
