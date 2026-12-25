给出一个看起来不太一样的做法。

先打表并尝试 $n=3$ 的情况，尝试找出规律。

对 $n=3$ 有 

$$\begin{array}{}

 & & (3,2,1) \\
 & & \updownarrow \\
(2,1,3) &\rarr &(2,3,1) \\
(3,1,2) &\rarr &(1,3,2) \\
 & & \updownarrow \\
 & & (1,2,3)
\end{array}
$$

这即为其操作情况，需要发现的是，每个操作内部都有 $1,2$ 相对顺序不变，而只是 $3$ 在其中腾挪，因而 $p_i=1$ 和 $p_i=2$ 可能成为问题的焦点。

接下来我们查看打表结果，试着进行讨论。

对 $n\le 3$ 的讨论是简单的 $(\text{Case.1})$，然后发现其上真正无解的情况只有 $a_n=1(\text{Case.2})$，无法 $c\le n$ 的情况只有 $(2,1,3,4)(\text{Case.3})$，需要用到五次操作。

我们希望 $p_1=1$，这样后面就可以每次向前交换了，直接实现，次数是 $n-f(n)$，其中 $f(n)$ 代表置换环数，也就是说，如果某位置满足 $p_i=i$ 或我们能够证明剩余位置至少存在两个置换环即可将操作次数减一

下面我们考虑如何令 $p_1=1$。

如果 $p_1=1(\text{Case.4.1})$ 直接解决，如果 $rk_1<rk_2$ 即 $1$ 在 $2$ 前，则 $p_1>2$，做 $\text{opr}(1,rk_1,rk_2)$ 即可 $(\text{Case.4.2})$。

**对这两种情况，$c \le 1+(n-2)\le n$，这是因为 $1$ 后的 $n-1$ 个元素最多需要 $n-2$ 的操作次数。**

观察 $(2,1,3,4) \rarr (2,3,1,4) \rarr (3,2,1,4) \rarr (3,4,1,2) \rarr (1,4,3,2)$ 的过程，我们先将一个 $3$ 挪到了 $2$ 的前部，再用一步操作将 $2$ 移到了 $1$ 的后面，改变了 $1$ 与 $2$ 的相对顺序。

那如果我们造出的是 $(4,2,1,3)$ 这样的东西怎么办呢？这种情况下我们直接对值为 $(4,1,3)$ 的位置进行操作即可将 $1$ 扔到最前面。

于是我们做出了一个可行解。第一步如果 $2$ 前面没有内容，则从 $2$ 与 $1$ 中间，或者 $1$ 的后面拿出一个数移动到 $2$ 的前面。第二步，如果 $p_1>p_r$（其中 $r$ 是我们选取的某个 $r>rk_1$）则 $\text{opr}(1,rk_1,r)$，否则 $\text{opr}(1,rk_2,r)$，然后 $\text{opr}(1,rk_1,r)$，即可将 $1$ 放到开头。

然而，这样的做法由于最多四次操作后仅能保证 $1$ 归位，只能保证 $n+2$ 的操作次数，我们还需要在此基础上精细实现选取。

### 精细实现

$\text{Case.5.1}$ 上述情况中若 $2$ 之前有元素，即 $2$ 不在开头，则无需“第一步”，此时 $c\le 2+(n-2) =n$。

$\text{Case.5.2}$ 若开头为 $2,1$，如果后面单增则有 $c=5 \le n$，否则我们选取第一个 $p_i>p_{i+1}$，并在其上做“第一步”，“第二步”一定满足后一种情况，且结束时 $2$ 归位，故 $c\le 3+(n-2-1)=n$。

$\text{Case.5.3}$ 若 $2$ 和 $1$ 中间有元素，我们选择 $rk_{\max\{p_{rk_2+1},\cdots,p_{rk_1-1}\}}$ 和 $rk_{\min\{p_{rk_1+1},\cdots,p_n\}}$ 两位置作为所谓的 $3$ 和 $4$ 进行操作，即两个数字间的最大值和 $1$ 后的最小值。下面证明操作次数。

$\text{Case.5.3.1}$ 若 $\max\{p_{rk_2+1},\cdots,p_{rk_1-1}\} > \min\{p_{rk_1+1},\cdots,p_n\}$，则“第二步”一定满足后一种情况，$c \le 2+(n-2) =n$。

$\text{Case.5.3.2}$ 否则令 $\max\{p_{rk_2+1},\cdots,p_{rk_1-1}\}=n-1$，则序列一定呈 $[2],\cdots,[n-1],\cdots,[1],\cdots,[n],\cdots$ 的形态，变换后变为 $[1],\cdots,[n],\cdots,[n-1],\cdots,[2],\cdots$，此时注意到原序列中 $2$ 和 $1$ 之间恰好遍历前 $n-1$ 的所有元素，故 $n-1$ 在该操作后恰被放到正确的位置，于是 $c\le 3+(n-2-1)=n$。

于是我们完成了全部情况的讨论

### 代码（附打表器）

