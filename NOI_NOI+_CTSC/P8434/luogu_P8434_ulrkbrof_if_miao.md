### 题意

对于集合 $A$，定义 $f(A)$ 为 $A$ 中所有元素 $x$，满足 $A$ 中不存在一个元素 $y\ne x$ 使得 $x\ \text{or}\ y=y$。人话就是二进制下没有数是它的超集。

问有多少种划分序列 $a$ 的方式使得每一段中的元素组成的不重集合 $S$ 的 $f(S)$ 相等。

$n\le3\times10^6,V\le2\times10^6$，$V$ 是值域。

### 题解

这啥题。

在全序列合法的数无论怎么分都合法，故一定要出现在所有段中，记这些数构成集合 $T$。求这些数的话你直接做一遍 SOSDP 看它的超集里面存不存在元素即可。

在全序列不合法的数由于上面的条件，无论怎么分都不会出现在答案集合中，所以你不用考虑。

然后限制变成每一段都要包含 $T$ 中所有元素，记一下每个数最后一次出现的位置取 $\min$ 转移即可。

因为最后一次出现的位置也即最右边的合法左端点不降所以 dp 复杂度容易做到线性，不过没啥用就是了。

代码中为了方便合并了 dp 数组和前缀和数组。

```cpp
#include <bits/stdc++.h>
#define lint __int128
#define int long long
#define fi first
#define se second
#define Il inline
#define vec vector
#define pb push_back
#define IT ::iterator
#define p_q priority_queue

using namespace std;
typedef pair<int,int> pii;
typedef long long ll;
typedef unsigned long long ull;
typedef double db;
const int N=3e6,M=(1<<21),mod=1e9+7;
const db eps=1e-9;

mt19937 rnd(time(0));
Il int rint(int l,int r){
    return rnd()%(r-l+1)+l;
}

// bool P1;

int n,a[N+5],f[N+5],g[M+5],vis[N+5],ps[M+5];

// bool P2;

signed main(){
    freopen("zsq.in","r",stdin);
    freopen("zsq.out","w",stdout);
    ios::sync_with_stdio(0);cin.tie(0);cout.tie(0);
    // cout<<abs((&P1)-(&P2))/1024;return 0;
    cin>>n;
    for(int i=1;i<=n;i++){
        cin>>a[i],g[a[i]]=a[i];
    }
    for(int j=0;j<21;j++){
        for(int i=0;i<M;i++){
            if((i>>j)&1)continue;
            g[i]=max(g[i],g[i^(1<<j)]);
        }
    }
    f[0]=1;
    for(int i=0;i<M;i++){
        if(g[i]==i){
            vis[0]++;
        }
    }
    for(int i=1,mn=0;i<=n;i++){
        if(g[a[i]]==a[i]){
            vis[ps[a[i]]]--,vis[ps[a[i]]=i]++;
            while(!vis[mn]){
                mn++;
            }
        }
        if(mn){
            f[i]=f[mn-1];
        }
        f[i]=(f[i]+f[i-1])%mod;
    }
    cout<<(f[n]-f[n-1]+mod)%mod;
    return 0;
}
```
