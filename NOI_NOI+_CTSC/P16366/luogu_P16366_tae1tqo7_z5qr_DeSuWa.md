### 思路

首先可以求出 $t_i$ 的范围，就是比 $i$ 小的最大的 $p_x$ 的 $x$，到比 $i$ 大的最小的 $p_x$ 的 $x$，根据条件右端点还要和 $i$ 取最小值再 $-1$。这里默认 $p_0=0,p_{n+1}=n$。令范围为 $[l_i,r_i]$。由于题目的性质，$[l_i,r_i]$ 在 $l$ 不同时没有交，因此可以把 $l$ 相同的 $i$ 分成一段考虑。

对于一段枚举 $i$ 表示 $k=i$ 时取到的最大值。考虑贪心，当 $b_i>0$ 时，令 $t_i=r_i$ 是最优的。但当 $b_i \le 0$ 时，不一定取 $t_i=\max(t_{i-1},l_i)$：由于 $t_i$ 递增，把前面的 $t$ 变小，再让当前的 $t_i$ 取尽量小的值可能是更优的。

考虑反悔贪心，如果当前的 $b$ 到之前的某一个 $>0$ 的 $b$，它们之间（包括两端）的 $\sum b<0$，说明把这一段 $t$ 都取更靠前的位置是更优的。记录 $b$ 的前缀和 $sumb$，并使用栈维护没有在这个过程中被访问过的 $>0$ 的 $b$ 的位置，如果 $sumb_i-sumb_{stk_{top}-1} \le 0$，说明 $t_i$ 取更靠前的位置更优，则减去原本的贡献并加上这一段 $t$ 都取 $stk_{top-1}$ 的贡献，如果 $top=1$ 就取 $l_i$。然后弹出栈顶，重复直到栈为空或者 $sumb_i-sumb_{stk_{top}-1} > 0$，此时 $t_i=r_{stk_{top}}$ 最优。

注意到存在 $p_i \neq -1$ 的位置时，$k$ 至少要取到 $p_i$，即 $k \ge \max\{0,\max p_i\}$，且 $k$ 最小值为 $0$ 时可以一个都不选，此时答案为 $0$。

极限数据可能爆 `long long`，我开了 `__int128`，但使用 `long long` 好像也能过。

::::success[code]
```cpp
#include<bits/stdc++.h>
using namespace std;

using ll=long long;
using i128=__int128;
const int N=1e6+5;

int n;
ll a[N],b[N],sumb[N];
int cnt,Min;
pair<int,int> p[N];

int l[N],r[N];
int stk[N],top;
i128 ans,sum,presum;

void write(i128 x){
	if(x<0)cout<<'-',x=-x;
	if(x/10)write(x/10);
	cout<<(int)(x%10);
}

int main(){
	ios::sync_with_stdio(false);
	cin.tie(0);cout.tie(0);
	freopen("carefree.in","r",stdin);
	freopen("carefree.out","w",stdout);
	cin>>n;
	for(int i=1;i<=n;i++){
		cin>>a[i]>>b[i];
		a[i]+=a[i-1];sumb[i]=sumb[i-1]+b[i];
	}
	for(int i=1;i<=n;i++){
		int x;
		cin>>x;
		if(~x)p[++cnt]=make_pair(i,x),Min=max(Min,x);
	}
	p[++cnt]=make_pair(n+1,n);
	int now=1;
	for(int i=1;i<=n;i++){
		while(now<=cnt&&p[now].second<i)now++;
		l[i]=p[now-1].first;
		r[i]=min(i,p[now].first)-1;
	}
	if(Min)ans=-1e24;
	for(int i=1;i<=n;i++){
		if(l[i]!=l[i-1]){
			top=0;
			presum+=sum;
			sum=0;
		}
		int nowl=max(l[i],r[stk[top]]);
		if(b[i]>0){
			stk[++top]=i;
			sum+=b[i]*r[i];
		}else{
			sum+=b[i]*nowl;
			while(top&&sumb[i]-sumb[stk[top]-1]<=0){
				sum-=(sumb[i]-sumb[stk[top]-1])*r[stk[top]];
				sum+=(sumb[i]-sumb[stk[top]-1])*(top==1?l[i]:r[stk[top-1]]);
				top--;
			}
		}
		if(i>=Min)ans=max(ans,presum+sum+a[i]);
	}
	write(ans);
	return 0;
}
```
::::
