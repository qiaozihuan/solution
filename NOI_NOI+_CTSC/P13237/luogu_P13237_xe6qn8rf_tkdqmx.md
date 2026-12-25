题意：初始有一个长度为 $m$ 的全 $0$ 序列 $a$，你可以任意排列 $n$ 个长度为 $m$ 序列的 $b_1,b_2,\cdots b_n$，然后依次对于 $i\in[1,n]$，对 $j\in[1,m]$ 执行 $a_j\gets \max(0,a_j+b_{i,j})$，求最后 $\sum a_j$ 的最大值。

考虑到当 $a_j+b_{i,j}\geq 0$ 时执行 $a_j\gets 0$ 相比执行 $a_j\gets a_j+b_{i,j}$ 一定不优，所以可以弱化题目限制为每次执行 $a_j\gets a_j+b_{i,j}$ 后可以选择是否执行 $a_j\gets 0$。注意到若对于同一个 $j$ 执行多次 $a_j\gets 0$ 只有最后一次有效，所以可以限制对于每个 $a_j$ 最多只能执行一次 $a_j\gets 0$。

注意到 $m\leq 8$，考虑固定 $a_1,a_2,\cdots a_m$ 执行 $a_j\gets 0$ 的顺序，固定后每个 $b_i$ 都可以对任意一个前缀进行 $a_j\gets a_j+b_{i,j}$，所以直接 $O(m!)$ 枚举后对于每个 $b_i$ 选最优前缀贡献即可。

::::info[时间复杂度 $O(nm(m!))$，点此查看代码]
```cpp
#include<bits/stdc++.h>
using namespace std;
int n,m,ans,d[10],a[105][10];
void solve(){
    cin>>n>>m,iota(d,d+m,1),ans=0;
    for(int i=1;i<=n;i++)
        for(int j=1;j<=m;j++)
            cin>>a[i][j];
    do{
        int res=0;
        for(int i=1;i<=n;i++){
            int mx=0,sum=0;
            for(int j=0;j<m;j++){
                sum+=a[i][d[j]];
                mx=max(mx,sum);
            }
            res+=mx;
        }
        ans=max(ans,res);
    }while(next_permutation(d,d+m));
    return cout<<ans<<"\n",void();
}
signed main(){
	ios::sync_with_stdio(false);
    cin.tie(nullptr),cout.tie(nullptr);
    int t;cin>>t;for(int i=1;i<=t;i++)
    cout<<"Case #"<<i<<": ",solve();
}
```
::::
