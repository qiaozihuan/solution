考虑对 $m$ 分块，每次维护一个 $f_{i,j}$ 表示第 $i$ 个国家经过第 $i$ 个块后能到达哪个国家，那么使用 `std::map` 来记录桥。对于每一次修改先通过从 $a,a+1$ 开始，从 $b$ 开始一直反向推到 $b$ 所属的块首，表示推出最开始能到达的国家，为 $s,t$。那么就可以互换 $f_{s,k}$ 与 $f_{t,k}$ 表示这两个位置可以互相交换到达了。$k$ 即为 $b$ 所在的块编号。那么对于查询就可以直接一直迭代 $f_{a,i}$ 即可。初始化 $f_{i,j}=i$。

```cpp
#include<bits/stdc++.h>
#define rep(i,a,b) for(int i=(a);i<=(b);++i)
using namespace std;
typedef long long ll;
const ll MAXN=1e5+5;
const ll MAXK=320;
ll n,m,Q;
ll f[MAXN][MAXK];
map<ll,ll>bg[MAXN];
int main(){
	ios::sync_with_stdio(false);
	cin.tie(0);cout.tie(0);
    cin>>n>>m>>Q;
    ll lb=sqrt(m);
    rep(i,1,n){
        rep(j,0,m/lb){
            f[i][j]=i;
        }
    }
    while(Q--){
        ll op,a,b;
        cin>>op>>a;
        if(op==2){
            rep(i,0,m/lb){
                a=f[a][i];
            }
            cout<<a<<"\n";
            continue;
        }
        cin>>b;
        ll id=b/lb;
        ll s=a,t=a+1;
        for(int i=b;i>=id*lb;--i){
            if(bg[s].count(i)){
                s=bg[s][i];
            }
            if(bg[t].count(i)){
                t=bg[t][i];
            }
        }
        swap(f[s][id],f[t][id]);
        bg[a][b]=a+1;
        bg[a+1][b]=a;
    }
	return 0;
}
```
