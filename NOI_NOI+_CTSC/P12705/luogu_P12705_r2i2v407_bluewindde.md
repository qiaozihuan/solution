一张图存在四元环，等价于在邻接矩阵上，存在两点对应的两行的交的大小大于 $1$。对邻接矩阵上一个点修改只会影响 $O(n)$ 个点对的上述交集大小，所以修改可以直接维护。只需要在初始情况下维护出任两行的交集大小，但是这太难了。有结论：如果 $\sum\limits_{u = 1}^n \binom{\operatorname{deg}_u}2 > \binom n 2$，则图中必定存在四元环。证明考虑尽量使得图中不存在两行的交集大小等于二，也就是每个点的每一对与它连接的点在邻接矩阵上占的位置都不同，这样不同的位置只有 $\binom n 2$ 个。所以只需要在上述结论的条件第一次不成立时处理任两行的交集大小，暴力枚举点对即可。

时间复杂度 $O(n^2 + nq)$。

```cpp
#include<iostream>
#include<vector>
#include<string>
#include<bitset>

using namespace std;

int n,q;
bitset<10005>a[10005];

bool inited;
int sum,cnt;
int b[10005][10005];

signed main(){
    ios::sync_with_stdio(false);
    cin.tie(0);
    cin>>n>>q;
    int sum=0;
    for(int i=1;i<=n;++i){
        string s;
        cin>>s;
        for(int j=0;j<n;++j)
            if(((s[j>>2]-'0')>>(j&3))&1)
                a[i].set(j+1);
        sum+=a[i].count()*(a[i].count()-1)/2;
    }
    while(q--){
        int u,v;
        cin>>u>>v;
        if(u>v)
            swap(u,v);
        sum-=a[u].count()*(a[u].count()-1)/2;
        sum-=a[v].count()*(a[v].count()-1)/2;
        a[u].flip(v);
        a[v].flip(u);
        sum+=a[u].count()*(a[u].count()-1)/2;
        sum+=a[v].count()*(a[v].count()-1)/2;
        if(inited){
            if(a[u][v]){
                for(int i=1;i<u;++i)
                    if(a[i][v])
                        if(++b[i][u]==2)
                            ++cnt;
                for(int i=u+1;i<=n;++i)
                    if(a[i][v])
                        if(++b[u][i]==2)
                            ++cnt;
                for(int i=1;i<v;++i)
                    if(a[i][u])
                        if(++b[i][v]==2)
                            ++cnt;
                for(int i=v+1;i<=n;++i)
                    if(a[i][u])
                        if(++b[v][i]==2)
                            ++cnt;
            }else{
                for(int i=1;i<u;++i)
                    if(a[i][v])
                        if(b[i][u]--==2)
                            --cnt;
                for(int i=u+1;i<=n;++i)
                    if(a[i][v])
                        if(b[u][i]--==2)
                            --cnt;
                for(int i=1;i<v;++i)
                    if(a[i][u])
                        if(b[i][v]--==2)
                            cnt--;
                for(int i=v+1;i<=n;++i)
                    if(a[i][u])
                        if(b[v][i]--==2)
                            cnt--;
            }
        }else if(sum<=n*(n-1)/2){
            for(int i=1;i<=n;++i){
                vector<int>vec;
                for(int j=1;j<=n;++j)
                    if(a[i][j])
                        vec.push_back(j);
                for(auto u:vec)
                    for(auto v:vec)
                        if(u<v)
                            if(++b[u][v]==2)
                                ++cnt;
            }
            inited=true;
        }
        if(inited){
            if(cnt)
                cout<<"Yes\n";
            else
                cout<<"No\n";
        }else
            cout<<"Yes\n";
    }
    return 0;
}
```
