### 题目大意：
求 $l$ 到 $r$ 中至少有一半数位上的数字相同的数字的个数。
### 分析：
考虑枚举那个相同的数字记为 $k$，然后用数位 dp 计算 $k$ 出现了超过一半的方案数，全部相加。

但是此时并不是最后的答案，考虑一种情况：一个数中有两个超过一半的数字，那么此数字就会被重复计算两遍，所以最后还要减去这些重复计算的，只需用数位 dp 计算同时有两个超过一半的数字的方案数即可。
### 代码如下：
```cpp
#include<bits/stdc++.h>
#define N 20
#define ll long long
using namespace std; 
ll n,m;
int cnt,s[N];
ll dp[N][N][N],ans;
ll dfs1(int x,int need,int cnt1,int cnt2,bool lim,bool fz){
	//cnt1 表示为need的个数 cnt2  表示不为need的个数
	if (x==0)	return cnt1>=cnt2; 
	if (!lim and !fz and dp[x][cnt1][cnt2]!=-1) return dp[x][cnt1][cnt2];
	int maxn=lim?s[x]:9;
	ll ret=0;
	for (int i=0;i<=maxn;i++){
		ret+=dfs1(x-1,need,cnt1+((i!=0 or !fz)&(i==need)),cnt2+((i!=0 or !fz)&(i!=need)),lim&(i==maxn),fz&(i==0));
	}
	if (!lim and !fz) return dp[x][cnt1][cnt2]=ret;
	return ret;
}
ll solve1(ll x,int i){
	memset(dp,-1,sizeof dp); 
	cnt=0;
	while(x!=0){
		s[++cnt]=x%10;
		x/=10;
	}
	return dfs1(cnt,i,0,0,1,1);
}
ll dfs2(int x,int k1,int k2,int cnt1,int cnt2,bool lim,bool fz){
	if (x==0)	return cnt1==cnt2;
	if (!lim and !fz and dp[x][cnt1][cnt2]!=-1) return dp[x][cnt1][cnt2];
	int maxn=lim?s[x]:9;
	ll ret=0;
	if(k1<=maxn)ret+=dfs2(x-1,k1,k2,cnt1+(k1!=0 or !fz),cnt2,lim&(k1==maxn),fz&(k1==0));
	if(k2<=maxn)ret+=dfs2(x-1,k1,k2,cnt1,cnt2+(k2!=0 or !fz),lim&(k2==maxn),fz&(k2==0));
	if(k1!=0 and k2!=0 and fz) ret+=dfs2(x-1,k1,k2,cnt1,cnt2,lim&(0==maxn),fz);//考虑前导零 
	if (!lim and !fz) return dp[x][cnt1][cnt2]=ret;
	return ret;
}
ll solve2(ll x,int k,int k1){
	memset(dp,-1,sizeof dp); 
	cnt=0;
	while(x!=0){
		s[++cnt]=x%10;
		x/=10;
	}
	return dfs2(cnt,k,k1,0,0,1,1);
}
int main(){
	cin>>n>>m;
	for(int i=0;i<=9;i++){
		ans+=solve1(m,i)-solve1(n-1,i);//求解超过一半的方案数 
	}
	for(int i=0;i<=9;i++){
		for(int j=i+1;j<=9;j++){
			ans-=solve2(m,i,j)-solve2(n-1,i,j);//减去重复贡献的有两个超过一半的数字的方案数 
		}
	}
	cout<<ans;
 	return 0;
} 
```
