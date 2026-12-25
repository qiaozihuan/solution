## 思路

正常第一眼看到题目，会觉得每个肥宅每天的体重为 $k^t \mod g$，但是要注意这个值为 $0$ 时，实际体重应该为 $g$，我们可以先把这时候的体重当作 $0$ 来看（不影响最后答案，因为 $0$ 和 $g$ 对 $g$ 取模得到的值一样）。那就可以先求一下每个肥宅第一次达到条件时的值，如果有肥宅达不到就是无解。

但是这是不够的，因为这样不能保证所有肥宅在同一天第一次达到。我们可以发现从第一次达到开始，后面的是循环的（已知前一天，那么今天是固定的），即都会有一个周期。求出这个周期之后，发现满足的天数呈 $ax+b$ 的形式（$x$ 为正整数）。若答案为 $ans$，那么一定满足 $ans \equiv b_i(mod\ a)$，就变成了扩展中国剩余定理。

此时，还有一种情况，有一个及以上的肥宅能且仅能在某一天变成目标值，那么如果所有肥宅都能在这天完成目标，答案就是这天，否则无解。

## 细节

1. 如果在第 $10^9$ 天结束前没有形成给定的序列，则输出 `Impossible`。
2. 有人不行则为无解。
3. 注意有没有人只能在某一天完成。
4. 不要用形如 $a^x \equiv 1(mod\ p)$ 的求周期，可以查看我的代码。

## AC code

:::success[code]
```cpp
#include<bits/stdc++.h>
#define int long long
using namespace std;
int mi(int x,int y,int p){//快速幂
	int ans=1;
	while(y){
		if(y&1)ans=ans*x%p;
		x=x*x%p;
		y>>=1;
	}
	return ans;
}
int bsgs(int a,int b,int p,int fa=1){//bsgs
	int k=0,t=fa,q=__gcd(a,p);
	if(b==t||p==1)return 0;
	while(q!=1){
		if(b%q)return -1;
		t*=a/q;
		p/=q;
		b/=q;
		t%=p;
		k++;
		q=__gcd(a,p);
		if(t==b)return k;
	}
	int n=ceil(sqrt(p)),an=mi(a,n,p);
	unordered_map<int,int> mp;
	for(int i=1;i<=n;i++){
		b*=a;
		b%=p;
		mp[b]=i;
	}
	for(int i=1;i<=n;i++){
		t*=an;
		t%=p;
		if(mp[t])return i*n-mp[t]+k;
	}
	return -1;
}
int f(int a,int b,int m){//求a≡b(mod m)的最小整数解
	a=(a%m+m)%m;
	b=(b%m+m)%m;
	if(b==0)return 0;
	int fff=__gcd(__gcd(a,b),m);
	a/=fff;
	b/=fff;
	m/=fff;
	if(b%__gcd(a,m)){
		cout<<"Impossible\n";
		exit(0);
	}
	if(a==1)return b;
	else{
		int k=(m-1)/a+1,t=a*k-m,x=f(t,b,a);
		return k*x-t*x/a+b/a;
	}
}
int k[1005],g[1005],r[1005];
signed main(){
	int n,a=1,b=0,maxx=0;
	cin>>n;
	for(int i=1;i<=n;i++){
		cin>>k[i]>>g[i]>>r[i];
		k[i]%=g[i];
		r[i]%=g[i];
	}
	for(int i=1;i<=n;i++){
		int y=bsgs(k[i],r[i],g[i]),x=bsgs(k[i],r[i],g[i],k[i]*r[i]%g[i])+1;//从k*r开始，显然会少算一次，所以加一，千万不要使用同于于1，不然可能会误判
		if(y==-1){//没有任何一天达标，无解
			cout<<"Impossible\n";
			return 0;
		}
		if(x==0){//不存在周期，有一天会达标
			for(int j=1;j<=n;j++){
				if(mi(k[j],y,g[j])!=r[j]){
					cout<<"Impossible\n";
					return 0;
				}
			}
			cout<<y;
			return 0;
		}
		maxx=max(maxx,y);
		y%=x;
		b+=f(a,y-b,x)*a;
		a=a/__gcd(a,x)*x;
		if(b>1000000000ll){//前面几人都满足的第一天都超了，后面一定超
			cout<<"Impossible\n";
			return 0;
		}
	}
	while(b<maxx)b+=a;//注意这个，否则可能输出0
	if(b>1000000000ll){//注意超过1e9也是无解
		cout<<"Impossible\n";
		return 0;
	}
	cout<<b;
	return 0;
}
```
:::
