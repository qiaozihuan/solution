## 提供一种青色简单思路

**[题目传送门](https://www.luogu.com.cn/problem/P5674)**

### 思路

众所周知[这](https://www.luogu.com.cn/problem/P4317)是本题的弱化版，我们使用数位动态规划求解。

那么两题有什么区别呢？一是需要高精度，我们很容易解决，虽然这是本题最复杂的地方。二是需要算乘积，由于取模，无法容斥后做除法。我们怎么解决？第一种方法是[使用逆元和有理数取余](https://www.luogu.com.cn/article/6a0sw9hs)，但由于麻烦，所以可以用方法二。方法二，我们像维护上界一样维护下界。我们将上界的维护方式改为如果触发过下界零，否则下界为 $l$ 的这一位。

### 细节

不建议使用字符串，建议使用字符数组或者整数型，只用字符串拿来输入。

### 代码

:::info[代码]
```cpp
#include<bits/stdc++.h>
#define int long long
using namespace std;
int t,p,a,size1,size2,size3,size4,l,sum,dp[4001][4001],dp2[4001][4001];
string s1,s2;
char l1[4001],l2[4001],r1[4001],r2[4001];
int dfs(int pos,int limit1,int limit2,int s){//下，上 
    if(limit1==1&&limit2==1&&dp[pos][s]!=-1) return dp[pos][s];
	if(pos==0) return s;
	int up,down,ans=1;
	if(limit1==1) down=0;
	else down=l2[pos];
	if(limit2==1) up=1;
	else up=r2[pos];
	for(int i=down;i<=up;i++){
		ans*=dfs(pos-1,(limit1|(i!=down)),(limit2|(i!=up)),s+i);
		ans%=p;
	}
	if(limit1==1&&limit2==1) dp[pos][s]=ans;
	return ans;
} 
int dfs2(int pos,int limit1,int limit2,int s){//下，上 
    if(limit1==1&&limit2==1&&dp2[pos][s]!=-1) return dp2[pos][s];
	if(pos==0) return s;
	int up,down,ans=0;
	if(limit1==1) down=0;
	else down=l2[pos];
	if(limit2==1) up=1;
	else up=r2[pos];
	for(int i=down;i<=up;i++){
		ans+=dfs2(pos-1,(limit1|(i!=down)),(limit2|(i!=up)),s+i);
		ans%=p;
	}
	if(limit1==1&&limit2==1) dp2[pos][s]=ans;
	return ans;
} 
signed main()
{
	memset(dp,-1,sizeof dp);
	memset(dp2,-1,sizeof dp2);
    cin>>t>>p>>a;
    for(int i=1;i<=t;i++){
      cin>>s1>>s2;
size1=s1.size()-1;
	  size2=s2.size()-1;
      for(int j=0;j<=size1;j++){
      	 l1[j]=s1[j]-'0';
	  }
	  for(int j=0;j<=size2;j++){
      	 r1[j]=s2[j]-'0';
	  }
	  l=0;
	  
	  size3=0;
	  size4=0;
	  sum=0;
	  while(l<=size1){
	  	 for(int j=l;j<=size1;j++){
	  	 	sum*=10;
	  	 	sum+=l1[j];
	  	 	l1[j]=sum/2;
	  	 	sum=sum%2;
		  }
		  while(l1[l]==0&&l<=size1) l++;
		  size3++;
		  l2[size3]=sum;
		  sum=0;
	  }
	  sum=0;
	  l=0;
	  while(l<=size2){
	  	 for(int j=l;j<=size2;j++){
	  	 	sum*=10;
	  	 	sum+=r1[j];
	  	 	r1[j]=sum/2;
	  	 	sum=sum%2;
		  }
		  while(r1[l]==0&&l<=size2) l++;
		  size4++;
		  r2[size4]=sum;
		  sum=0;
	  }
	  for(int j=size3+1;j<=size4;j++) l2[j]=0; 
      cout<<dfs2(size4,0,0,0)<<" "<<dfs(size4,0,0,0)<<endl; 
    }
  return 0;
}
```
:::
