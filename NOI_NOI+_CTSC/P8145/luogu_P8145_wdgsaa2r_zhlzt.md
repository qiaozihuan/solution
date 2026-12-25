#### $\text{Subtask}\,1\sim3$

将序列 $s$ 视作下标 $v$ 从 $s_{1}$ 开始的 $m-1$ 步移动。

设 $dp_{i,j}$ 为 $v$ 初始为 $i$，移动 $j$ 步的方案数。

DP 之后，从前往后依次求出每一步，可以得到一个 $O(nm)$ 的做法。

#### $\text{Subtask}\, 4\sim 6$

在 $n\ge 3$ 时，相邻两步移动中必有一步有 $2$ 种选择，此时只需要 dp 最后 $\text{lim}=2\cdot \lceil \log_2 k\rceil+1$ 步，之前的可以贪心地向较小的移动。特判 $n\le 2$，时间复杂度 $O(n\log k+m)$。

注意到前边的贪心会在 $n$ 步以内陷入相邻下标的反复横跳，可以将时间复杂度降到 $O(n\log k)$。

#### $\text{Subtask}\, 7$

观察到 $j\le \text{lim}$ 相当小，且在 $1+j\le i \le n-j$ 时有 $dp_{i,j}=2^{j}$。

于是 dp 求出所有 $i\le j$ 的状态即可。时间复杂度 $O(n+\log^2 k)$。

洛谷当前最优解。

```cpp line-numbers 
#include<bits/stdc++.h>
using namespace std;
const int maxn=2e7+10,maxl=130;
const long long inf=3e18;
int a[maxn],pos[maxn],n,lim;
long long dp[maxl][maxl],yw[maxl],m,k;
bitset<20000010>vis;
inline int read(){
	int num=0; char ch=getchar();
	while(ch<'0' or ch>'9') ch=getchar();
	while(ch>='0' and ch<='9'){
		num=(num<<3)+(num<<1)+(ch^48);
		ch=getchar();
	}
	return num;
}
inline long long solve(int i,long long j){
	if(i<=j) return dp[i][j];
	else if(n-i+1<=j) return dp[n-i+1][j];
	else return yw[j];
}
int main(){
    cin>>n>>m>>k;
    for(int i=1;i<=n;i++) pos[a[i]=read()]=i,vis[i]=0;
    if(n==1){cout<<(m==1 and k==1?a[1]:-1)<<"\n";return 0;}
    if(n==2){
        if(k>2) cout<<"-1\n";
        else{
            if((a[1]>a[2])^(k==2)) swap(a[1],a[2]);
            cout<<unsigned(unsigned(m>>1)*(a[1]+a[2])+(m&1)*a[1])<<"\n";
        }
        return 0;
    }
    lim=2*log2(k);
    yw[0]=1;
    for(int i=1;i<=lim;i++) yw[i]=min(inf,yw[i-1]<<1);
	for(int i=min(n,lim);i>=1;i--) dp[i][0]=1;
    for(int t=1;t<=lim;t++){
		for(int i=min(n,t);i>=1;i--){
			dp[i][t]=min(inf,dp[i-1][t-1]+solve(i+1,t-1));
		}
	}
	a[0]=a[n+1]=1e9;
	int now=1;
	long long cur;
	unsigned ans=0;
	m--;
	if(m<lim){
        while(now<n and (cur=solve(pos[now],m))<k) k-=cur,++now;
    }
	now=pos[now];
	ans+=a[now];
	while(m>lim and !vis[now]){
		m--;
		vis[now]=1;
		if(a[now-1]<a[now+1]) --now;
		else ++now;
		ans+=a[now];
	}
	if(m>lim){
		if(a[now-1]>a[now+1]){
			ans+=unsigned((m-lim)>>1)*(a[now]+a[now+1])+((m-lim)&1)*a[now+1];
			now+=((m-lim)&1);
		} else {
			ans+=unsigned((m-lim)>>1)*(a[now]+a[now-1])+((m-lim)&1)*a[now-1];
			now-=((m-lim)&1);
		}
		m=lim;
	}
	if(solve(now,m)<k){cout<<"-1\n";return 0;}
	while(m--){
		if(a[now-1]<a[now+1]){
			if((cur=solve(now-1,m))<k) ans+=a[++now],k-=cur;
			else ans+=a[--now];
		} else {
			if((cur=solve(now+1,m))<k) ans+=a[--now],k-=cur;
			else ans+=a[++now];
		}
	}
	cout<<ans<<"\n";
    return 0;
}
```
