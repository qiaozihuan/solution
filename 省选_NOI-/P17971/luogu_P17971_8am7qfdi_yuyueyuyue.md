## 题解：P17971 [NCPC 2024] Jungle Game

这道题目还是比较基础的。——某位不知名老师。

哈哈，又水掉了一道题目。

这题我们可以分三种情况讨论（题目中的 $p_i$ 属性我在后文用 $a_i$ 替代，$s_i$ 用 $b_i$ 替代）。

- 在所有给出的 $a_i$ 中不存在偶数 $i \in [2,2\times n]$，此时可以构造出 $(\dfrac{i}{2},1),(\dfrac{i}{2},2),\dots,(\dfrac{i}{2},n-1),(\dfrac{i}{2},n)$，此时不论怎么加，和一定是 $(i,x)$ 的形式，因为所有 $a_i$ 均不为 $i$，所以这是一种正确的构造方法。
- 同样的，在所有给出的 $b_i$ 中不存在偶数 $i \in [2,2\times n]$，那就构造 $(1,\dfrac{i}{2}),(2,\dfrac{i}{2}),\dots,(n-1,\dfrac{i}{2}),(n,\dfrac{i}{2})$。
- 若同时不满足前两种情况，说明所有的 $a_i$ 是 $2,4,\dots,2\times n$ 的一个排列，$b_i$ 也是同理的。这里需要特判 $1$，如果 $n=1$ 那么就直接输出 `NO`。否则我们就可以寻找一个值 $(2,x)$，此时我们可以先构造出前 $n-1$ 个：$(2,\dfrac{x}{2}),(3,\dfrac{x}{2}),\dots,(n,\dfrac{x}{2})$，对于这 $n-1$ 个来说，任意两个相加均可表示为 $(y,x)$，且 $y\ge3$。最后一个判断 $\dfrac{x}{2}$ 的奇偶性，如果是奇数，就输出 $(1,2)$，否则就输出 $(1,1)$。

很简单对吧，一道蓝题就这么水完了，下面瞥一眼代码实现。

::::success[AC code]
```cpp
#include<bits/stdc++.h>
using namespace std;
const int N=1e4+5;
int n,a[N],b[N];
bool cnta[N],cntb[N];
int main(){
//	freopen(".in","r",stdin);
//	freopen(".out","w",stdout);
	ios::sync_with_stdio(false);
	cin.tie(0),cout.tie(0);
	cin>>n;
	for(int i=1;i<=n;i++){
		cin>>a[i]>>b[i];
		if(a[i]%2==0) cnta[a[i]/2]=1;
		if(b[i]%2==0) cntb[b[i]/2]=1;
	}
	for(int i=1;i<=n;i++){
		if(!cnta[i]){
			cout<<"YES\n";
			for(int j=1;j<=n;j++) cout<<i<<' '<<j<<'\n';
			return 0;
		}
		if(!cntb[i]){
			cout<<"YES\n";
			for(int j=1;j<=n;j++) cout<<j<<' '<<i<<'\n';
			return 0;
		}
	}
	if(n==1){
		cout<<"NO\n";
		return 0;
	}
	cout<<"YES\n";
	int x;
	for(int i=1;i<=n;i++){
		if(a[i]==2) x=b[i]/2;
	}
	if(x&1) cout<<"1 2\n";
	else cout<<"1 1\n";
	for(int i=2;i<=n;i++) cout<<i<<' '<<x<<'\n';
	return 0;
}
