1. 首先不考虑区间询问，对每个位置算贡献。

2. 对于位置 $i$，单调栈维护左边与右边第一个小于 $a_i$ 的位置 $L_i$ 和 $R_i$。

3. 位置 $i$ 作为最小值的贡献：
- 左端点选择：$i-L_i$。
- 右端点选择：$R_i - i$。
- 总贡献：$(i-L_i) \times (R_i-i) \times a_i$。

4. 设状态 $dp_i$ 表示整个序列以第 $i$ 个数为结尾的最小值之和。
- $dp_i=dp_{L_i}+a_i \times (i-L_i)$。

5. 对于询问 $[l,r]$，利用 RMQ 维护区间最小值 $mini$ 及下标 $pos$。

- 包含 $pos$：$a_{pos}\times(pos-l+1)\times(r-pos+1)$。

- 子段在 $pos$ 左侧：$(\sum\limits_{i=l}^{pos}DP_i)-DP_{pos}\times(pos-l)$

- 子段在 $pos$ 右侧：$(\sum\limits_{i=pos}^{r}dp_i)-dp_{pos}\times(r-pos)$。

6. 前缀和预处理即可。

代码：

```cpp
#include<bits/stdc++.h>
using namespace std;
#define int long long
namespace gen{
	typedef unsigned long long ull;
	ull s,a,b,c,lastans=0;
	ull rand(){
		return s^=(a+b*lastans)%c;
	}
};
int n,m,type;
int a[1000005];
int L[1000005],R[1000005];
int lg[1000005],mini[1000005][21],pos[1000005][21];
int dp[1000005],DP[1000005];
int sum[1000005],SUM[1000005];
stack<int> stk;
int qr(int lt,int rt){
	int len=lg[rt-lt+1];
	if(mini[lt][len]<mini[rt-(1<<len)+1][len])
		return pos[lt][len];
	return pos[rt-(1<<len)+1][len];
}
unsigned int help(int l,int r){
	if(l>r)
		return 0ll;
	if(l==r)
		return a[l];
	int pos=qr(l,r);
	unsigned int ans=a[pos]*(pos-l+1)*(r-pos+1);
	ans+=SUM[l]-SUM[pos];
	ans-=DP[pos]*(pos-l);
	ans+=sum[r]-sum[pos];
	ans-=dp[pos]*(r-pos);
	return ans;
}
unsigned int s=0;
signed main(){
	ios::sync_with_stdio(0);
	cin.tie(0);
	cout.tie(0);
	lg[0]=-1;
	for(int i=1; i<=1000000; i++)
		lg[i]=lg[i>>1]+1;
	cin>>n>>m>>type;
	for(int i=1; i<=n; i++)
		cin>>a[i],mini[i][0]=a[i],pos[i][0]=i;
	for(int j=1; j<=20; j++)
		for(int i=1; i+(1<<j)-1<=n; i++){
			if(mini[i][j-1]<mini[i+(1<<j-1)][j-1]){
				mini[i][j]=mini[i][j-1];
				pos[i][j]=pos[i][j-1];
			}
			else{
				mini[i][j]=mini[i+(1<<j-1)][j-1];
				pos[i][j]=pos[i+(1<<j-1)][j-1];
			}
		}
	for(int i=1; i<=n; i++){
		while(stk.empty()==false&&a[i]<a[stk.top()])
			stk.pop();
		if(stk.empty()==false)
			L[i]=stk.top();
		stk.push(i);
	}
	while(stk.empty()==false)
		stk.pop();
	for(int i=n; i>=1; i--){
		while(stk.empty()==false&&a[i]<a[stk.top()])
			stk.pop();
		if(stk.empty()==false)
			R[i]=stk.top();
		stk.push(i);
	}
	while(stk.empty()==false)
		stk.pop();
	for(int i=1; i<=n; i++)
		dp[i]=dp[L[i]]+a[i]*(i-L[i]);
	for(int i=n; i>=1; i--)
		DP[i]=DP[R[i]]+a[i]*(R[i]-i);
	for(int i=1; i<=n; i++)
		sum[i]=sum[i-1]+dp[i];
	for(int i=n; i>=1; i--)
		SUM[i]=SUM[i+1]+DP[i];
	if(type)
		cin>>gen::s>>gen::a>>gen::b>>gen::c;
	while(m--){
		int l,r;
		if(!type){
			cin>>l>>r;
			s^=help(l,r);
		}
		else{
			l=gen::rand()%n+1;
			r=gen::rand()%n+1;
			if(l>r) std::swap(l,r);
			gen::lastans=help(l,r);
			s^=gen::lastans;
		}
//		cout<<help(l,r)<<'\n';
	}
	cout<<s;
	return 0;
} 
```
