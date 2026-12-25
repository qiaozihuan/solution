我们考虑这个题。就是你考虑一个重要的想法，我们可以构造一下让最后只有经过了状态 $1 \sim i$ 才能到达 $i+1$。我们理所当然的把 $M$ 取到上界 $n+1$。然后这样的话你考虑我们可以把 $n$ 定为成功态，$n+1$ 定为失败态，保证最后只到 $n$ 或 $n+1$。定义任意的位置都有 $f_{n} = n,f_{n+1} = n+1$。

那么我们考虑这样的话给某个位置的 $f(1) = n$ 显然可以贡献 $(n-1)!$ 是显然的。这样启示我们类似康托展开，就是对于这个数我们先比较 $(n-1)!$ 选一部分进入状态 $n$，然后剩余部分进入状态 $2$ 即可。然后你延续这个做法，每次选择一部分存入一部分丢掉，一个进入下一个状态。实现并不困难。

```cpp
#include <bits/stdc++.h>
using namespace std;

#define ll long long
const int N=20;
int ans[N][N];ll jc[N];
void work(){
    int n;
    cin>>n;ll k;cin>>k;
    if (n==1){
        if (k==0){cout<<2<<" "<<1<<endl;cout<<2<<" "<<2<<endl;}
        else{cout<<1<<" "<<1<<endl;cout<<1<<endl;}
        return;
    }
    cout<<n+1<<" "<<n<<endl;
    for(int i=1;i<n;i++){
        int j=n;
        for(;k>=jc[n-i];k-=jc[n-i],j--) ans[j][i]=n;
        for(;j;j--) ans[j][i]=n+1;
        if (k) ans[i][i]=i+1;
    }
    for(int i=1;i<=n;i++){
        for(int j=1;j<n;j++) cout<<ans[i][j]<<" ";
        cout<<n<<" "<<n+1<<endl;
    }
}
int main(){
    jc[0]=1;
    for(int i=1;i<=12;i++) jc[i]=jc[i-1]*i;
    int id,T;
    cin>>id>>T;
    while(T--) work();
    return 0;
}
```
