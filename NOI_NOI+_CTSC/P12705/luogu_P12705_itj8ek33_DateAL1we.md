有四元环的充要条件是存在一组 $(u,v)$ 使得与 $u,v$ 均有边的点至少有两个。

考虑维护 $b_{u,v}$ 表示与 $u,v$ 均有边的点的个数。那么图中有四元环等价于存在一个 $b_{u,v}≥2$ 。对于每次操作，$O(n)$ 修改 $b$ 数组是简单的。问题在于初始化 $b$ 数组的复杂度是 $O(\sum deg^2)$ 的，显然难以接受。

我们考虑拆一下每个点带来的贡献，可以发现：当 $\sum\binom{deg}{2} > \binom{n}{2}$ 时，一定存在一个 $b_{u,v}≥2$ ，即一定存在四元环。

那么知道了这件事有啥用？我们只需要等 $\sum\binom{deg}{2} ≤ \binom{n}{2}$ 时，再去初始化 $b$ 数组即可。在这之前的询问全部都有解。这样复杂度就降到了 $O(n^2)$，总复杂度为 $O(n^2+nq)$。这里贴下代码（写得有点史）。

```cpp
#include<bits/stdc++.h>
using namespace std;
const int N=1e4+5;
string s;
int n,q,sum,cnt,b[N][N],flag;
vector<int> vec;
bitset<N> a[N];
inline int deg(int u){int x=a[u].count();return (x*(x-1))>>1;}
signed main() {
    ios::sync_with_stdio(false);
    cin.tie(0);
    cout.tie(0);
    cin>>n>>q;
    for(int i=1;i<=n;i++){
        cin>>s;
        for(int j=0;j<n;j++)
            if(((s[j>>2]-'0')>>(j&3))&1) a[i][j+1]=1;
        sum+=deg(i);
    }
    while(q--){
        int u,v;cin>>u>>v;
        if(u>v) swap(u,v);
        sum-=deg(u)+deg(v);
        a[u].flip(v),a[v].flip(u);
        sum+=deg(u)+deg(v);
        if(flag){
            if(a[u][v]){
                for(int i=1;i<u;i++)
                    if(a[i][v]) if(++b[i][u]==2) ++cnt;
                for(int i=u+1;i<=n;i++)
                    if(a[i][v]) if(++b[u][i]==2) ++cnt;
                for(int i=1;i<v;i++)
                    if(a[i][u]) if(++b[i][v]==2) ++cnt;
                for(int i=v+1;i<=n;i++)
                    if(a[i][u]) if(++b[v][i]==2) ++cnt;
            }
			else{
                for(int i=1;i<u;i++)
                    if(a[i][v]) if(b[i][u]--==2) --cnt;
                for(int i=u+1;i<=n;i++)
                    if(a[i][v]) if(b[u][i]--==2) --cnt;
                for(int i=1;i<v;i++)
                    if(a[i][u]) if(b[i][v]--==2) --cnt;
                for(int i=v+1;i<=n;i++)
                    if(a[i][u]) if(b[v][i]--==2) --cnt;
            }
        }
		else if(sum<=n*(n-1)/2){
            for(int i=1;i<=n;i++){
                vec.clear();
                for(int j=1;j<=n;j++)
                    if(a[i][j]) vec.push_back(j);
                for(auto u:vec)for(auto v:vec)
                    if(u<v) if(++b[u][v]==2) ++cnt;
            }
            flag=1;
        }
        if(flag) cout<<(cnt?"Yes\n":"No\n");
		else cout<<"Yes\n";
    }
    return 0;
}
```

好了题解结束，谢谢观看。
