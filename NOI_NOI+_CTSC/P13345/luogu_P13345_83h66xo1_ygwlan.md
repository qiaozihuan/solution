我去好题啊好题。    
这 DP 挺吃细节的，诶要不今年 CSP 你就考这个吧。（伦敦大雾）

## 思路
先把排名给它排出来。   
考虑一个不谜语人的公开方案需要满足什么条件。   
设第 $i$ 个人剩余已知分数和 $b_{i}$，还有隐去的分数个数 $c_i$，需要使得 $c_{i-1}k+b_{i-1}\le b_{i}\ $。   
考虑用 dp 的一维记录一下 $\ b_{i}$，于是可以得出一个简单的 DP。   
$dp_{i,j}$ 表示对于前 $i$ 名考生 $j\ge b_{i}$ 时最少需要公开多少个题目成绩。   
转移式子为，如果存在 $j,l$ 使得存在 $c_i=l$，$b_{i}=j$ 的一种公布方式，则
$$dp_{i,j}=\min (dp_{i-1,j+lk+[id_{i-1}<id_i]}+m-l)$$
考虑如何进行优化。    
发现对于这个 DP 式子需要滚动。  

---
接下来考虑如何快速找到合法的公布方式。  
显然我们要凑出 $b_i=j$ 这个条件，拿一个 $dp_{j}=dp_{j}\lor dp_{j-a_i}$ 创过去就行。    
注意到只有真假两种取值，考虑用 bitset 创过去。  
此时的复杂度是 $O(\frac{nm^2k}{w})$ 的。

---
考虑进一步优化。   

我们需要注意到这样一个事情。

$$\sum a_{i+1,j}\le b_{i}\le \sum a_{i,j}$$
哦我的天哪这真是句废话，但是这就是说我 $j\in[\sum a_{i+1,j},\sum a_{i,j}]$。   
也就是说我只有这个区间的 $j$ 对应的 DP 才是合法的。   
注意到 $\sum a_{i,j}\le mk,(1\le i\le n)$，于是我们枚举 $j$ 的时候就枚举到那个区间就行。  

令 $d=\sum a_{i,j} - \sum a_{i-1,j}$。  
对于那个判断合法方案，我们可以只取当前总和 $[\sum_{k=1}^j a_{i,k}-d,\sum_{k=1}^j a_{i,k}]$。  
当然 $c_i$ 也有条件：  
$$c_i\le \frac{\sum a_{i-1,j}-\sum a_{i+1,j}}{k}$$
这是显然的，因为删去一些分数后最大值不能大于 $\sum a_{i-1,j}$。

---
注意定义 DP 的时候 $j\ge b_i$，因此需要从大往小取一个 $\min$。

```cpp

#include <bits/stdc++.h>
#define SACRIFICING using
#define THE namespace
#define ROOK std
SACRIFICING THE ROOK;
typedef long long ll;
int n,m,k;
int _[20009][109],a[20009][109];
bitset<109>mp[2][10009];
int dp[2][10009];
int sum[20009];
int rk[20009];
bool cmp(int x,int y){
	if(sum[x]!=sum[y])return sum[x]>sum[y];
	return x<y;
}
int main(){
	cin>>n>>m>>k;
	for(int i=1;i<=n;i++){
		rk[i]=i;
		for(int j=1;j<=m;j++){
			cin>>_[i][j];
			sum[i]+=_[i][j];
		}
	}
	sort(rk+1,rk+1+n,cmp);
	for(int i=1;i<=n;i++){
		for(int j=1;j<=m;j++){
			a[i][j]=_[rk[i]][j];
		}
	}	
    sort(sum+1,sum+1+n,greater<int>());
	sum[0]=m*k;
	for(int i=1;i<=n;i++){
		for(int j=0;j<=m*k;j++){
			mp[0][j].reset();
			mp[1][j].reset();
		}
		mp[0][0][0]=1;
		int d=sum[i]-sum[i+1];
        //cout<<sum[i]<<' '<<sum[i+1]<<'\n';
		for(int j=1,cur=0;j<=m;j++){
			cur+=a[i][j];
			for(int l=max(0,cur-d);l<=cur;l++)mp[j&1][l].reset();
			for(int l=max(0,cur-d);l<=cur;l++){
				if(l>=a[i][j]){
					mp[j&1][l]=mp[j&1^1][l-a[i][j]];
				}
				mp[j&1][l]|=(mp[j&1^1][l]<<1);
			}
		}
		memset(dp[i&1],0x3f,sizeof dp[i&1]);
		for(int j=sum[i+1];j<=sum[i];j++){
			for(int l=0,cur=0;l<=(sum[i-1]-j)/k;l++){
				cur=j+l*k;
				if(mp[m&1][j][l]){
					if(rk[i-1]<rk[i])dp[i&1][j]=min(dp[i&1][j],dp[i&1^1][cur]+m-l);
					else dp[i&1][j]=min(dp[i&1][j],dp[i&1^1][cur+1]+m-l);
                    //cout<<i<<' '<<dp[i&1^1][cur]<<' ';
				}
			} 
		}
		for(int j=sum[i];j>=sum[i+2];j--){
			dp[i&1][j]=min(dp[i&1][j],dp[i&1][j+1]);
		}
	}
	cout<<dp[n&1][0];
	return 0;
}
```