```cpp
#include<cstdio>
#include<algorithm>
#include<cassert>
const int N=2e6+7;
int ci[N],cj[N],ck[N],p[N],cc;
int rk[N];
inline void opr(int i,int j,int k)
{
	assert(i<j&&j<k);
	ci[++cc]=i;cj[cc]=j;ck[cc]=k;
	if(p[i]>p[k])std::swap(p[i],p[j]);
	else std::swap(p[j],p[k]);
}
void sftfir(int n)
{
	for(int i=1;i<=n;++i)rk[p[i]]=i;
	if(p[1]==1)return;
	if(rk[2]>rk[1])return opr(1,rk[1],rk[2]);
	int t2=rk[2],t1=rk[1],Y=rk[1]+1;
	if(p[1]==2)
	{
		if(p[2]!=1)
		{
			int ps=std::max_element(p+2,p+rk[1])-p;
			Y=std::min_element(p+rk[1]+1,p+n+1)-p;
			
			opr(1,ps,rk[1]);t2=ps;
			//if p[mx]>p[mx] ok 2+(n-2)<=n
			//else n-1 escaped swap
			
			//todo 2 xxx 1 n situation.
		}
		else
		{
			int ps=3;
			for(int i=3;i<n;++i)if(p[i]>p[i+1]){ps=i;break;}
			opr(1,2,ps);opr(1,2,ps);t2=2;t1=ps;Y=ps+1;
		}
	}
	
	//send some>2 to p[1]
	if(p[1]>p[Y])opr(1,t1,Y);
	else
	{
		opr(1,t2,Y);
		opr(1,t1,Y);
	}
}
bool chk(int n,int L)
{
	cc=0;if(n==1)return 1;
	if(n==3&&p[1]==2&&p[2]==1&&p[3]==3)return 0;
	if(p[n]==1)return 0;
	if(n<=3)
	{
		if(p[1]==3)opr(1,2,3);
		if(p[2]==3)opr(1,2,3);
		return 1;
	}
	
	if(n==4&&p[1]==2&&p[2]==1&&p[3]==3&&p[4]==4)
	{
		if(L==n)return 0;
		opr(1,2,3);opr(1,2,3);
		opr(1,2,4);opr(1,3,4);
		opr(1,2,4);
		return 1;
	}
	
	sftfir(n);
	
	//can to end,opr<=L?
	for(int i=1;i<=n;++i)rk[p[i]]=i;
	for(int i=2;i<=n;++i)if(p[i]!=i)
	{
		int t=rk[i];
		opr(1,i,rk[i]);
		rk[p[t]]=t;
	}
	return 1;
}
int main()
{
	int T;scanf("%d",&T);
	while(T--)
	{
		int n,L;scanf("%d%d",&n,&L);
		for(int i=1;i<=n;++i)scanf("%d",p+i);
		if(!chk(n,L))puts("-1");
		else
		{
			printf("%d\n",cc);
			for(int i=1;i<=cc;++i)
				printf("%d %d %d\n",ci[i],cj[i],ck[i]);
		}
	}
	return 0;
}
```

```cpp
#include<cstdio>
#include<array>
#include<algorithm>
#include<queue>
#include<cstring>
#include<map>
const int N=1e5+7;
typedef std::array<int,10> arr;
std::map<arr,int> mp;arr vl[N];int cnt=0;
std::vector<int> to[N];int lst[N],dis[N];bool vis[N];
void bfs(int x)
{
	memset(vis+1,0,cnt*sizeof*vis);
	std::queue<int> que;que.push(x);vis[x]=1;lst[x]=dis[x]=0;
	while(!que.empty())
	{
		int i=que.front();que.pop();
		for(int v:to[i])if(!vis[v])vis[v]=1,lst[v]=i,dis[v]=dis[i]+1,que.push(v);
	}
}
int main()
{
	freopen("w.out","w",stdout);
	int n=5;arr nw{0};
	for(int i=1;i<=n;++i)nw[i]=i;
	do vl[++cnt]=nw,mp[nw]=cnt;
	while(std::next_permutation(&nw[1],&nw[n+1]));
	for(int I=1;I<=cnt;++I)
	{
		for(int i=1;i<=n;++i)
			for(int j=i+1;j<=n;++j)
				for(int k=j+1;k<=n;++k)
		{
			nw=vl[I];
			if(nw[i]>nw[k])std::swap(nw[i],nw[j]);
			else std::swap(nw[j],nw[k]);
//			printf("%d -> %d [i=%d j=%d k=%d]\n",I,mp[nw],i,j,k);
			to[I].push_back(mp[nw]);
		}
	}
#define sl(x) vl[x][1],vl[x][2],vl[x][3],vl[x][4],vl[x][5],vl[x][6]
#define sf "%d%d%d%d%d%d"
	for(int I=1;I<=cnt;++I)
	{
		bfs(I);
//		if(!vis[1]||dis[1]<n)continue;
		
		printf("I=%d " sf "\n",I,sl(I));
//		if(vl[I][n]!=1&&!vis[1])puts("!");
//		if(vl[I][n]==1&&vis[1])puts("!");
		if(!vis[1])puts("Error.");
		else
		{
			for(int x=1;x;x=lst[x])
				printf(" x=%d " sf "\n",x,sl(x));
		}
		puts("");
	}
	return 0;
}
```
