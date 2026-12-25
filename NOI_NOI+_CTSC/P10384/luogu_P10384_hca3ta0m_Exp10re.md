## 前言

![](https://cdn.luogu.com.cn/upload/image_hosting/2z41loal.png)

~~你怎么知道我的班主任是全校最帅的生物老师？~~

## 解题思路

下称 $\texttt{a}$ 表现型为隐性，$\texttt{A}$ 表现型为显性，$\texttt{AA}$ 为显性纯合子，$\texttt{Aa}$ 为杂合子，$\texttt{aa}$ 为隐性纯合子。

考虑上课学过的测交实验：

- 亲本 $P_1$ 与隐性纯合子 $P_2$ 进行测交，产生足够多的子代，若子代表现型全为显性，则 $P_1$ 为显性纯合子，否则为杂合子。

考虑初始给定的 $n$ 个种子当中存在 $\texttt{aa}$ 的情况：

- 如果我们要检测 $k$ 是否为显性纯合子，那么让其与 $\texttt{aa}$ 种进行测交实验产生 $\Delta_1$ 个子代，若子代全为显性，则认为 $k$ 为显性纯合子，否则认为 $k$ 为杂合子。

其中 $\Delta_1$ 取 $22$，原因是其最坏情况一共会测交 $n\Delta_1=4.4\times 10^5$ 次，并且其对于一个杂合子判断正确的概率为 $1-(\frac 1 2)^{\Delta_1}=\frac {2^{\Delta_1}-1} {2^{\Delta_1}}=\frac {2^{22}-1} {2^{22}}$。

那么对于一个数据点误判的概率为 $1-({\frac {2^{\Delta_1}-1} {2^{\Delta_1}}})^n \approx 0.995$，完全可以接受。

那么初始给定的 $n$ 个种子当中不存在 $\texttt{aa}$ 呢？我们就需要考虑通过 $\texttt{AA}$ 与 $\texttt{Aa}$ 杂交得到一个新的 $\texttt{Aa}$，再通过 $\texttt{Aa}$ 与 $\texttt{Aa}$ 杂交得到一个 $\texttt{aa}$，如果一直得不到 $\texttt{aa}$ 则我们认为初始种子全为 $\texttt{AA}$。

我们考虑选取随机一个亲本并假定其为 $\texttt{AA}$（大概率是 $\texttt{AA}$ 即使不是，那么大概率也会有另外一个 $\texttt{Aa}$，以下照常进行），尝试将其与剩下的所有种子使用以下方式杂交产生 $\texttt{aa}$，不难发现其概率为 $\frac 7 8$。

考虑使用这种方法进行 $\Delta_2$ 次，那么会进行 $2n\Delta_2=4.4\times 10^5$ 次杂交，因此可以选取 $\Delta_2=11$，其得到 $\texttt{aa}$ 概率为 $1-(\frac 7 8)^{\Delta_2} \approx 0.770$。

似乎不算高，但是我们可以重复提交~~大雾~~。

注意到与此同时我们可以检测前面若干个种子的基因型，那么总次数为 $n\max(\Delta_1,2\Delta_2)=4.4\times 10^5$，多交几次就过了。

## 代码

为了防止一个隐性纯合子多次杂交引起其不满，因此选取的隐性纯合子都是在所有隐性纯合子当中随机得到的~~伦敦大雾~~。

```cpp
#include<bits/stdc++.h>
using namespace std;
const long long MAXN=450200,Delta2=11,Delta1=22;
long long pre[MAXN],aans[MAXN],recessive[MAXN],m,cnt,N,lst;
vector<string> guess(int n);
char query(int k);
void cross(int i, int j);
long long getq(long long k);
long long getcross(long long ta,long long tb);
long long GetRecessive(long long ta,long long tb);
long long f(char c);

//--------------------

long long f(char c)
{
	if(c=='a')
	{
		return 0;
	}
	else
	{
		return 1;
	}
}
long long getq(long long k)
{
	return f(query(k));
}
long long GetR()
{
	return recessive[rand()%m+1];
}
long long getgene(long long k)// TestCross.
{
	long long i,j,t,vc;
	for(i=1;i<=Delta1;i++)
	{
		vc=getcross(k,GetR());
		t=getq(vc);
		if(t==0)
		{
			m++;
			recessive[m]=vc;
			return -1;
		}
	}
	return 1;//1=AA,-1=Aa.
}
long long getcross(long long ta,long long tb)
{
	cnt++;
	cross(ta,tb);
	return cnt+N;
}
long long getrnd(long long ta,long long tb)
{
	return (rand()*rand())%tb+ta;
}
long long GetRecessive()
{
	long long i,j,t,vc,tryit=0,endpos,ta,tb;
	
	for(i=1;i<=N;i++)
	{
		aans[i]=1;
		if(i==2)
		{
			continue;
		}
		endpos=N+cnt;
		for(j=1;j<=Delta2;j++)
		{
			cross(2,i);
			cnt++;
		}
		for(ta=1;ta<=Delta2-1;ta++)
		{
			vc=getcross(endpos+ta,i);
			t=getq(vc);
			if(t==0)
			{
				aans[i]=-1;
				m++;
				recessive[m]=vc;
				lst=i+1;
				return 1;
			}
		}
	}
	return 0;
}

//-----------------------

vector<string> guess(int n)
{
	N=n;
	srand(time(0));
	vector<string> ans;
	long long i,j,tt;
	for(i=1;i<=n;i++)
	{
		pre[i]=getq(i);
		if(pre[i]==0)
		{
			m++;
			recessive[m]=i;
			aans[i]=0;
		}
	}
	lst=1;
	if(m==0)
	{
		tt=GetRecessive();
		if(tt==0)
		{
			for(i=1;i<=n;i++)
			{
				ans.push_back("AA");
			}
			return ans;
		}
	}
	if(pre[2]==1)
	{
		aans[2]=getgene(2);
	}
	else
	{
		aans[2]=0;
	}
	for(i=lst;i<=n;i++)
	{
		if(pre[i]==1)
		{
			aans[i]=getgene(i);
		}
	}
	for(i=1;i<=n;i++)
	{
		if(aans[i]==1)
		{
			ans.push_back("AA");
		}
		if(aans[i]==0)
		{
			ans.push_back("aa");
		}
		if(aans[i]==-1)
		{
			ans.push_back("Aa");
		}
	}
	return ans;
}
```
