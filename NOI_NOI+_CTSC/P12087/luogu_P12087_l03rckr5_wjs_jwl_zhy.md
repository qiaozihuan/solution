# [好数](https://www.luogu.com.cn/problem/P12087)
## 题目介绍

翻译过来就是询问 $n$ 以内有多少个数不存在连续的`13`子串，十万数字长度明显就是数位动态规划的标志，暴力一次次遍历填数字很简单，在这里不再赘述。

### 方法一

上面提到的暴力做法。
:::info[代码]
```cpp
#include<bits/stdc++.h>
using namespace std;
int n,q,number[100001],mod=1e9+7,dp[100001][3],a,b,c;
char ch;
int dfs(int t,int last,int limit,int maxn){	
	if(t==maxn+1) return 1;
	if(limit==1&&dp[t][last]!=-1) return dp[t][last];
	int up=9,sum=0,l,L=1;
	if(limit==0) up=number[t];
	for(int i=0;i<=up;i++){
		if(i==1) l=1;
        else l=0;
		if(i==up) L=limit;
		if(last!=1||i!=3) sum+=dfs(t+1,l,L,maxn);
		sum%=mod;
	}
	if(limit==1) dp[t][last]=sum;
	return sum;
}
int getans(int x,int y){
	for(int i=0;i<=n;i++) for(int j=0;j<=1;j++) dp[i][j]=-1;
	return dfs(x,0,0,y);
}
signed main()
{
	ios::sync_with_stdio(false);
    cin.tie(0);
    cin>>n>>q;
    for(int i=1;i<=n;i++) cin>>ch,number[i]=int(ch)-'0';
    cout<<getans(1,n)<<endl;
    for(int i=1;i<=q;i++){
    	cin>>a>>b>>c;
    	if(a==1) cout<<getans(b,c)<<endl;
    	else number[b]=c;
	}
 	return 0;
}
```
:::
超时二十八分，复杂度很高，可以注意到主要来源于清空动态规划数组。

### 方法二

注意到在**数字没有限制**的情况下，答案只和填数字的长度有关系，所以说我们可以让动态规划数组每次不清空，可以优化时间复杂度，虽然理论上是假的，但是实际上数据较水，可以通过。
:::info[代码]
```cpp
#include<bits/stdc++.h>
using namespace std;
int n,q,number[100001],mod=1e9+7,dp[100001][3],a,b,c;
char ch;
int dfs(int t,int last,int limit,int maxn){	
	if(t==maxn+1) return 1;
	int q=n-maxn+t;
	if(limit==1&&dp[q][last]!=-1) return dp[q][last];
	int up=9,sum=0,l,L=1;
	if(limit==0) up=number[t];
	for(int i=0;i<=up;i++){
		if(i==1) l=1;
        else l=0;
		if(i==up) L=limit;
		if(last!=1||i!=3) sum+=dfs(t+1,l,L,maxn);
		sum%=mod;
	}
	if(limit==1) dp[q][last]=sum;
	return sum;
}
signed main()
{
	ios::sync_with_stdio(false);
    cin.tie(0);
    cin>>n>>q;
    for(int i=0;i<=n;i++) for(int j=0;j<=1;j++) dp[i][j]=-1;
    for(int i=1;i<=n;i++) cin>>ch,number[i]=int(ch)-'0';
    cout<<dfs(1,0,0,n)<<endl;
    for(int i=1;i<=q;i++){
    	cin>>a>>b>>c;
    	if(a==1){
    	cout<<dfs(b,0,0,c)<<endl;	
		} 
    	else number[b]=c;
	}
 	return 0;
}
```
:::
