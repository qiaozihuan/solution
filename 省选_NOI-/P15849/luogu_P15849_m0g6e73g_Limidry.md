来个我不会证正确性但是能过的人类智慧做法。如果被 hack 了踢我。

以下思路适合学习后在考场上尝试，不建议在正常做题中使用。

看到这个题第一反应是二分答案，但是打完之后会发现这个答案并不具有单调性。

令答案为 $ans$。随机暴力跑两个样例发现，随机数据下，$[1,ans]$ 中大部分的数都是可行的，只有几个数不可行。

考虑将 $[1,n]$ 平均分成若干个块，从大到小依次检查每个块的最大的元素直到当前块的最大元素可行，再依次遍历上一个块的所有元素找到上一个块中最大的可行的数。根据上面所说的，在上一个块以前大概率是没有可行的数的，即大概率最大的可行的数不是在上一个块就是当前块的最大值。

如果能选择恰当的块长，正确率是比较高的（？）。显然块长越短，其正确率越高，在不超时的前提下，取一个 $\sqrt n$ 左右的块长是比较符合直觉的。

此时发现 $k=0$ 被全部卡掉了。不难发现 $k=0$ 时在 $[1,ans]$ 中有相当多的不可行的数。特判掉即可。这个特殊性质不难，如果读者不会可以看一下代码。

其实想要卡掉也比较简单，假设答案在从大到小第 $i$ 块，只要让第 $i+1$ 块的最大元素恰好是不可行的即可。理论上多跑几次不同块长可以有效提高正确率，我也确实是这么干的，但是只跑一次已经可以过了。

::::info[code]
```cpp
#include<bits/stdc++.h>
using namespace std;
const int N=200005;
int n,k;
int sum[N][4];
bool check(int x){
	for(int i=1;i<=n-x+1;i++){
		int a=sum[i+x-1][1]-sum[i-1][1],b=sum[i+x-1][2]-sum[i-1][2],c=sum[i+x-1][3]-sum[i-1][3];
		if(max(a,max(b,c))-min(a,min(b,c))<=k)return 1;
	}
	return 0;
}
map<pair<int,int>,int>mp;
int main(){
//	freopen("P15849_46.in","r",stdin);
	scanf("%d%d",&n,&k);
	for(int i=1;i<=n;i++){
		int x;
		scanf("%d",&x);
		sum[i][1]=sum[i-1][1],sum[i][2]=sum[i-1][2],sum[i][3]=sum[i-1][3];
		sum[i][x]++;
	}
		
	if(n<=2000){
		for(int i=min(n,2000);i>=0;i--){
			if(check(i)){
				printf("%d",i);
				return 0;
			}
//			else if(flag)printf("%d\n",i);
		}
	}
	
	if(k==0){
		int ans=0;
		for(int i=0;i<=n;i++){
			if(!mp.count(make_pair(sum[i][1]-sum[i][2],sum[i][2]-sum[i][3])))
				mp[make_pair(sum[i][1]-sum[i][2],sum[i][2]-sum[i][3])]=i;
			ans=max(ans,i-mp[make_pair(sum[i][1]-sum[i][2],sum[i][2]-sum[i][3])]);
		}
		printf("%d",ans);
		return 0;
	}
	
	
	int res=0;
	if(check(n)){
		printf("%d",n);
		return 0;
	}
	int T=sqrt(n);
	for(int i=T;i>=0;i--)
		if(check(i)){
			res=i;
			break;
		}
	for(int i=n-T;i>=0;i-=T){
		if(check(i)){
			res=max(res,i);
			for(int j=i+T;j>i;j--)
				if(check(j)){
					res=max(res,j);
					break;
				}
			break;
		}
	}
	T-=13;
	for(int i=n-T;i>=0;i-=T){
		if(check(i)){
			res=max(res,i);
			for(int j=i+T;j>i;j--)
				if(check(j)){
					res=max(res,j);
					break;
				}
			break;
		}
	}
	T-=17;
	for(int i=n-T;i>=0;i-=T){
		if(check(i)){
			res=max(res,i);
			for(int j=i+T;j>i;j--)
				if(check(j)){
					res=max(res,j);
					break;
				}
			break;
		}
	}//以上两段删掉也能过 
	printf("%d",res);
	return 0;
}

```
::::
