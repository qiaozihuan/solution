先给偶数位取反。容易写出暴力：从 $l$ 到 $r$ 遍历每一个 $a_i$，并维护当前和 $s$ 和答案 $res$，每次：

- $res+\lfloor \frac{s}{k}\rfloor\to res,s\mod k\to s$
- $\max(s+a_i,0)\to s$

注意到每次 $s$ 变成 $0$ 以后，后面的过程的贡献就是从当前位置为起点，做一遍上述操作得到的 $res$。这个东西很适合作为倍增的“一步”，我们只需要预处理出从每个位置 $i$ 开始，执行上述操作后首次 $s$ 变成 $0$ 的位置即可。这一步中间造成的贡献可以直接通过前缀和计算。

设前缀和数组为 $t$，设从 $i$ 通过“一步”可以到达的位置是 $f_i$，我们发现 $f_i$ 其实就是最小的、满足 $(t_{k-1}-t_{i-1})\mod k<a_k$ 的 $k$。

我们考虑从小到大对 $k$ 扫描线，并使用 ODT 维护所有还未求得 $f$ 值的 $i$，内部按照 $t_{i-1}\mod k$ 的大小来排序。扫描线扫到的每个 $k$ 都可以求出 ODT 中的一个区间（模意义下）中的 $i$ 的答案，我们暴力把这些 $i$ 的 $f$ 设成 $k$，然后将他们从 ODT 中删去即可。

后面的倍增部分是容易的。总复杂度 $O(n\log n)$。
```cpp
#include<bits/stdc++.h>
using namespace std;
typedef long long ll;
const int N=1e6+5;
ll g[N][21],a[N],s[N],k;
int f[N][21];
int n,m,lg[N];
int main(){
    ios::sync_with_stdio(0);
    cin.tie(0);cout.tie(0);
    cin>>n>>m>>k;lg[0]=-1;
    for(int i=1;i<=n;i++){
        cin>>a[i];
        if(!(i&1))a[i]=-a[i];
        s[i]=s[i-1]+a[i];
        lg[i]=lg[i>>1]+1;
    }
    set<pair<ll,int> > S;
    for(int i=1;i<=n;i+=2)f[i][0]=n+1;
    for(int i=2;i<=n;i+=2){
        f[i][0]=i+1;
        S.insert({(s[i-2]%k+k)%k,i-1});
        auto del=[&](ll l,ll r){
            for(auto it=S.lower_bound({l,0});it!=S.end()&&(*it).first<=r;)
            f[(*it).second][0]=i+1,it=S.erase(it);
        };
        ll A=(s[i-1]%k+k)%k,B=-a[i];
        del(A-B+1,A);del(max(A-B+k,A)+1,k-1);
    }
    for(int i=1;i<=n;i+=2){
        ll kk=s[f[i][0]-2]-s[i-1];
        if(f[i][0]-1==n&&n%2==1)kk+=a[n];
        g[i][0]=kk/k;
    }
    for(int i=1;i<=lg[n];i++)
    for(int j=1;j<=n-(1<<i)+1;j++){
        f[j][i]=f[f[j][i-1]][i-1];
        g[j][i]=g[j][i-1]+g[f[j][i-1]][i-1];
    }
    while(m--){
        int x,y;cin>>x>>y;ll ss=0;
        for(int i=lg[y-x+1];i>=0;i--){
            if(f[x][i]>y||!f[x][i])continue;
            ss+=g[x][i];x=f[x][i];
        }
        ll res=s[y]-s[x-1];
        if(a[y]<0)res-=a[y];
        if(a[x]<0&&x!=y)res-=a[x];
        ss+=res/k;
        cout<<ss<<'\n';
    }
	return 0;
}
```
