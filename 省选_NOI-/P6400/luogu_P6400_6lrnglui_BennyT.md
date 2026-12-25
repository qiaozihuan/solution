# P6400 [COI 2008] UMNOZAK 题解

纯暴力来的。

## 思路

0 肯定是不能有的。

首先注意到所有可能内积 $\le 10^{18}$ 的数位组合方案的方案只有 219057 个。

所以考虑暴力取枚举所有数位组合方案，然后对于一个数位组合方案，考虑从高到低位计数。假设对于第 $i$ 位，最大可以取到 $x$，那么这一位只要取 $[1,x-1]$，后面的数都可以任意填，这一位取 $x$ 时就往下一位考虑。

时间复杂度我也不知道，反正过了。

## 代码
```cpp
#include<bits/stdc++.h>
using namespace std;
typedef long long ll;
ll n,ans,p10[20],f[20];
int cnt[10],cntc[10];
void dfs(int x,int mn,ll s,ll c){//枚举数位组合（钦定数位是不降的），当前最大值为mn，数位积是s，当前数位组成的最小的数是c 
	for(int i=mn;i<=9;i++){//枚举下一位数填几 
		if((__int128)s*i*(c*10+i)>n)break;
		cnt[i]++;
		dfs(x+1,i,s*i,c*10+i);
		cnt[i]--;
	}
	for(int i=1;i<=9;i++)cntc[i]=cnt[i];
	if(x){//统计当前数位组成数的方案数 
		ll nx=n;
		for(int p=x-1;p>=0&&nx>0;p--){//枚举当前是第p位 
			int l=1,r=9;
			while(l<r){//二分当前位做多能填几 
				int mid=(l+r+1)>>1;
				if((__int128)mid*p10[p]*s<=nx)l=mid;
				else r=mid-1;
			}
			ll sum=f[p+1];
			for(int j=1;j<=9;j++){
				sum/=f[cntc[j]];
			}
			for(int j=1;j<l;j++){//记录[1,l-1]的方案 
				ans+=(__int128)sum*cntc[j]/(p+1);
			}
			if(!p&&l*s<=nx&&cntc[l]>0)ans++;//特判 
			if(cntc[l])cntc[l]--;//当前位选了l 
			else break;
			nx-=s*l*p10[p];//减去l的贡献 
		}	
	}
}
int main(){
	ios::sync_with_stdio(0);
	cin.tie(0);
	p10[0]=1;
	for(int i=1;i<=18;i++)p10[i]=p10[i-1]*10;
	f[0]=1;
	for(int i=1;i<=18;i++){
		f[i]=f[i-1]*i;
	}
	cin>>n;n--;
	dfs(0,1,1,0);
	ll now=ans;
	ans=0;
	cin>>n;
	dfs(0,1,1,0);
	cout<<ans-now;
	return 0;
}
```
