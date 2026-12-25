## 题目分析：

分三种情况考虑，前两种情况跳过也不是不可以。

### 只有一种字符：

显然，直接全选即可。

### 有两种字符：

显然，如果全选时两种字符个数不一样，答案就是 $n$。

而不合法的情况只有两种字符个数**一样**，则接下来，我们随便去掉左端点或右端点即可。

答案的区间为：$(2,n)$ 或 $(1,n-1)$。

显然答案只有这两个值：$n-1$ 和 $n$。

### 有三种字符

也是来到了这一道题。

根据前面的猜想，这一定是从左或右端点开始去掉，逐渐向中间靠拢。

你可以写一个这样的代码来验证一下：

```cpp
#include<bits/stdc++.h>
#define ll long long
using namespace std;
const ll Mx=1000001;
ll n,jl,o[Mx],k[5];
ll a[Mx],b[Mx],c[Mx];
int main(){
	ios::sync_with_stdio(0);
	std::cin.tie(0);
	std::cout.tie(0);
	cin>>n;
	for(ll i=1;i<=n;i++){
		char x;cin>>x;
		if(x=='C') {o[i]=1;a[i]=1;}
		else if(x=='B') {o[i]=2;b[i]=1;}
		else if(x=='S') {o[i]=3;c[i]=1;}
	}
	
	ll as=1;								//对于只有一种字符的时候 
	for(ll i=1;i<=n+1;i++){
		if(o[i]==o[i-1]) as++;
		else{jl=max(as,jl);as=1;}
	}
	
	for(ll i=1;i<=n;i++) a[i]=a[i-1]+a[i];	//前缀和 
	for(ll i=1;i<=n;i++) b[i]=b[i-1]+b[i];
	for(ll i=1;i<=n;i++) c[i]=c[i-1]+c[i];
	for(ll i=1;i<=n/2;i++){					//显然从前往后和从后往前一个只需要一半即可 
		if(jl>=n-i+1) break;				//特判 
		for(ll j=0;j<=n/2;j++){				//i: 是从第i个开始 
			ll a_=a[n-j]-a[i-1];			//j: 是删除后j个 
			ll b_=b[n-j]-b[i-1];
			ll c_=c[n-j]-c[i-1];
			if(a_!=b_&&b_!=c_&&a_!=c_) {	//显然，既然有大的，为什么还要搜小的 
				jl=max(jl,n-i-j+1);
				break;
			}
		}
	}
	cout<<jl;
	return 0;
}
```

发现对了九个，剩下的一个超时。

而对的点用时很少，不妨猜测其答案的左端点或右端点有一个离边界很近。

需要找最近吗？

答案是显然的，完全不需要，$10^6$ 的话随便跑几十个即可。

当然，如果你想知道最近的边界，请去榜一大哥那，谢谢。

## 代码：

```cpp
#include<bits/stdc++.h>
#define ll long long
using namespace std;
ll n,jl,o[1000001],k[5],ox[1000001];
int main(){
	ios::sync_with_stdio(0);
	std::cin.tie(0);
	std::cout.tie(0);
	cin>>n;
	for(ll i=1;i<=n;i++){
		char a;cin>>a;
		if(a=='C') o[i]=1;
		if(a=='B') o[i]=2;
		if(a=='S') o[i]=3;
	}
	ll as=1;
	for(ll i=1;i<=n+1;i++){
		if(o[i]==o[i-1]) as++;
		else{
			jl=max(as,jl);
			as=1;
		}
	}
	for(ll i=1;i<=3;i++){
		k[1]=k[2]=k[3]=0;
		for(ll j=i;j<=n;j++){
			k[o[j]]++;
			if(k[1]!=k[2]&&k[2]!=k[3]&&k[1]!=k[3]) jl=max(jl,j-i+1);
		}
	}
	for(ll i=1;i<=n;i++) ox[n-i+1]=o[i];
	for(ll i=1;i<=3;i++){
		k[1]=k[2]=k[3]=0;
		for(ll j=i;j<=n;j++){
			k[ox[j]]++;
			if(k[1]!=k[2]&&k[2]!=k[3]&&k[1]!=k[3]) jl=max(jl,j-i+1);
		}
	}
	cout<<jl;
	return 0;
}
```

**课后作业**：如果有四种字符呢？
