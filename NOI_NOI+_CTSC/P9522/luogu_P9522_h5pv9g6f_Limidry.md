### 题意

定义 $T_i$ 为删去第 $i$ 位后的字符串。给定 $m$ 个限制 $(i,j)$，为 $T_i\leq T_j$，求构造长度为 $n$ 的字符串方案数。

### 分析

对于一对限制 $(i,j)$：（令 $[i,j]$ 表示原串中第 $i$ 到 $j$ 位）
1. $i<j$ 时，$T_i\leq T_j$ 等价于 $[i+1,j]\leq[i,j-1]$，也就是在 $[i,j-1]$ 中第一对不相等的相邻字符 $s_t,s_{t+1}$，满足 $s_{t+1}\leq s_t$。
2. $i>j$ 时，$T_i\leq T_j$ 等价于 $[j,i-1]\leq[j+1,i]$，同理，也就是在 $[i,j-1]$ 中第一对不相等的相邻字符 $s_t,s_{t+1}$，满足 $s_{t+1}\geq s_t$。

不妨将这两种情况分为两类进行计算。

记 $dp_{i,j}$ 表示计算到第 $i$ 位，第 $i$ 位字符为 $j$ 时的答案，则最终答案为 $\sum\limits_{i=1}^{26}dp_{n,i}$。

考虑转移。

1. 取这一位与上一位相等，必然满足限制，$dp_{i,j}=dp_{i-1,j}$。
2. 取这一位比上一位大，即 $s_i>s_{i-1}$，此时不能存在第一类约束。再枚举上一个 $s_k>s_{k-1}$，则在 $[k-1,i]$ 这一区间不能与第一类约束有交集，即不存在第一类约束 $(l,r)$ 满足 $k-1<l<i,r\geq i+1$。即 $dp_{i,[t>j]}=\sum\limits_{k<i,\nexists(l,r):(k-1<l<i,r\geq i+1)}dp_{k,j}$。
3. 取这一位比上一位大，即 $s_i<s_{i-1}$，类似转移。

此时时间复杂度是平方的，考虑优化。注意到合法的 $k$ 构成了一个后缀，可以从约束区间之间的空挡处理。可以使用 set 进行记录，其他 STL 容器也可以。

使用 set 记录后，直接从 set 的末尾进行转移。例如对于第二种，则有 $dp_{i,t}=\sum\limits_{j=t+1}^{j\leq26}dp_{i-1}{j}-dp_{k,j}$。

### 代码

::::info[code]
```cpp
#include<bits/stdc++.h>
#define int long long
using namespace std;
const int mod=1000000007;
int qpow(int x,int y){
	int res=1;
	while(y){
		if(y&1)res*=x,res%=mod;
		x*=x,x%=mod;
		y>>=1;
	}
	return res;
}
int n,m,T,id;
struct data{
	int a,b;
}s[100010];
int dp[100010][30];
vector<int>l1[100010],r1[100010],l2[100010],r2[100010];
int sum[30];
signed main(){
	freopen("string.in","r",stdin);
	freopen("string.out","w",stdout);
	scanf("%lld%lld",&id,&T);
	while(T--){
		scanf("%lld%lld",&n,&m);
		for(int i=1;i<=n;i++){
			l1[i].clear();
			r1[i].clear();
			l2[i].clear();
			r2[i].clear();
		}
		for(int i=1;i<=m;i++){
			scanf("%lld%lld",&s[i].a,&s[i].b);
			if(s[i].a==s[i].b){
				i--;
				m--;
				continue;
			}
			if(s[i].a<s[i].b)r1[s[i].a].push_back(s[i].b-1),l1[s[i].b-1].push_back(s[i].a);
			else r2[s[i].b].push_back(s[i].a-1),l2[s[i].a-1].push_back(s[i].b);
		}
		for(int i=1;i<=n;i++)
			for(int j=0;j<26;j++)
				dp[i][j]=0;
		multiset<int>se1,se2;
		se1.insert(0);
		se2.insert(0);
		for(int i=0;i<26;i++)
			dp[1][i]=1,sum[i]=0;
		for(int j:r1[1])
			se1.insert(1);
		for(int j:r2[1])
			se2.insert(1);
		int k=0,res=0;
		for(int i=2;i<=n;i++){
			for(int j=0;j<26;j++)
				dp[i][j]+=dp[i-1][j],dp[i][j]%=mod;
				
			k=*--se2.end(),res=0;
			for(int j=0;j<26;j++)
				sum[j]=(dp[i-1][j]-dp[k][j]+mod)%mod;
			for(int j=25;j>=0;j--)
				dp[i][j]+=res,dp[i][j]%=mod,
				res+=sum[j],res%=mod;
				
			k=*--se1.end(),res=0;
			for(int j=0;j<26;j++)
				sum[j]=(dp[i-1][j]-dp[k][j]+mod)%mod;
			for(int j=0;j<26;j++)
				dp[i][j]+=res,dp[i][j]%=mod,
				res+=sum[j],res%=mod;
				
			for(auto j:l1[i-1]){
//				printf("   %lld %lld %lld\n",j,*se1.find(j),se1.size());
				auto t=se1.find(j);
				se1.erase(t);
				
			}
//		printf("%lld ",l2[i-1].size());
			for(auto j:l2[i-1]){
//				cout<<j<<' '<<*se2.find(j);
//				printf("   %lld %lld\n",j,*se2.find(j));
				auto t=se2.find(j);
//				printf("?");
//				if(*t<*se2.end()||se2.empty())
					se2.erase(t);
//				se2.erase(3);
			}
			for(int j=1;j<=r1[i].size();j++)
				se1.insert(i);
			for(int j=1;j<=r2[i].size();j++)
				se2.insert(i);
		}
		res=0;
		for(int i=0;i<=26;i++)
			res+=dp[n][i],res%=mod;
		printf("%lld\n",res);
	}
	return 0;
}
```
::::
