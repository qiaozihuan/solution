（似乎？）在讨论区看到类似的粗略做法，受到启发觉得这道题能过了……  
~~然后卡了一晚上终于过了，怎么细节这么多。~~

首先我们从小到大枚举质数 $p$，将数组内的数 $x_i$ 分为 $p \mid x_i$ 和 $p \nmid x_i$ 两种分别置于数组左侧和右侧，然后分别递归继续如上操作。  
显然如果在递归完成后直接将两侧拼到一起并不优，于是可以加上分隔的数。那么选一个可以整除两侧的数一定不会增加答案，于是可以预处理每个数的最大质因子，然后在分隔数组内的数时可以将 $\max_{q \mid x,q \in \mathbb P}q < p$ 的数存下来待用。  
发现答案只可能是 $\max_{i=1}^{n} \sum_{q \mid i,q \in \mathbb P}1$ 或再 $+1$，所以可在递归完成后根据左右侧连接位置的数是否需要分隔然后加入分隔数。  
由于新加入的分隔数在函数返回后已不能起到分隔作用，同时分隔数的质因子个数较少，所以加在数组末尾较优（其实开头也能加，但是由于使用了 vector 所以懒得写了）。  
到这时候答案其实已经正确了，但是我们发现分治形成了二叉树式的结构，于是可以记录下当前位置是父亲的左儿子还是右儿子，以此判断将 $p \mid x_i$ 的 $x_i$ 置于数组左侧还是右侧而 $p \nmid x_i$ 相反。这样更容易使有相同质因子的数相邻（最终版代码没写这个）。  
最后扫一遍数组输出答案。  
交一下……怎么 TLE+MLE 了？哦递归可能太深了，那么预处理的时候记录一下每个数的质因子个数，如果递归的数组内 $2 \times \max_{x_i} \sum_{q \mid x_i,q \in \mathbb P}1$ 小于可能的答案那么就直接返回。  
这样就过了。证明有点难所以先鸽了。  
代码：
```cpp
#include<cstdio>
#include<vector>
#include<algorithm>
using namespace std;
constexpr int N=1e6;
int prm[N+5],head,cnt[N+5],mxp[N+5];
int read()
{
	char c=getchar();
	int re=0;
	while(c<'0'||c>'9')
		c=getchar();
	while(c>='0'&&c<='9')
	{
		re=re*10+(c^'0');
		c=getchar();
	}
	return re;
}
void write(int x)
{
	static int s[8],hd=0;
	do
	{
		s[++hd]=x%10;
		x/=10;
	}while(x);
	while(hd)
		putchar(s[hd--]^'0');
	putchar(' ');
}
int query_cnt(int l,int r)
{
	int tot=0;
	while(l>1||r>1)
	{
		tot++;
		int x=max(mxp[l],mxp[r]);
		while(l%x==0)
			l/=x;
		while(r%x==0)
			r/=x;
	}
	return tot;
}
void solve(int lim,int p,vector<int>&a,vector<int>&m)
{
	if(a.size()<=1)
		return;
	int mx=0;
	for(int i:a)
		mx=max(mx,cnt[i]);
	if((mx<<1)<=lim)
		return;
	vector<int>tl,tr;
	int szm=m.size();
	for(int i:a)
	{
		if(mxp[i]<prm[p])
		{
			m.push_back(i);
			continue;
		}
		if(i%prm[p]==0)
			tl.push_back(i);
		else
			tr.push_back(i);
	}
	solve(lim,p+1,tl,m);
	solve(lim,p+1,tr,m);
	a=tl;
	if(tl.size()&&tr.size()&&m.size()&&query_cnt(tl.back(),tr.front())>lim)
	{
		a.push_back(m.back());
		m.pop_back();
	}
	a.insert(a.end(),tr.begin(),tr.end());
	while(szm<(int)m.size())
	{
		a.push_back(m.back());
		m.pop_back();
	}
	return;
}
int main()
{
	prm[0]=1;
	for(int i=2;i<=N;i++)
	{
		if(mxp[i]==0)
		{
			prm[++head]=i;
			cnt[i]=1;
			mxp[i]=i;
		}
		for(int j=1;i*prm[j]<=N;j++)
		{
			mxp[i*prm[j]]=mxp[i];
			if(i%prm[j]==0)
			{
				cnt[i*prm[j]]=cnt[i];
				break;
			}
			cnt[i*prm[j]]=cnt[i]+1;
		}
	}
	int T;
	T=read();
	while(T--)
	{
		int n;
		n=read();
		vector<int>a,m;
		for(int i=1;i<=n;i++)
			a.push_back(i);
		int lim=0,t=n;
		while(t>=prm[lim+1])
			t/=prm[++lim];
		solve(lim,1,a,m);
		int mx=0;
		for(int i=1;i<n;i++)
			mx=max(mx,query_cnt(a[i-1],a[i]));
		write(mx);
		putchar('\n');
		for(int i=0;i<n;i++)
			write(a[i]);
		putchar('\n');
	}
	return 0;
}
```
