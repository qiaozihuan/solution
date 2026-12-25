[题目传送门](https://www.luogu.com.cn/problem/P3477)

发现居然跑到了最优解，于是写篇题解纪念一下，顺便严格证明了一下答案的式子。

# 分析
如果 $a_i$ 两两不同，那么就变成[这题](https://www.luogu.com.cn/problem/P5367)，我们可以从这道题里借鉴一些经验：按照从左到右的顺序扫描每一个 $a_i$，统计若第 $i$ 位放置**在 $i$ 位置后且比 $a_i$ 小的数**能产生多少种排列方式，累加到答案里，然后钦定第 $i$ 位放置 $a_i$，继续考虑下一位。容易证明这样的做法是对的。

本题的关键就是求出若第 $i$ 位放置**在 $i$ 位置后且比 $a_i$ 小的数**能产生多少种排列方式。~~学过高中数学排列组合的都知道~~，对于一个可重集 $S=\{n_1\cdot a_1,n_2\cdot a_2,\cdots,n_k\cdot a_k\}$ 是由 $n_1$ 个 $a_1$，$n_2$ 个 $a_2$，$\cdots$，$n_k$ 个 $a_k$ 组成的多重集，记 $n=\sum\limits_{i=1}^k n_i$，$S$ 的全排列个数为：
$$\frac{n!}{\prod\limits_{i=1}^k n_i!}$$

这式子挺好理解的，就是先全排列，然后把重复的除掉（也可以设答案然后利用乘法原理得到全排列，再把乘的东西除过去）。

那么我们假设现在枚举到第 $i$ 位了，后面有 $s_i$ 个数比 $a_i$ 小，假设这些数分别为 $b_1,b_2,\cdots,b_{s_i}$，这里重复的也一起算了（换句话说 $b_j$ 之间可能会互相重复）。我们考虑第 $i$ 位放置 $b_j$ 产生的贡献，记 $\operatorname{cnt}_k$ 表示数 $k$ 在 $b_1,b_2,\cdots,b_{s_i}$ 中出现了多少次。那么此时贡献为 
$$\frac{(n-i)!}{(\operatorname{cnt}_{b_j}-1)!\prod\limits_{k\neq b_j}  \operatorname{cnt}_k!}=\frac{\operatorname{cnt}_{b_j}(n-i)!}{\prod\limits_{k}  \operatorname{cnt}_k!}$$

由于相同的 $b_j$ 的贡献相同且只应该被计算一次，故第 $i$ 位所产生的答案为 $\sum \frac{\operatorname{cnt}_{b_j}(n-i)!}{\prod\limits_{k}  \operatorname{cnt}_k!}=\frac{s_i(n-i)!}{\prod\limits_{k}  \operatorname{cnt}_k!}$。仔细观察这个式子，发现分母从后往前扫要更容易计算，因为每次只需要考虑多增加的 $\operatorname{cnt}_{a_i}$。分子中的 $(n-i)!$ 容易计算，而 $s_i$ 可以用权值树状数组计算，所以式子的贡献就都可以计算出来。

不过此题还是一个难点就是模数不一定与分母互质，换句话说，分母不一定存在逆元。注意到，上述式子在不取模的情况下实际上是个整数，所以我们可以将分母与模数不互质的部分先与分子进行约分，剩下的部分用扩展欧几里得求出逆元拼在一起即可。

具体地，我们对 $m$ 质因数分解，容易证明分解出来的质数个数不超过 $9$ 个，每次将分母拆成两部分：与这些质数互质的部分和不互质部分，互质的部分使用逆元解决，不互质的部分与分子约分再和互质的部分求出的结果相乘即得到答案（具体可以看代码）。

为了让代码~~跑到最优解~~更快，我们可以提前预处理每个质数的指数幂，至于需要处理多大的指数幂，我们可以求出一个较准确的上界（~~都是为了代码效率~~）。因为 $2$ 的幂次应该出现的最多，所以直接考虑 $2$ 的幂次的上限。若答案式子中分母为 $1$，而分子取到最大值 $(n-1)(n-1)!$，那么此时可以达到上限，令 $n=2^k+1$（$k$ 为某个正整数），则幂次的上限应该是 $\lfloor\log_2n\rfloor+\lfloor\frac{n}{2}\rfloor+\lfloor\frac{n}{2^2}\rfloor+\lfloor\frac{n}{2^3}\rfloor+\cdots=k+n-1$，处理到 $n+19$ 一定可以满足条件。虽然预处理到 $n$ 也可以过，但是会被下面这组数据 hack 掉：

```
input:
17 382205952
9 8 7 6 5 4 3 2 1 10 11 12 13 14 15 16 17

output:
217696897
```

  时间复杂度 $O(n\omega(m)\log n)$（$\omega(m)$ 表示 $m$ 质因数分解后质因数的个数，这里 $\omega(m)\le 9$），实际运行时间远远到不了这个上界。

# 代码实现
```cpp
#include<bits/stdc++.h>
using namespace std;
typedef long long ll;
const int N=3e5+20;
int n,m,s,maxx,a[N],c[N],ans=1,res=1;//ans初始值为1是因为是计算排名，所以要加上自己，res表示分子和分母互质的部分对m取模的结果
int cnt[N],t[10],po[10][N];
vector<int> p;//存质数
void update(int x,int y){while(x<=maxx)c[x]+=y,x+=x&(-x);}
int query(int x){int res=0;while(x)res+=c[x],x-=x&(-x);return res;}//树状数组基本操作

void init(int x)//质因数分解m
{
	for(int i=2;i*i<=x;i++)
		if(x%i==0)
		{
			p.push_back(i);
			while(x%i==0) x/=i;
		}
	if(x>1) p.push_back(x);
	s=p.size();
	for(int i=0;i<s;i++)
	{
		po[i][0]=1;
		for(int j=1;j<n+20;j++) po[i][j]=1ll*po[i][j-1]*p[i]%m;
	}//预处理每个质数的幂次
}

void exgcd(int x,int y,ll &a,ll &b)
{
	if(y==0) {a=1,b=0;return;}
	exgcd(y,x%y,a,b);
	ll c=a;a=b;b=c-b*(x/y);
}

int inv(int x)//求逆元
{
	ll a,b;
	exgcd(x,m,a,b);
	return (a%m+m)%m;
}

void add(int x,int f)//约分函数，f=1表示分子,f=-1表示分母
{
	if(x==0) return;
	for(int i=0;i<s;i++)
	{
		int tot=0;
		while(x%p[i]==0) tot++,x/=p[i];
		t[i]+=f*tot;
	}
	if(f==1) res=1ll*res*x%m;
	else res=1ll*res*inv(x)%m;
}

int calc()//计算约分后的结果
{
	int res=1;
	for(int i=0;i<s;i++) res=1ll*res*po[i][t[i]]%m;
	return res;
}

int main()
{
	scanf("%d%d",&n,&m);
	init(m);
	for(int i=1;i<=n;i++) scanf("%d",&a[i]),maxx=max(maxx,a[i]);
	for(int i=n;i;i--)
	{
		update(a[i],1);
		int s=query(a[i]-1),x=++cnt[a[i]];
		add(n-i,1);add(x,-1);
		if(!s) continue;
		else add(s,1),ans=(ans+1ll*res*calc()%m)%m,add(s,-1);//注意这里要先加上s的贡献，再消去s的贡献，因为除去s的那一坨可能不是整数
	}
	printf("%d\n",ans);
	return 0;
}
```
