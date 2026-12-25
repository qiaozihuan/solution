为了方便，设 $T_i=\sum^i_{k=1} t_k$，$dp_i$ 为第 $i$ 辆车的开始制作时间，那么这一辆车在任意一个工人的完成时间一定要比上一辆车在下一个工人的完成时间要晚，题目转变为让下列不等式始终成立。

$$
dp_i+T_{j-1} \times f_i \ge dp_{i-1}+T_j \times f_{i-1}
$$

其中 $j \in [1,n]$。

暴力肯定不行，考虑移项，得下式。

$$
dp_i \ge dp_{i-1}+T_j \times f_{i-1}-T_{j-1} \times f_i
$$

$$
dp_i = dp_{i-1}+\max\{ T_j \times f_{i-1}-T_{j-1} \times f_i\}
$$

注意到 $\max$ 似乎可以用斜率优化，于是将 $f_{i-1}$ 提取出来，那就变成了 $f_{i-1} \times \max\{ T_j -T_{j-1} \times \frac{f_i}{f_{i-1}}\}$，斜率式子为 $y=xk+b$，令 $y=T_j$，$x=T_{j-1}$，$k=\frac{f_i}{f_{i-1}}$，求 $b=y-xk$ 的最大值，就可以套斜率优化了，因为 $k$ 不具有单调性，于是考虑二分找出最优的 $j$ 即可。

时间复杂度 $O(n \log n)$。

# AC Code

```cpp line-numbers
#include <bits/stdc++.h>
using namespace std;
#define ll long long 

const int N=1e5;

ll n,m,t[N+5],f[N+5],l;
ll dp[N+5];
ll H=1,T=1,q[N+5];

ll X(ll x){
    return t[x-1];
}

ll Y(ll x){
    return t[x];
}

ll Ye(ll x,ll y){
    return Y(y)-Y(x);
}

ll Xe(ll x,ll y){
    return X(y)-X(x);
}

ll query(ll x){
    if(H==T)return q[T]; 
    ll ans=T;
    ll L=H,R=T;
    while(L<=R){
        ll mid=(L+R)/2;
        if(Ye(q[mid],q[mid+1])*f[x-1]<=Xe(q[mid],q[mid+1])*f[x]){//注意精度问题
            R=mid-1;
            ans=mid;
        }   
        else {
            L=mid+1;
        }
    }
    return q[ans];
}

int main(){

    cin>>n>>m;
    for(int i=1;i<=n;i++){
        cin>>t[i];
        t[i]+=t[i-1];
    }

	for(int i=1;i<=m;i++){
		cin>>f[i];
	}

	for(int i=1;i<=n;i++){
		while(H<T && Ye(q[T-1],q[T])*Xe(q[T],i)<Xe(q[T-1],q[T])*Ye(q[T],i)) //注意精度问题
            T--;
        q[++T]=i;
	}

    for(int i=2;i<=m;i++){
        ll j=query(i);
        dp[i]=dp[i-1]+t[j]*f[i-1]-t[j-1]*f[i];
    }
    cout<<dp[m]+t[n]*f[m];
    
	return 0;
}
```
