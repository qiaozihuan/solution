性质题。

我们提供一个线性做法。

首先还是经典括号问题的转化，把 `(` 视为 $+1$，`)`视为 $-1$，合法括号序列就必须保证每一个前缀和都 $\ge 0$。

我们令 $u$ 段结尾的位置是 $j$，$v$ 段结尾的位置是 $i$，显然有 $0\le j<i,i<n$，根据那一个前缀和的要求，我们能非常自然地写出 $i,j$ 合法的条件。

1. $\min_{k=0}^js[k]\ge0$
2. $s[u]+\min_{k=i+1}^ns[k]-s[i]\ge0$
3. $\min_{k=j+1}^is[k]-s[i]\ge0$

我们就是要求出来有多少个满足条件的点对 $(i,j)$，我们现在考虑枚举 $i$，考虑有多少个 $j$ 合法。

首先观察式子 $1$，这个其实是对右端点做出了限制，显然我们可以预处理出来最后一个前缀前缀和全都大于等于 $0$ 的位置 $r$，显然有 $j\le\min(r,i-1)$。

然后我们观察式子 $2$，我们发现 $\min_{k=j+1}^i$ 显然在 $i$ 固定时是单调的，显然 $j$ 越往左，区间 $\min$ 越小，所以这条限制其实就是对左端点产生了限制。如何求这个左端点呢，朴素的想法是二分，但是实际上我们发现这括号序列前缀和是有很优美的性质的，就是相邻两项必然只差 $1$，所以任何两个取值是连续的，我们可以画出折线图。

我们可以维护一个数组 $lst[x]$ 表示上一个前缀和值为 $x$ 的位置，我们直接求 $lst[s[i]-1]$，这个显然就是我们的 $l$ ($j$ 的取值范围的左端点)，因为如果 $j$ 再靠左 $\min_{k=j+1}^i\le s[i]-1$ 一定不合法，这还没完，我们现在仍需判断 $s[l+1]$ 是否大于 $s[l]$，因为是折线，如果大于的话，那么从 $s[l+1]$ 到 $s[i]$ 都一定大于等于 $s[i]$，否则就都一定小于 $s[i]$ 也就是无解。

现在我们已经求出来 $l,r$，现在我们就只剩 $2$ 这条限制了，我们也就是要求出来 $[l,r]$ 范围内有多少值 $\ge s[i]+\min_{k=i+1}^ns[k]$ 。首先我们观察到一个性质，就是那个后缀最小值是定值，因为对于在最靠右全局最小值左面的点，一定后缀最小值是这个全局最小值，对于最靠右全局最小值后面的点，一定没有贡献，因为考虑式子 $3$，显然 $l$ 一定要在最小值右面（否则包含最小值一定不合法），如果最小值等于 $0$，那这个全局最小值的位置一定是 $n$，也没有在它右面的，否则的话一定小于 $0$ 了，那么 $l>r$ 肯定没有解。

为了方便，现在我们设 $\min_{k=i+1}^ns[k]$ 为 $x$。现在我们要分类讨论了：

第一种情况是 $i\le r$ 的情况，对于这种情况必然有 $s[l]=s[r]$，我们现在维护两个数组，分别是 $dp[k]$ 代表 $k$ 前缀前缀和中大于等于 $s[k]$ 的数的个数，这个非常好维护，因为有式子 $dp[k]=dp[lst[s[k]]]+1+[s[lst[s[k]]]<s[lst[s[k]]]+1]*(k-lst[s[k]]-1)$。下一个是 $lxt[k]$ 代表上一个前缀和为 $k+x$ 的位置这个在和维护 $lst$ 的时候同步维护一下就好了，那么这种情况贡献就是 $dp[lst[s[i]]]+s[lst[s[i]]]+1]*(i-lst[s[i]]-1)-dp[lxt[l]]$。这个中间有非常多细节，必须各种 $lst,lxt$ 数组是否为空之类的，暂且不阐述。

第二种情况是 $i>r$ 的情况，对于这种情况根据我们推理 $x$ 是定值的那个办法，我们仍然能够推出只有前缀最小值的点才有可能对答案有贡献，那么 $l$ 必定等于 $0$。所以答案直接就是 $dp[lst[s[i]+x]]$ 了（我们令 $lst$ 数组在 $i>r$ 之后就停止更新），然后还是判一下各种是不是空的之类的细节啥的，

然后我们就做完了，时间复杂度 $O(n)$。

放一下代码吧。

```cpp
#include<bits/stdc++.h>
using namespace std;
using std::ranges::iota_view;
auto range(int end){return iota_view((int)1,end+1);}
auto range(int start,int end){if(start>end)return range(0);return iota_view(start,end+1);}
const int N=1e7+5;
const int V=1e7;
string s;
int lst[2*N],dp[N],lxt[N],sum[N],mn,k;
int main(){
//	ios::sync_with_stdio(false);
//	cin.tie(0);
	memset(lst,-1,sizeof(lst));
	memset(lxt,-1,sizeof(lxt));
	cin>>s;
	int n=s.size();
	s="_"+s;
	int mn=0,flag=1;
	for(int i=1;i<=n;i++){
		sum[i]=sum[i-1];
		if(s[i]=='(')sum[i]++;
		else sum[i]--;
		mn=min(mn,sum[i]);
	}
	long long ans=0;
	int r=0;
	dp[0]=1;
	lst[V]=0;
	for(int i=1;i<n;i++){
//		cout<<i-1<<" "<<lxt[i-1]<<" "<<lst[V]<<" "<<lst[1+V]<<" "<<sum[i]<<"***\n";
		if(sum[i]<0)flag=0;
		if(flag){
			r=i;
			lxt[i]=lst[sum[i]+V-mn];
			if(lst[sum[i]+V]!=-1){
				int tmp=lst[sum[i]+V];
				dp[i]=dp[tmp]+(sum[tmp+1]>sum[tmp])*(i-tmp-1)+1;
			}else{
				dp[i]=1;
			}
			int l=lst[sum[i]+V-1];
			lst[sum[i]+V]=i;
			int tx=(l==-1||lxt[l+1]==-1)?0:dp[lxt[l+1]];
			if(lxt[i]<l)continue;
			if(lxt[i]==-1||(l==-1&&sum[i]!=0))continue;
			if(sum[l+1]<sum[l]) continue;
			else {
//				cout<<i<<" "<<dp[lxt[i]]<<" "<<tx<<" "<<lxt[l]<<" "<<i-lxt[i]-1<<"\n";
				ans+=dp[lxt[i]]-tx;
				if(mn==0)ans+=i-lxt[i]-1;
			}
			
		}else{
			if(sum[i]>k) continue;
			k=sum[i];
//			cout<<dp[lst[sum[i]-mn+V]]<<"***\n";
			if(lst[sum[i]+V-mn]==-1){
				if(sum[i]-mn<0) ans+=r+1;
			}  
			else ans+=dp[lst[sum[i]-mn+V]];
		}
	}
	cout<<ans<<"\n";
}
/*
((())(()))
0 1 2 3 2 1 2 3 2 1 0

*/
