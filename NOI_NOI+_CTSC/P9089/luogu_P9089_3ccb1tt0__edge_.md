来种实现简单的 $O(n)$。

容易发现可以将后缀插到哈希表内。

容易发现 $f_i$ 如果设成以 $i$ 结尾的合法串的个数，然后 $f_i = \sum f_j$ 同时 $[j,i]$ 为合法的，以及 $f_j$ 需要清空。

容易发现清空只会发生一次，所以用链表维护即可。

```cpp
#include <bits/stdc++.h>
#define int long long 
#define ull unsigned long long
#define pb push_back
using namespace std;
const int INF=1e6+5;
const int Mod=1e9+7;
const int base=233;
const int Mod3=1e6+7;
struct Ha{
    vector < pair<ull,int> > ha[Mod3+5];
    void insert(ull x,int y) {
        pair<ull,int> it={x,y};
        int xx=x%Mod3;
        for (auto i:ha[xx])
            if (i==it) return ;
        ha[xx].pb(it);
        return ;    
    }
    int query(ull x,int y) {
        pair<ull,int> it={x,y};
        int xx=x%Mod3;
        for (auto i:ha[xx])
            if (i==it) return 1;
        return 0;   
    }
}T1;
string s1[INF];
int n,id,hash1[INF],ba1[INF],f[INF],sum[INF],L[INF],R[INF];
ull hash2[INF],ba2[INF];
int Get1(int l,int r) {return (hash1[r]-hash1[l-1]*ba1[r-l+1]%Mod+Mod)%Mod;}
ull Get2(int l,int r) {return (hash2[r]-hash2[l-1]*ba2[r-l+1]);}
void del(int x) {
    L[R[x]]=L[x];
    R[L[x]]=R[x];
}
signed main()
{
    ios::sync_with_stdio(false);
    cin>>n;int sum3=0;
    for (int i=1;i<=n;i++) {
        cin>>s1[i];
        sum3=max(sum3,(int)s1[i].size());
    }
    ba2[0]=1;
    for (int i=1;i<=sum3;i++) ba2[i]=ba2[i-1]*base;
    ba1[0]=1;
    for (int i=1;i<=sum3;i++) ba1[i]=ba1[i-1]*base%Mod;
    for (int i=1;i<=n;i++) {
        int len=s1[i].size();
        s1[i]=" "+s1[i];
        for (int j=1;j<=len;j++) {
            hash1[j]=(hash1[j-1]*base+s1[i][j])%Mod;
            hash2[j]=(hash2[j-1]*base+s1[i][j]);
        }
        for (int j=1;j<=len;j++)
            T1.insert(Get2(j,len),Get1(j,len));
    }
    int res=0;
    for (int i=1;i<=n;i++) {
        int len=s1[i].size()-1;
        for (int j=1;j<=len;j++) {
            hash1[j]=(hash1[j-1]*base+s1[i][j])%Mod;
            hash2[j]=(hash2[j-1]*base+s1[i][j]);
        }
        for (int j=1;j<=len;j++)
            L[j]=j-1,R[j]=j+1;
        f[0]=1;
        int la=1;
        for (int j=1;j<=len;j++) {
            f[j]=1;
            for (int k=j;k>=1;k=L[k]) {
                if (T1.query(Get2(k,j),Get1(k,j))) {
                    f[j]+=f[k-1],del(k);
                }
                else break;
            }
            res+=f[j]-1;
        }
    }
    cout<<res<<"\n";
    return 0;
}
```
