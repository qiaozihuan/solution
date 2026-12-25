## 思路分析：
首先对于变换操作，即使括号序列成环，重新选择端点，要么做一次，要么不做，做两次显然是没有意义的。而对于插入操作，套路性地把左括号记为 $1$，右括号记为 $-1$，求前缀和。

如果你做过 [P6672](https://www.luogu.com.cn/problem/P6672)，你应该记住了一个结论：一个整数环和为 $1$，恰有一个点破环为链后所有前缀和都是正数。而其实这个结论还有一个兄弟：一个整数环和为 $0$，存在有一个点破环为链后所有前缀和都是正数。也即一个括号环左右括号数量相等，存在一个点破环为链后为合法括号序列。这个结论很好理解，从最小值处断开即可。

也就是说，对于区间 $[l,r]$，插入操作的次数是区间内左右括号数量差，就是 $|s_r-s_l|$。对于这个东西，拆绝对值，由于值域是 $[-n,n]$，桶排序处理即可做到线性。

那么接下来考虑什么样的序列是天然合法的。如果加入的是 $k$ 个左括号，那么区间内前缀值的最小值 $mn+k\ge 0$ 即合法，加入右括号对左边没有影响，也就是 $mn\ge 0$。整理一下条件发现就是 $mn\ge\max(s_{l-1},s_r)$，即左端点或右端点成为区间最小值，这也呼应了前文提到的结论。

那么接下来就是计数这种区间。我们认为相等的情况左边的更小，那么当左端点成为最小值时，要满足右边的数都不小于它，只需要单调栈维护右边最近的小于它的数。右端点成为最小值同理维护左边最近小于等于它的数，特殊的是如果找到的数恰好相等那就继承过来继续就好了，因为区间内相等不会导致重复计数。因此这一部分也做到了线性，总复杂度 $O(n)$。

## AC Code：
模拟赛赛时代码，与上述思路完全吻合。
```cpp
#include<bits/stdc++.h>
using namespace std;
using i64=long long;
const int N=2e6+10;
int top,L[N],R[N],a[N],ex[N],t[N<<1],st[N];
void solve(){
	int n;string s;
	cin>>n>>s;s=' '+s;
	for(int i=1;i<=n;i++)
		a[i]=a[i-1]+(s[i]=='('?1:-1);
	for(int i=0;i<=n;i++)
		t[a[i]+n]++,ex[i]=0;
	int S=0;
	i64 ans=0;
	for(int i=0;i<=2*n;i++)
		ans+=1ll*(i-n)*t[i]*(2*S-n+t[i]-1),S+=t[i],t[i]=0;
	for(int i=0;i<=n;i++){
		while(top&&a[st[top]]>a[i])
			R[st[top--]]=i;
		st[++top]=i;
	}while(top)R[st[top--]]=n+1;
	for(int i=n;i>=0;i--){
		while(top&&a[st[top]]>=a[i])
			L[st[top--]]=i;
		st[++top]=i;
	}while(top)L[st[top--]]=-1;
	ans+=1ll*n*(n+1)/2;
	for(int i=0;i<=n;i++){
		ans-=R[i]-i-1;
		if(a[i]==a[L[i]])ex[i]=ex[L[i]];
		else ex[i]=0;
		ans-=i-L[i]-1+ex[i];
		ex[i]+=i-L[i]-1;
	}
	cout<<ans<<'\n';	
}
signed main(){
	ios::sync_with_stdio(0);
	cin.tie(0);cout.tie(0);
	int T;cin>>T;while(T--)solve();	
	return 0;
}
```
