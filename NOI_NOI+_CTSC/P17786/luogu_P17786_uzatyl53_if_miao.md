::::info[闲话]

感觉拿这个题作为退役前最后一篇题解很合适啊。~~因为侑真的很可爱。~~

《终将成为你》是一部非常非常优秀的作品！一定一定要去看！希望大家都能喜欢！
::::

### 题意

[P17786](https://www.luogu.com.cn/problem/P17786)。~~似乎没有什么更简要的题意了~~。

### 题解

首先这个 $(|s_i|+\sum\limits_{x\in s_i}val_x)$ 非常的没道理啊，把所有点的 $val$ 加一就变成了对每一个链的权值和求积。

然后比较典了。根据乘法原理，若干个集合的元素和的积等价于在每个集合内选一个元素求积，所有情况求和。

考虑 dp。设 $f_{i,j,k}$ 表示考虑到前 $i$ 个数，存在 $j$ 条选好元素的链和 $k$ 条没有选好元素的链。

尝试转移。发现新开一条链的转移需要把一个点 $i$ 放在 **存在重儿子且这个重儿子不为 $i$** 的链上，也就是说这个链一定要在之后的 dp 上至少被转移一次。说人话就是这个链尾存在一个比 $i$ 大的儿子要在 $i$ 之后被插入。

所以修改 dp 的定义。设 $f_{i,j,k}$ 表示考虑到前 $i$ 个数，存在 $j$ 条选好元素的 **链尾还有未确定的儿子** 的链和 $k$ 条没有选好元素的 **链尾还有未确定的儿子** 的链。容易看出此时的答案即为 $f_{n,0,0}$。

再次尝试转移：

点 $i$ 是新链的链头：

- 这个点没有儿子即作为叶子。这个点必须被选。$f_{i,j,k}\leftarrow f_{i-1,j,k}\times(j+k)\times val_i$。
- 可以不作为叶子且作为这条链的被选元素。$f_{i,j,k}\leftarrow f_{i-1,j-1,k}\times (j-1+k)\times val_i$。
- 可以不作为叶子且不作为这条链的被选元素。$f_{i,j,k}\leftarrow f_{i-1,j,k-1}\times(j+k-1)\times val_i$。

点 $i$ 填在一个被选好元素的链尾：

- 作为一个叶子。$f_{i,j,k}\leftarrow f_{i-1,j+1,k}\times(j+1)$。
- 不作为一个叶子。$f_{i,j,k}\leftarrow f_{i-1,j,k}\times j$。

点 $i$ 填在一个未选好元素的链尾：

- 作为一个叶子，由于这条链在这里就结束了所以这个点必须被选。$f_{i,j,k}\leftarrow f_{i-1,j,k+1}\times(k+1)\times val_i$。
- 不作为叶子且不作为这条链的被选元素。$f_{i,j,k}\leftarrow f_{i-1,j,k}\times k$。
- 不作为叶子但作为这条链的被选元素。$f_{i,j,k}\leftarrow f_{i-1,j-1,k+1}\times(k+1)\times val_i$。

为什么这个转移是这样的，是因为一个点如果不作为这条链的开头那它就是它父亲的儿子里面的最大值，所以它的父亲在转移它之后就不会再添加任何儿子了，于是每次转移时只有链的链尾是可以插儿子的。

### code

复杂度容易看出是 $O(n^3)$ 的。

有一点点卡常，内层循环开到 $n$ 会 TLE。

```cpp
#include <bits/stdc++.h>
#define lint __int128
// #define int long long
#define Il inline
#define fi first
#define se second
#define vec vector
#define pb push_back
#define IT ::iterator
#define p_q priority_queue

using namespace std;
typedef long long ll;
typedef unsigned long long ull;
typedef pair<int,int> pii;
typedef double db;
const int N=500,mod=998244353;
const db eps=1e-9;

mt19937_64 rnd(time(0));
Il int rint(int l,int r){
    return rnd()%(r-l+1)+l;
}

// bool P1;

int n,a[N+5],f[2][N+5][N+5],z=0;

// bool P2;

signed main(){
    ios::sync_with_stdio(0);cin.tie(0);cout.tie(0);
    // cout<<abs((&P1)-(&P2))/1024/1024;return 0;
    cin>>n;
    for(int i=1;i<=n;i++){
        cin>>a[i],a[i]++;
    }
    f[1][0][0]=f[1][1][0]=a[1],f[1][0][1]=1;
    for(int i=2;i<=n;i++,z^=1){
        for(int j=0;j<=i;j++){
            for(int k=0;j+k<=i;k++){
                //作为新链链头
                f[z][j][k]=1ll*f[z^1][j][k]*a[i]%mod*(j+k)%mod;
                if(j){
                    f[z][j][k]=(1ll*f[z][j][k]+1ll*f[z^1][j-1][k]*a[i]%mod*(j-1+k)%mod)%mod;
                }
                if(k){
                    f[z][j][k]=(1ll*f[z][j][k]+1ll*f[z^1][j][k-1]*(j+k-1)%mod)%mod;
                }
                //接在已经选好的链下面
                f[z][j][k]=(1ll*f[z][j][k]+1ll*f[z^1][j+1][k]*(j+1)%mod)%mod;
                f[z][j][k]=(1ll*f[z][j][k]+1ll*f[z^1][j][k]*j%mod)%mod;
                //接在还没选好的链下面
                f[z][j][k]=(1ll*f[z][j][k]+1ll*f[z^1][j][k+1]*(k+1)%mod*a[i]%mod)%mod;
                f[z][j][k]=(1ll*f[z][j][k]+1ll*f[z^1][j][k]*k%mod)%mod;
                if(j){
                    f[z][j][k]=(1ll*f[z][j][k]+1ll*f[z^1][j-1][k+1]*(k+1)%mod*a[i]%mod)%mod;
                }
                // cout<<i<<' '<<j<<' '<<k<<' '<<f[z][j][k]<<'\n';
            }
        }
    }
    cout<<f[z^1][0][0];
    return 0;
}
```

::::info[闲话]
『喜欢就是相信你会一直是我喜欢的样子。我想，喜欢更多的是一种信赖吧。』

可惜我已经不再喜欢也不再相信 OI 了。

但还是希望看到这篇题解的各位，无论结果如何，都不会后悔选择 OI 的那个自己！

祝大家前程似锦。

~~有生之年能看到终将第二季吗。~~
::::
