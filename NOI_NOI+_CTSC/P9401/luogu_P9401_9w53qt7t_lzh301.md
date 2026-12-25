## Solution
首先可以全选 $b_i$，这样可以得到一个答案。

否则你一定会选择至少一个 $a_i$，那么答案会被限制在 $[1,\max a_i]$。

考虑到如果你不选 $a_i$，就一定要选 $b_i$。

记 $c_x=\gcd_{a_i=x}b_i$ 那么可以得到一个做法，假设答案为 $d$，判定是否可行：

对于任意的 $k$，如果 $\gcd_{kd<i<(k+1)d}c_i$ 是 $d$ 的倍数，那么 $d$ 就是可行的。
区间静态 $\gcd$，考虑使用 ST 表，做到单次 $O(\log a)$ 的区间查询。

由于调和级数 $\sum\dfrac{n}{i}=O(n\log n)$ 综上，我们得到了一个 $O(n\log n\log a)$ 的做法，可以通过本题。

## Code

```cpp
#include<bits/stdc++.h>
#define int unsigned long long
#define maxn 500005
#define val 20
#define rg register
using namespace std;
int x,n,tmp,eco,ans,t;
int mem[maxn],a[maxn],s[val][maxn];
inline int gcd(int a, int b) {
    if(a==0)return b;
    if(b==0)return a;
    int shift=0;
    while(((a|b)&1)==0){ 
        a>>=1;
        b>>=1;
        shift++;
    }
    while((a&1)==0)a>>=1;
    do{
        while((b&1)==0)b>>=1;
        if(a>b)swap(a,b);
        b-=a;
    }while(b!=0);
    return a<<shift;
}
inline void process(const int&l,const int&r){
	t=mem[r-l];
	eco=gcd(eco,s[t][l]);
	eco=gcd(eco,s[t][r-(1<<t)+1]);
}
signed main(){
	ios::sync_with_stdio(0);cin.tie(0);cout.tie(0);
	cin>>n;
	for(rg int i=1;i<=n;i++){
		cin>>x>>tmp;
		a[x]=gcd(a[x],tmp);ans=gcd(ans,tmp);
	}
	for(rg int i=2;i<=500000;i++)mem[i]=mem[i>>1]+1;
	for(rg int i=1;i<=500000;i++)s[0][i]=a[i];
	for(rg int i=1;i<=18;i++)
	for(rg int j=1;j<=500000;j++){
		if(j+(1<<i-1)<=500000)s[i][j]=gcd(s[i-1][j],s[i-1][j+(1<<i-1)]);
		else s[i][j]=s[i-1][j];
	}
	for(rg int i=500000;i>ans;i--){
		eco=0;process(1,i-1);
		if(500000%i)process(500000/i*i+1,500000);
		for(int j=2;i*j<=500000&&(!(eco%i));j++)process(i*(j-1)+1,i*j-1);
		if(!(eco%i)){cout<<i<<"\n";return 0;}
	}
	cout<<ans<<"\n";
	return 0;
}
```
