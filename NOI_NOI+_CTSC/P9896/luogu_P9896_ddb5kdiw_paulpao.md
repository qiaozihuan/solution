:::info[Hint1]
原题要求的“半环图”本质上就是一堆链。本题 $O(\sum n)$ 可以接受，所以我们枚举链的数量。
:::
:::info[Hint2]
如果有 $k$ 条链，那么会有 $2k$ 个点度数为 $1$ ，由于 $\sum d(u)=2m$，因此有 $m-k$ 个点度数 为 $2$，剩下的点度数为 $0$。
:::
:::info[Hint3]
分三步走。

1. 钦定 $2k$ 个点作为链的两端，方法数为 $\binom{n}{2k}$。再选 $m-k$ 个中间点，方法数为 $\binom{n-2k}{m-k}$。
2. 计算其配对方法数。
3. 计算度数为 $1$ 的点的分配方法。
:::
:::success[Solution]
第二部分算法：我们先确定一个顺序，选 $k$ 个点出来作为链头 $\binom{2k}{k}$，然后生成一个全排列 $k!$ 作为链尾的排列，那么让链头和链尾排列对应上，就构造出了一种方案。

但是请注意！链头链尾的顺序是我们自己定出来的，实际上并不存在，例如 $u$ 链头 $v$ 链尾和 $v$ 链头 $u$ 链尾其实是一种情况，但是被我们视作了两种情况。这样重算了 $k$ 次。我们要把 $2^k$ 个重算情况去掉。

方案数是 $\frac{\binom{2k}{k}k!}{2^k}$。

第三部分算法：如果点之间互不区分，那么就是经典的不定方程 $\sum_{i=1}^k a_i=m-k$。方案数是 $\binom{k+m-k-1}{k-1}$ 即 $\binom{m-1}{k-1}$。

但是点之间是互相区分的，那么乘上排列 $(m-k)!$ 即可。

综合一下，答案即为 $\sum_{k=1}^{[\frac{n}{2}]} \binom{n}{2k}\binom{n-m+k}{m-k}\frac{\binom{2k}{k}k!}{2^k}\binom{m-1}{k-1}(m-k)!$。

另外特判一些特殊情况。
:::
:::success[Code]
```cpp
#include<iostream>
#include<cstdio>
#include<queue>
#include<vector>
#define int long long
using namespace std;
const int N=1e5+5;
const int mod=1e9+7,inv2=(mod+1)/2;
int ksm(int a,int b){
	int ans=1;
	while(b){
		if(b%2){
			b--;
			ans*=a;
			ans%=mod;
		}
		b/=2;
		a*=a;
		a%=mod;
	}
	return ans;
}
int jc[N],jcn[N];
void ini(){
	jc[0]=1;
	jcn[0]=1;
	for(int i=1;i<=N-2;i++){
		jc[i]=jc[i-1]*i;
		jc[i]%=mod;
		jcn[i]=ksm(jc[i],mod-2);
	}

}
int C(int a,int b){
    if(b<0) return 0;
    if(b>a) return 0;
	return jc[a]*jcn[b]%mod*jcn[a-b]%mod;
}
signed main(){
    ini();
    int T;
    cin>>T;
    while(T--){
        int n,m;
        cin>>n>>m;
        if(m>n) cout<<0<<endl;
        else if(m==0) cout<<1<<endl;
        else if(m==n) cout<<jc[n-1]*inv2%mod<<endl;
        else{
            int ans=0;
            for(int k=1;k<=min(n/2,min(m,n-m));k++){
                ans+=C(n,2*k)*C(n-2*k,m-k)%mod*jc[k]%mod*C(2*k,k)%mod*ksm(inv2,k)%mod*C(m-1,k-1)%mod*jc[m-k]%mod;
                ans%=mod;
            }
            cout<<ans<<endl;
        }
    }
    return 0;
}
```
:::
