### 题目解读：
给一个一元 $n$ 次方程并求出有理数解，系数分别从 $a_0$ 到 $a_n$。
### 思路分析：
首先，我们知道大于四次的方程没有求根公式，所以这题是没法很容易求出所有解的，所以我们需要开始**数论**。  
作为上过数学竞赛的，我们都学过因式分解，当然，在本题显然不能直接使用，所以我们需要转化并证明（可见小蓝本初中版因式分解）。  
我们先给出结论：  
对于任意一个有理数解为 $\frac{p}{q}$（$p,q\in\mathbb Z,\gcd(p,q)=1,q\ne0$），满足 $p\mid a_0,q\mid a_n$。  
下面给出证明过程：  
因为
$$
\sum_{i = 0}^{n} a_ix^i=0
$$
所以
$$
\sum_{i = 0}^{n} a_i(\frac{p}{q})^i=0
$$
同时乘上 $q^n$ 后有
$$
\sum_{i = 0}^{n} a_ip^iq^{n-i}=0
$$
在模 $p$ 意义下有
$$
a_0q^n≡0\bmod p
$$
因为 $\gcd(p,q)=1$，所以 $p\mid a_0$。同理可得 $q\mid a_n$。  
因此我们可以枚举 $a_0,a_n$ 的因子，然后去判断是否符合等式。  
但是注意到 $a_0$ 可以为 $0$，所以我们应该找到第一个不为 $0$ 的数来替代 $a_0$，相当于将原式除以了一个 $x$ 的整数次方。**注意此时还有一个解为** $0$。
### 代码：
```cpp
#include<bits/stdc++.h>
using namespace std;
struct node{
	long long p,q;
}ans[105];
long long gs;
bool cmp(node a,node b){
	return a.p*b.q<b.p*a.q; 
}
long long n;
long long a[105];
vector<long long>p;
vector<long long>q;
long long mod=19260817;
long long qpower(long long a,long long b){
	long long res=1;
	while(b)
	{
		if(b&1)
		{
			res=res*a%mod;
		}
		a=a*a%mod;
		b>>=1;
	}
	return res;
}
bool check(long long fz,long long fm){//这里可以不使用高精度，直接对一个数取模，如果怕被卡的话可以多对几个数取模 
	long long i,now=0;
	for(i=0;i<=n;i++)
	{
		now+=(a[i]*qpower(fz,i)%mod*qpower(fm,n-i)%mod);
		now%=mod;
	} 
	return (now==0);
}
int main(){

	ios::sync_with_stdio(false);
	cin.tie();
	cout.tie();
	cin>>n;
	long long i,j;
	for(i=0;i<=n;i++)
	{
		cin>>a[i];
	}
	long long wz=0;
	for(i=0;i<=n;i++)
	{
		if(a[i]!=0)
		{
			wz=i;
			break;
		}
	}
	if(a[0]==0)//特判 
	{
		gs++;
		ans[gs].p=0;
		ans[gs].q=1;
	}
	for(i=wz;i<=n;i++)//除以x^wz 
	{
		a[i-wz]=a[i];
	}
	n-=wz;
	for(i=1;i*i<=abs(a[0]);i++)
	{
		if(abs(a[0])%i==0)
		{
			p.push_back(i);
			if(i*i!=abs(a[0]))
			{
				p.push_back(abs(a[0])/i);
			}
		}
	}
	for(i=1;i*i<=abs(a[n]);i++)
	{
		if(abs(a[n])%i==0)
		{
			q.push_back(i);
			if(i*i!=abs(a[n]))
			{
				q.push_back(abs(a[n])/i);
			}
		}
	}
	for(i=0;i<p.size();i++)
	{
		for(j=0;j<q.size();j++)
		{
			if(__gcd(p[i],q[j])==1)
			{
				if(check(p[i],q[j]))
				{
					gs++;
					ans[gs].p=p[i];
					ans[gs].q=q[j];
				}
				if(check(-p[i],q[j]))//可以在上面直接加入负因子，在这里判断同样可以 
				{
					gs++;
					ans[gs].p=-p[i];
					ans[gs].q=q[j];
				}
			}
		}
	}
	cout<<gs;
	sort(ans+1,ans+gs+1,cmp);
	for(i=1;i<=gs;i++)
	{
		cout<<"\n"<<ans[i].p;
		if(ans[i].q!=1)
		{
			cout<<"/"<<ans[i].q;
		}
	}

	return 0;
}
```
