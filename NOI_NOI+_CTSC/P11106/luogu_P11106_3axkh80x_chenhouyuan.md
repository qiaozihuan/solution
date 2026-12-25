~~绝世好题。~~

首先有一个朴素的 $dp$，记 $dp_{i,a,b}$ 表示考虑前 $i$ 个数，$q$ 中的最大值为 $a$，$r$ 中的最小值为 $b$，那么转移是显然的，时间复杂度 $O(n^3)$。考虑如何优化。我们发现峰值就是前缀最大值而反峰值就是前缀最小值。当 $a>b$ 时，$i$ 后面的前缀最大值和前缀最小值的选择已经互不影响了，如果预处理后缀 $LIS$ 和 $LDS$ 则可以直接出后面的 $dp$ 值。而 $a<b$ 时，说明 $q$ 中的所有数都小于 $r$ 中的所有数，此时的 $dp_{i,a,b}$ 也是好计算的，且 $a$ 和 $b$ 是定值，可以直接化为 $dp_i$，后面详细讲解如何求。那么我们就可以枚举断点 $i$ 和它放到哪个序列中，用 $dp_i$ 加后缀 $LIS$ 和 $LDS$ 构成答案。

这部分讲解如何求 $dp_i$。定义 $dp_i$ 表示考虑前 $i$ 个数，将小于等于 $a[i]$ 的数全部放入 $q$ 中，其余的放入 $r$ 中后前缀最大值、前缀最小值之和。同时，我们记辅助数组 $len_{i,j}$ 表示考虑前 $i$ 个数，将小于等于 $j$ 的数全部放入 $q$ 中，其余的放入 $r$ 中后前缀最大值、前缀最小值之和。$dp_i$ 实际上就是 $len_{i,a[i]}$。接着求解 $len$。我们考虑 $i$ 加入后 $len$ 会怎么变化。注意到，$i$ 至多会作为前缀最大值和前缀最小值各贡献 $1$ 次。当作为前缀最大值时，我们找到前 $i$ 个数中最大的 $j$ 使得 $a[j]<a[i]$，$len_{i,a[i]}$ 显然等于 $len_{i-1,a[j]}+1$。当作为前缀最小值时，我们同样找到刚才那个 $j$，$len_{i,a[j]}$ 应该等于 $len_{i-1,a[j]}+1$。这是因为对于 $k<a[j]$，$len_{i,k}$ 会把 $a[j]$ 放到 $r$ 中从而 $a[i]$ 无法产生贡献，而对于 $a[i]<k$，$len_{i,k}$ 会把 $a[i]$ 放到 $q$ 中而不是 $r$。

那么，我们将 $len$ 的第一维省略，用 $set$ 维护前 $i$ 个数中使得 $a[j]<a[i]$ 最大的 $j$，当然线段树也可以，最后倒序遍历一边用两个树状数组维护后缀 $LIS$ 和 $LDS$，一边更新答案即可。
#### AC Code
```cpp
#include<bits/stdc++.h>
using namespace std;
#define lowbit(x) (x&(-x))
typedef long long ll;
const int N=2e5+5;
int T,n,a[N],ans,dp[N],len[N],pre[N],suf[N],t1[N],t2[N];//t1维护LDS，t2维护LIS
int q1(int x){
	int res=0;
	x=min(x,n);
	for(int i=x;i;i-=lowbit(i)){
		res=max(res,t1[i]);
	}
	return res;
}
void a1(int x,int y){
	for(int i=x;i<=n;i+=lowbit(i)){
		t1[i]=max(y,t1[i]);
	}
}
int q2(int x){
	int res=0;
	x=max(x,1);
	for(int i=x;i<=n;i+=lowbit(i)){
		res=max(res,t2[i]);
	}
	return res;
}
void a2(int x,int y){
	for(int i=x;i;i-=lowbit(i)){
		t2[i]=max(y,t2[i]);
	}
}
int main(){
	ios::sync_with_stdio(false);
	cin.tie(0);
	cout.tie(0);
	cin>>T;
	while(T--){
		ans=0;
		cin>>n;
		for(int i=0;i<n;i++){
			cin>>a[i];
		}
		set<int>s;
		s.insert(0);
		s.insert(n+1);
		len[0]=0;
		for(int i=0;i<n;i++){
			auto tmp=s.upper_bound(a[i]);
			suf[i]=*tmp;//suf[i]表示它之前比它大的最小值
			tmp--;
			pre[i]=*tmp;//pre[i]表示它之前比它小的最大值
			len[pre[i]]++;
			len[a[i]]=len[pre[i]];
			dp[i]=len[pre[i]];
			s.insert(a[i]);
		}
		for(int i=1;i<=n;i++)t1[i]=0;
		for(int i=1;i<=n;i++)t2[i]=0;
		for(int i=n-1;i>=0;i--){
			ans=max(ans,dp[i]+q1(pre[i])+q2(pre[i]));
			//将a[i]放入r，那么下一个放入r的数要小于pre[i]保证值域相交
            //前i个数的贡献等于dp[i]，就是把a[i]从q移到r
			ans=max(ans,dp[i]+q1(suf[i])+q2(suf[i]));
            //将a[i]放入q，那么下一个放入q的数要大于suf[i]保证值域相交
			a1(a[i],q1(a[i])+1);
			a2(a[i],q2(a[i])+1);
		}
		cout<<ans<<'\n';
	}
	return 0;
}
```
