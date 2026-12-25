# Solution

思维含量不大，但细节死多，全是分讨。。。

设 $\texttt{B},\texttt{G}$ 分别为 $0,1$。

对于其中一个点，它左右两边的值有 $4$ 种情况，为 $00,01,10,11$，设其个数分别为 $x_1,x_2,x_3,x_4$，可以列出方程:

$$
\begin{cases}
x_1+x_2+x_3=A\\
x_2+x_3+x_4=B\\
x_1+x_2+x_3+x_4=n
\end{cases}
$$

解得：

$$
\begin{cases}
x_1=n-B\\
x_2+x_3=A+B-n\\
x_4=n-A
\end{cases}
$$

若 $x_1<0$ 或 $x_2+x_3<0$ 或 $x_4<0$ 时无解。

会发现这些数相邻的数是无法造成贡献的，只会隔一位造成贡献。因此可以将能互相造成贡献的数拎出来，相当于构造一个 $01$ 串，满足子串为 $00,01,10,11$ 的个数分别是 $x_1,x_2,x_3,x_4$ 个。

现在要考虑能互相造成贡献的数所处的位置。当 $n$ 为奇数是，假设 $n=5$，情况如下：

![](https://cdn.luogu.com.cn/upload/image_hosting/429h9qsp.png)

~~图有些丑~~

此时序列代表的位置是 $[1,3,5,2,4,1]$。

若 $n$ 为偶数，则会形成两个序列。假设 $n=6$，同理 序列为 $[1,3,5,1]$ 和 $[2,4,6,2]$。

会发现对于构造的序列的首尾必须一样。接下来考虑如何构造这个序列。

其实就是 [这道题](https://www.luogu.com.cn/problem/CF1352F "这道题")。

一开始的自然的想法是枚举 $x_2,x_3$ 分别的个数。显然复杂度不对。

假设构造的序列长度为 $len$。

可以将构造转化成将序列末尾加数，对应个数分别是 $x_1,x_2,x_3,x_4$。

会发现 $x_2,x_3$ 可以是看作是 $0,1$ 的一个「转变」，即当加了若干个 $0$ 之后要加 $1$ 或是 $1$ 后面要加 $0$，贡献在 $x_2,x_3$ 上。

由于序列首尾相同，所以「转变」的次数必须为偶数次，即 $x_2+x_3$ 为偶数。

可以考虑一种构造方案，假设序列为 $A$，令 $A_1=0$，在后面接 $x_1$ 个 $0$，在「转变」一次，在接 $x_4$ 个 $1$，最后一直「转变」即可。

```cpp
void solve(int len,int num_1,int num_3){//长度为 len+1，num_1 相当于 x_1，num_3 相当于 x_4。
	for(int i=1;i<=num_1+1;i++) a[i]=0;
	for(int i=1;i<=num_3+1;i++) a[i+num_1+1]=1;
	for(int i=num_1+num_3+3;i<=len+1;i++) a[i]=a[i-1]^1;
	if(a[1]!=a[len+1]) cout<<"Impossible\n",exit(0);//特判不满足首尾相同的条件，因为可能会出现 num_1=num_3=0 的情况。
}
```

对与 $n$ 为奇数时是容易构造的，但对于 $n$ 为偶数时需要构造两个序列，因此需要将 $x_1,x_4$ 分到两个序列中。

当 $x_2+x_3=0$ 和 $x_2+x_3=2$ 的情况特判掉，此时需要考虑 $x_2+x_3>2$ 的情况。

一种方法是将 $x_2+x_3$ 平分到两个序列中（若 $\frac{x_2+x_3}{2}$ 为奇数则各加减 $1$），在第一个序列中为 $mid$ 个。枚举 $x_1$ 在序列一的个数为 $tp_1$ 个，要满足 $\frac{n}{2}-(tp1+mid)\le x_4$。

最后将答案与序列一一对应即可。

具体的特判见代码，懒得写了。

# Code

```cpp line-numbers
#include<bits/stdc++.h>
#define IOS cin.tie(0),cout.tie(0),ios::sync_with_stdio(0)
#define ll long long
#define db double
#define pb push_back
#define eb emplace_back
#define MS(x,y) memset(x,y,sizeof(x))
#define MC(x,y) memcpy(x,y,sizeof(x))
#define PLL pair<ll,ll>
#define PII pair<int,int>
#define lb(x) ((x)&(-x))
using namespace std;
const int N=1e5+20,M=1e5+20;
const ll INF=1ll<<60,mod=998244353;
namespace H_H{
	int a[N];
	void solve(int len,int num_1,int num_3){
		for(int i=1;i<=num_1+1;i++) a[i]=0;
		a[num_1+2]=1;
		for(int i=1;i<=num_3;i++) a[i+num_1+2]=1;
		for(int i=num_1+num_3+3;i<=len+1;i++) a[i]=a[i-1]^1;
		if(a[1]!=a[len+1]) cout<<"Impossible\n",exit(0);//特判
	}
	int n,A,B,ans[N];
	int main(){
		cin>>n>>A>>B;
		if(n==2){//特判
			if(A==2 && B==0) cout<<"BB\n",exit(0);
			if(A==1 && B==1) cout<<"BG\n",exit(0);
			if(A==0 && B==2) cout<<"GG\n",exit(0);
			cout<<"Impossible"<<"\n";
			return 0;
		}
		int num_1=n-B,num_2=A+B-n,num_3=n-A;
		if(num_1<0 || num_2<0 || num_3<0 || num_2&1) cout<<"Impossible\n",exit(0);
		if(n&1){
			if(!num_2){//特判
				if(num_1 && num_3) cout<<"Impossible\n",exit(0);
				if(num_1) fill(ans+1,ans+1+n,0);
				else fill(ans+1,ans+1+n,1);
			}
			else{
				solve(n,num_1,num_3);
				int tot=0;
				for(int i=1;i<=n;i+=2) ans[i]=a[++tot];
				for(int i=2;i<=n;i+=2) ans[i]=a[++tot];
			}
		}
		else{
			if(!num_2){//特判
				if(!num_3) fill(ans+1,ans+1+n,0);
				else if(!num_1) fill(ans+1,ans+1+n,1);
				else if(num_1!=n/2 && num_3!=n/2) cout<<"Impossible\n",exit(0);
				else for(int i=1;i<=n;i+=2) ans[i]=0,ans[i+1]=1;
			}
			else if(num_2==2){
				if(num_1>=n/2){
					num_1-=n/2;
					for(int i=1;i<=n;i+=2) ans[i]=0;
				}
				else if(num_3>=n/2){
					num_3-=n/2;
					for(int i=1;i<=n;i+=2) ans[i]=1;
				}
				else cout<<"Impossible\n",exit(0);//特判
				solve(n/2,num_1,num_3);
				for(int i=2,j=0;i<=n;i+=2) ans[i]=a[++j];
			}
			else{
				int tp1=0,tp2=n/2,mid=max(2,n/2-(num_1+num_3));
				if(mid&1) mid++;
				if(mid>num_2) mid-=2;
				tp2-=mid;
				while(num_3<n/2-(tp1+mid)) tp1++,tp2--;
				solve(n/2,tp1,tp2);
				for(int i=1,j=0;i<=n;i+=2) ans[i]=a[++j];
				solve(n/2,num_1-tp1,num_3-tp2);
				for(int i=2,j=0;i<=n;i+=2) ans[i]=a[++j];
			}
		}
		for(int i=1;i<=n;i++) cout<<(!ans[i]?'B':'G');
		cout<<"\n";
		return 0;
	}
}
int main(){	
	IOS;H_H::main();
	return 0;
}
```
