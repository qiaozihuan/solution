感觉很强的一道题。

一开始发现不好以整体考虑找答案，考虑拆为一对对数分别考虑。

此时就要求出第一个数大于第二个数的方案数。

但是这么做依旧很难。

发现一个有用的性质，在交换时其他数都是等概率的。

所以可以一起考虑，就像其他题解说的那样求出不同的其中情况。（其他数在不同位置和没有其它数的总共七种不同方案的方案数）

这是就可以统计答案了。

考虑到不可能真的两两枚举考虑，发现以上的方案数可以一开始就求出，之后统计答案可以直接分比当前数大或小进行统计。

那么就枚举第二个数统计答案。

每次乘上前面满足要求的第一个数的个数，和成功的概率（这么多不同方案中有多少是成立的），求出总方案数后直接乘上这种情况的方案数即可。

```cpp
#include <bits/stdc++.h>
using namespace std;
#define int long long
const int mod=1e9+7;
struct node{
	int a[7][7];
	node(){
		memset(a,0,sizeof(a));
	}
	node operator*(const node &x)const{
		node c;
		for(int i=0;i<=6;i++){
			for(int j=0;j<=6;j++){
				for(int k=0;k<=6;k++){
					c.a[j][i]+=a[k][i]*x.a[j][k];
					c.a[j][i]%=mod;
				}
			}
		}
		return c;
	}
}A,B;
int C2(int n){
	return n*(n-1)/2%mod;
}
int n,k;
int tree[1000005],a[1000005];
int lb(int x){
	return x&(-x); 
}
void add(int x,int y){
	for(int i=x;i<=n;i+=lb(i)){
		tree[i]+=y;
	}
}
int query(int x){
	int ans=0;
	for(int i=x;i>0;i-=lb(i)){
		ans+=tree[i];
	}
	return ans;
}
int kuai_mi(int x,int y){
	int ans=1;
	while(y){
		if(y&1){
			ans*=x;
			ans%=mod;
		}
		x*=x;
		x%=mod;
		y>>=1;
	}
	return ans;
}
signed main(){
	cin>>n>>k;
	A.a[0][0]=1;
	int temp[7][7]={
	{C2(n-2),1,1,0,1,0,0},
	{1,C2(n-2),0,1,0,1,0},
	{n-2,0,C2(n-2)+n-3,1,0,1,1},
	{0,n-2,1,C2(n-2)+n-3,1,0,1},
	{n-2,0,0,1,C2(n-2)+n-3,1,1},
	{0,n-2,1,0,1,C2(n-2)+n-3,1},
	{0,0,n-3,n-3,n-3,n-3,C2(n-2)+2*(n-4)+1}
	};
	for(int i=0;i<=6;i++){
		for(int j=0;j<=6;j++){
			B.a[i][j]=temp[i][j];
		}
	}
	while(k){
		if(k&1){
			A=A*B;
		}
		B=B*B;
		k>>=1;
	}
	int ans=0;
	int biqianda=0,biqianxiao=0;
	for(int i=1;i<=n;i++){
		cin>>a[i];
		int xiaoyu=query(a[i]),dayu=query(n)-query(a[i]);
		ans+=dayu*A.a[0][0];
		ans%=mod;
		ans+=xiaoyu*A.a[1][0];
		ans%=mod;
		ans+=A.a[2][0]*xiaoyu%mod*(n-a[i])%mod*kuai_mi(n-2,mod-2)%mod+A.a[2][0]*dayu%mod*(n-a[i]-1)%mod*kuai_mi(n-2,mod-2)%mod;
		ans%=mod;
		ans+=A.a[3][0]*xiaoyu%mod*(a[i]-2)%mod*kuai_mi(n-2,mod-2)%mod+A.a[3][0]*dayu%mod*(a[i]-1)%mod*kuai_mi(n-2,mod-2)%mod;
		ans%=mod;
		ans+=(biqianda-xiaoyu)*kuai_mi(n-2,mod-2)%mod*A.a[5][0]%mod;
		ans%=mod;
		ans+=(biqianxiao-dayu)*kuai_mi(n-2,mod-2)%mod*A.a[4][0]%mod;
		ans%=mod;
		ans+=(i-1)*kuai_mi(2,mod-2)%mod*A.a[6][0]%mod;
		ans%=mod;
		biqianda+=(n-a[i]);
		biqianda%=mod;
		biqianxiao+=a[i]-1;
		biqianxiao%=mod;
		add(a[i],1);
	}
	cout<<ans;
	return 0;
} 
/*
5 4 
1 5 4 3 2
*/
```
