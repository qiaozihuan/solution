# 做法：

这道题不太好想。

首先可以考虑最终答案的大小 $k$。$k$ 肯定是大于等于 $n$ 的一半，因为当 $m$ 取二的时候，余数只有两种可能。

我们可以考虑随机化，从 $n$ 个数中随机选取一个数，就会有至少一半的概率随出最终答案的 $k$ 个数中的一个，设为 $x$。

因为所有选出的数模 $m$ 是相等的，所以可以推出每个选出的数 $a_{i}$ 和 $a_{x}$ 的绝对值是 $m$ 的倍数，设为 $b_{i}$。

我们可以对每个 $b_{i}$ 分解质因数，取包含某个质因子的一些数作为答案，再取个最值就可以了。

我们可以多随机几次，每次随机都有一半及以上的概率中，就可以保证答案的正确性。

# 代码：

```cpp
#include<bits/stdc++.h>
using namespace std;
typedef long long ll;
const int N=1e5+5,M=1e7+5;
int a[N],b[N],p[M],len,f[M];
map<int,int>mp;
bool v[M]; 
mt19937 rnd(time(0));
void init(){
	for(int i=2;i<M;i++){
		if(!v[i]){
			p[++len]=i;
		}
		for(int j=1;j<=len&&1ll*p[j]*i<M;j++){
			v[p[j]*i]=1;
			if(i%p[j]==0)break;
		}
	}
	for(int i=1;i<=len;i++){
		for(int j=p[i];j<M;j+=p[i]){
			f[j]=p[i];
		}
	}
}
int gcd(int x,int y){
	if(y==0){
		return x;
	}
	return gcd(y,x%y);
}
int main(){
	ios::sync_with_stdio(0),cin.tie(0),cout.tie(0);
	init();
	int n;
	cin>>n; 
	for(int i=1;i<=n;i++){
		cin>>a[i];
	}
	int t=20,ans1=0,ans2=0;
	while(t--){
		int x=rnd()%n+1,c=0;
		for(int i=1;i<=n;i++){
			b[i]=abs(a[i]-a[x]);
			if(b[i]==0){
				c++;
			}
		}
		int s=0;
		mp.clear();
		for(int i=1;i<=n;i++){
			int y=b[i];
			while(y>1){
				int d=f[y];
				mp[d]++;
				s=max(s,mp[d]);
				while(y%d==0){
					y/=d;
				}
			}
		}
		for(auto h:mp){
			int d=h.first,res=h.second,k=0;
			if(res!=s)continue;
			for(int i=1;i<=n;i++){
				if(b[i]==0)continue;
				if(b[i]%d==0){
					if(!k){
						k=b[i];
					}
					k=gcd(k,b[i]);
				}
			}
			if(c+res>ans1){
				ans1=c+res;
				ans2=k;
			}else if(k>ans2&&ans1==res+c){
				ans2=k;
			}
		}
	}
	cout<<ans1<<" "<<ans2<<"\n";
	return 0;
}
```
