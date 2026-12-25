### 题意

一个 $n$ 轮的游戏，先手选择一个 $[1,m]$ 内的区间，后手在先手给定的区间标记一个数，先手选择的区间的长度应当和给定的 $a$ 一一对应相等（顺序不限），后手标记一个数两次获胜，反之先手获胜，求哪方有必胜策略并进行一次对局。

### 做法

#### 结论

将 $a$ 降序排序，当且仅当至少存在一个整数 $k$ 使得 $a_k>\lfloor\frac{m}{k}\rfloor$ 时后手必胜。

#### 证明

我们从 $a$ 降序开始，第 $i$ 轮之前会有 $i-1$ 个数被标记，由鸽巢原理，我们可以知道至少存在一个长度大于等于 $\lceil\frac{m-i+1}{i}\rceil=\lfloor\frac{m}{i}\rfloor$ 的无标记区间，因此先手获胜只要满足 $\forall1\le i\le n,a_i\le\lfloor\frac{m}{i}\rfloor$ 即可。

否则我们尝试构造反例，记 $k$ 为满足 $a_k>\lfloor\frac{m}{k}\rfloor$ 的整数，我们需要使得任意长度为 $a_k$ 的区间都有一个被标记的数，容易想到标记长度为 $a_i\ge a_k$ 的区间的 $a_k$ 的正整数倍即可。$[1,m]$ 中有 $\lfloor\frac{m}{a_k}\rfloor$ 个 $a_k$ 的倍数，由 $a_k>\lfloor\frac{m}{k}\rfloor$ 可知 $m<a_k\cdot k$，所以 $\lfloor\frac{m}{a_k}\rfloor<\lfloor\frac{a_k\cdot k}{a_k}\rfloor=k$，必有一个 $a_k$ 的倍数被标记至少两次，后手获胜。

### 代码

:::success[Code]
```cpp
#include<bits/stdc++.h>
using namespace std;
const int N=151;
int n,m;
int a[N];
bitset<5001>f;
void solve_A()
{
	cout<<"Alessia\n";cout.flush();
	for(int i=1;i<=n;i++)
	{
		int cnt=0;
		for(int j=1;j<=m;j++)
			if(!f[j])
			{
				cnt++;
				if(cnt==a[i])
				{
					cout<<a[i]<<" "<<j-a[i]+1<<"\n";cout.flush();
					break;
				}
			}
			else cnt=0;
		int ch=-1;
		cin>>ch;
		f[ch]=true;
	}
}
void solve_B()
{
	cout<<"Bernardo\n";cout.flush();
	int k=0;
	for(int i=1;i<=n&&!k;i++)
		if(a[i]>m/i) k=i;
	for(int i=1;i<=n;i++)
	{
		int len,l;cin>>len>>l;
		if(len<a[k]) cout<<l<<"\n",cout.flush();
		else cout<<(l+a[k]-1)/a[k]*a[k]<<"\n",cout.flush();
	}
}
int main()
{
	ios::sync_with_stdio(false);
	cin.tie(nullptr);
	cin>>n>>m;
	for(int i=1;i<=n;i++)
		cin>>a[i];
	sort(a+1,a+1+n,greater<int>());
	bool Awin=true;
	for(int i=1;i<=n&&Awin;i++)
		if(a[i]>m/i) Awin=false;
	if(Awin) solve_A();
	else solve_B();
	return 0;
}
```
:::
