如果没有排序操作怎么做？

由于有异或操作，考虑按位处理。我们维护前缀和 $pre_{i,j}$ 表示前 $i$ 个数的第 $j$ 位之和。全局异或操作直接打 tag 就可以了，查询也是简单的。

如果有排序操作，数列肯定可以划分为两段，左边一段已经排序，右边一段按照原顺序。

先把区间求和改成前缀求和。

容易发现对 $[1,r]$ 求和的时候，如果 $[1,r]$ 都被包含在左边那一段，相当于求左边那一段前 $r$ 小的和。这个简单，01-Trie 可以处理；如果 $[1,r]$ 没有被左边的段完全包含，那用前缀和处理即可。

```cpp
#include <bits/stdc++.h>
using namespace std;
#define int long long
#define fr first
#define sc second
#define pii pair<int,int>
#define fo(i,l,r) for(int i=l;i<=r;i++)
#define ro(i,r,l) for(int i=r;i>=l;i--)
const int N=2e5+5,V=29;
int n,Q,a[N],pre[N][V+1],tag,tip,lstag;
namespace Trie{
    int son[N*(V+1)][2],cnt=1,c[N*(V+1)],sum[N*(V+1)][V+1];
    void insert(int x){
        int nw=1;
        c[1]++;
        fo(i,0,V){
            sum[1][i]+=(x&(1ll<<i));
            // cout<<(x&(1ll<<i))<<' ';
        }
        // cout<<'\n';
        ro(i,V,0){
            if (!son[nw][(x>>i)&1])
                son[nw][(x>>i)&1]=++cnt;
            nw=son[nw][(x>>i)&1];
            c[nw]++;
            fo(j,0,V)
                sum[nw][j]+=(x&(1ll<<j));
            // cout<<nw<<' ';
        }
        // cout<<'\n';
    }
    int query(int x){
        int nw=1,rs=0,v=0;
        // cout<<x<<'\n';
        ro(i,V,0){
            // cout<<nw<<' ';
            int op=(lstag>>i)&1;
            if (c[son[nw][op]]>=x){
                v+=(1ll<<i)*op;
                nw=son[nw][op];
            }
            else{
                v+=(1ll<<i)*(op^1);
                fo(j,0,V){
                    if ((tag>>j)&1)
                        rs+=c[son[nw][op]]*(1ll<<j)-sum[son[nw][op]][j];
                    else rs+=sum[son[nw][op]][j];
                    // cout<<sum[son[nw][op]][j]<<' ';
                }
                // cout<<'\n';
                x-=c[son[nw][op]];
                nw=son[nw][op^1];
            }
            // cout<<rs<<'\n';
        }
        rs+=(v^tag)*x;
        // cout<<rs<<'\n';
        return rs;
    }
}
using namespace Trie;
int queryrs(int x){
    if (x>=tip){
        int rs=0;
        fo(i,0,V){
            if ((tag>>i)&1)
                rs+=x*(1ll<<i)-pre[x][i];
            else rs+=pre[x][i];
        }
        return rs;
    }
    return query(x);
}
signed main(){
    ios::sync_with_stdio(0);
    cin.tie(0);
    cout.tie(0);
    cin>>n;
    fo(i,1,n){
        cin>>a[i];
        fo(j,0,V)
            pre[i][j]=pre[i-1][j]+(a[i]&(1ll<<j));
    }
    cin>>Q;
    while (Q--){
        int op;
        cin>>op;
        if (op==1){
            int x;
            cin>>x,x^=tag;
            a[++n]=x;
            fo(j,0,V)
                pre[n][j]=pre[n-1][j]+(x&(1ll<<j));
        }
        else if (op==2){
            int l,r;
            cin>>l>>r;
            cout<<queryrs(r)-queryrs(l-1)<<'\n';
        }
        else if (op==3){
            int x;
            cin>>x;
            tag^=x;
        }
        else{
            while (tip<n)
                insert(a[++tip]);
            lstag=tag;
        }
    }
    return 0;
}
```
