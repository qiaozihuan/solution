首先记录双指针每个点向左向右能飞的最远点，分别记作 $l_i,r_i$。

接着我们发现一个事情：两个点之间最短路恰好两条就是只有一个点不同，总共算上前后相同的会有四个点。

我们可以枚举四个点中最左边的，则两个不同中转点一定是 $r_i,r_{i-1}$，可能的最右边点是 $(r_{r_i-2},r_{r_i-1}]$。

最左边点(记为 $i$)能带来的贡献是所有向右跳只有一条路径能到它的点数，记作 $L_i$，最右边点的贡献是 $(r_{r_i-2},r_{r_i-1})$ 中的点数加上所有向左跳只有一条路径能到 $r_{r_i-1}$ 的点数，记作 $R_i$。

那么答案就是贡献乘起来……吗？

我们这样算会发现算多了，仔细思考会发现，当 $r_{i-1}>=r_i-1$ 是，$L_i$ 个贡献中除了 $i$ 都会经 $i-1$ 中转有别的路线，左边贡献由 $L_i$ 变成 $1$。

可答案依旧偏大，继续深入思考会发现当 $r_{r_i}>r_{r_i-1}$ 时，所有在 $r_{r_i-1}$ 右边的点都可以通过 $r_{r_i}$ 中转以获得超过两条路径，此时右边贡献变为 $(r_{r_i-2},r_{r_i-1}]$ 中点的个数。

然后就过了，时间复杂度 $\Omicron(n)$。

附上恶臭的回忆代码。
```cpp
#include<bits/stdc++.h>
using namespace std;
inline long long read(){
	long long x=0;
	bool f=0;
	char c=getchar();
	while((c<'0'||c>'9')&&c!='-')c=getchar();
	if(c=='-'){
		f=1;
		c=getchar();
	}
	while(c>='0'&&c<='9'){
		x=(x<<1)+(x<<3)+c-'0';
		c=getchar();
	}
	return f?-x:x;
}
long long T,n,d,X[2000005],l[2000005],r[2000005],L[2000005],R[2000005],ans;
int main(){
	T=read();
	T=read();
	while(T--){
		n=read();
		d=read();
		for(int i=1;i<=n;i++){
			X[i]=read();
			l[i]=r[i]=i;
			L[i]=R[i]=1;
		}
		for(int i=1,j=1;i<=n;i++){
			while(X[i]-X[j]>d)j++;
			l[i]=j;
		}
		for(int i=n,j=n;i>=1;i--){
			while(X[j]-X[i]>d)j--;
			r[i]=j;
		}
		for(int i=1;i<n;i++){
			int t=l[i];
			if(t==i)continue;
			int num=l[i+1]-l[i];
			if(!num)continue;
			L[i]=L[l[i]]+num;
		}
		for(int i=n;i>1;i--){
			int t=r[i];
			if(t==i)continue;
			int num=r[i]-r[i-1];
			if(!num)continue;
			R[i]=R[r[i]]+num;
		}
		ans=0;
		for(int i=1;i<=n-3;i++){
			int t=r[i];
			if(t-i<2)continue;
			int rr=r[t-1],ll=r[t-2];
			if(ll==rr)continue;
			if(i!=1&&r[i-1]>=t-1&&r[t]>rr){
				ans+=rr-ll;
				continue;
			}
			if(i!=1&&r[i-1]>=t-1){
				ans+=rr-ll-1+R[rr];
				continue;
			}
			if(r[t]>rr){
				ans+=L[i]*(rr-ll);
				continue;
			}
			ans+=L[i]*(rr-ll-1+R[rr]);
		}
		printf("%lld\n",ans);
	}
	return 0;
}

```
