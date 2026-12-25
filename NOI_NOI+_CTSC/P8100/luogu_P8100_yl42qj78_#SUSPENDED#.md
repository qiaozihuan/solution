### 题面

### 思路
发现交换 $i,j$ 的条件是 $|i-j|=1,|a_i-a_j|=1$，稍稍想一下就知道，只要 $i+1$ 到 $j$ 的与 $i$ 奇偶性不同的数都可以和 $i$ 换，则 $j$ 可以和 $i$ 换。发现交换的两个数奇偶性不同，对于奇数、偶数分别的排列顺序没改变。

考虑 dp。

记录 $f_{i,j}$ 表示选了 $i$ 个奇数、$j$ 个偶数的合法种数。转移思路很简单，就是一个数 $i$ 可以贡献到他最前面到最后面能换的不同奇偶性的数，因为前面的数肯定要贡献到他上面，就只用管后面的，用 $O(n^2)$ 预处理就行了。

### 代码
```cpp
#include<bits/stdc++.h>
#define mod 1000000007 
#define int long long 
#define Maxn 5005 
using namespace std;
int a[Maxn],id[Maxn],suf[Maxn],f[Maxn][Maxn];
signed main()
{
    ios::sync_with_stdio(0);
    cin.tie(0);
    cout.tie(0);
    int t,n; cin>>t;
    while(t--) {
        cin>>n;
        memset(f,0,sizeof(f));
        vector<int> p,q,z;
        for(int i=1;i<=n;i++) {
            cin>>a[i];
            if(a[i] & 1)id[i] = q.size(),q.push_back(i);
            else id[i] = p.size(),p.push_back(i);
        }
        for(int i=1;i<=n;i++) {
            if(a[i] & 1)suf[i] = p.size();
            else suf[i] = q.size();
            for(int j=i+1;j<=n;j++)
            if((a[i] & 1) != (a[j] & 1)&&abs(a[i]-a[j]) > 1) {
                suf[i] = min(suf[i],id[j]); break;
            }
        } f[0][0] = 1;
        for(int i=0;i<=q.size();i++)
            for(int j=0;j<=p.size();j++) {
                if(i < q.size()&&j <= suf[q[i]])
                    f[i+1][j] = (f[i+1][j]+f[i][j])%mod;
                if(j < p.size()&&i <= suf[p[j]])
                    f[i][j+1] = (f[i][j+1]+f[i][j])%mod;
            } cout<<f[q.size()][p.size()]<<"\n";
    }
    return 0;
}
```
