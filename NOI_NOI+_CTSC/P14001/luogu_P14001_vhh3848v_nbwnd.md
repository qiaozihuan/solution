### simple solution

存在简单做法。

$i+j+k \equiv 0 \mod m$ 直接构造即可。

显然对于 $(i,j)$ 只会对应一个 $k$，我们只要钦定顺序就不会重。

### Steiner 三元系

但是我们考虑 Steiner 三元系。

这个东西解决的是对于一个大小为 $N$ 的完全图，选出若干个三元环，对于点对 $(i,j)(i<j)$ 只存在恰好一个三元环中。

这个东西有一个充要条件 $N\equiv 1,3 \mod 6$，证明：

考虑一个选出的三元环集合大小为 $|S|$，那么有 $3|S|=\binom{n}{2}$。

因此我们得到 $|S|\equiv 1,3,4 \mod 6$，又因为 $(i,j,k)$ 中至少包含两条存在 $i$ 的边，所以 $|S|-1\equiv 0\mod 2$，因此 $|S|\equiv 1,3 \mod 6$。

现在考虑构造，我们先学习一下前置知识。

关于拟群，我们定义一个集合 $S$ 其中对于二元运算 $\oplus$ 存在以下性质：

$$
a\oplus x=b,y\oplus a=b(a,b\in S)
$$

我们称这是拟群 $(S,\oplus)$。

容易发现对于拟群 $(S,\oplus)$ 的运算表，是一个拉丁矩阵。

定义对称拟群满足 $a\oplus b=b\oplus a$。

定义幂等拟群，满足对于 $\forall i\in S,i\oplus i=i$。

定义 $2n$ 阶的半幂等拟群，满足对于存在 $n$ 对 $(i,j) (i\ne j)$ 满足 $i\oplus i=i,j\oplus j=i$。

定理：不存在 $2n$ 阶的对称幂等拟群。

证明：

考虑 $i\oplus i=i$ 只会出现一次，但是对于一个点对 $(j,k)$ 其中 $j\oplus k=i$ 一定会出现两次，因为可以交换顺序，那么等于 $i$ 的位置就有奇数次，所以不合法。

考虑构造 $2n+1$ 阶的对称幂等拟群。

直接定义运算 $a\oplus b\equiv\frac{a+b}{2} \mod (2n+1)$ 即可，正确性显然。

显然半幂等堆成拟群只能是 $2n$ 阶的，我们来构造一下，那么有：

$$
f(2i)=i\\
f(2i+1)=n+i\\
f(i)=f(i\bmod 2n)\\
a\oplus b=f(a+b)
$$

显然这就是一个置换，不难证明是满足条件的。

然后我们考虑构造一下 $|S|\equiv 3 \mod 6$ 的情况。

设 $n=\lfloor\frac{|S|}{6}\rfloor$。

我们把点分为 $3$ 组，每组 $2n+1$ 个点。

设 $f(i,j)$ 表示第 $j$ 组中第 $i$ 个点。

分为两类构造：

$$
\{f(i,0),f(i,1),f(i,2)\}\\
\{f(i,k),f(j,k),f(i\oplus j,k+1\bmod 3)\}
$$

我们令 $\oplus$ 是满足对称幂等拟群的的二元运算。

显然三元环的数量是：

$$
cnt=2n+1+3\binom{2n+1}{2}=\frac{|S|(|S|-1)}{6}
$$

考虑点对 $\{f(a,b),f(c,d)\}$ 不重。

分类讨论三种情况。

1. $a=c,b\ne d$：显然第一类中就已经讨论完了。
2. $a\ne c,b=d$：显然第二类中的前两个点就包含的所有情况。
3. $a\ne c,b\ne d$：显然我们可以构造这个二元运算使得这个运算表是一个对称幂等拟群，这个也就构造出来了。

接下来是 $|S|\equiv 1 \mod 6$ 的情况。

依旧分为 $3$ 部分，每组 $2n$ 个点，剩下一个点为 $p$。

考虑构造：

$$
\{f(i,0),f(i,1),f(i,2)\} i\in[1,n]\\
\{p,f(i,j),f(n+i,j+1\bmod 3)\} i\in[1,n]\\
\{f(i,k),f(j,k),f(i\oplus j,k+1\bmod 3)\} 1\le i <j \le 2n
$$

我们令 $\oplus$ 是满足对称半幂等拟群的的二元运算。

证明同上，读者自证不难。

但是 $M$ 不太对呀。

由于我们的答案比较多，所以删去一点也能过，我们可以考虑放大 $M$ 变为 $M+1$ 然后删除不合法的，也可以考虑缩小 $M$，变成 $M-1$ 也能过。

毕竟这个做法可以构造更多的方案。

不要忘了 $(i,i,i)$ 也可以表示一个数，即使它不是三元环。

### code

这是做法二的代码，但是注意到，二元运算可能不是上文所提及的，我们只需要满足条件的二元运算即可。

:::info[code]
```cpp
int id[N][4];
int a[N][N];
int ans[N][N];
struct node
{
	int a,b,c;
};
vector<node> res;
node stk[M];
int top;

void get(int n)
{
	if(n%6==3)
	{
		for(int i=1;i<=n/3;i++)
			for(int j=1;j<=3;j++)
				id[i][j]=(i-1)*3+j;
		for(int i=1;i<=n/3;i++)
		{
			int l=i,r=i;
			while(!a[l][r])
			{
				a[l][r]=i;
				l--,r++;
				if(l==0) l=n/3;
				if(r==n/3+1) r=1;
			}
		}
		for(int i=1;i<=n/3;i++)
			for(int j=i;j<=n/3;j++)
			{
				if(i==j) res.push_back({id[i][1],id[i][2],id[i][3]});
				else
				{
					for(int k=1;k<=3;k++)
						res.push_back({id[i][k],id[j][k],id[a[i][j]][(k)%3+1]});
				}
			}
	} 
	else
	{
		for(int i=1;i<=(n-1)/3;i++)
			for(int j=1;j<=3;j++)
				id[i][j]=(i-1)*3+j;
		int p=n;
		for(int i=1;i<=(n-1)/6;i++)
		{
			int l=i,r=i;
			while(!a[l][r])
			{
				a[l][r]=i;
				l--,r++;
				if(l==0) l=(n-1)/3;
				if(r==(n-1)/3+1) r=1;
			}
		}
		for(int i=(n-1)/6+1;i<=(n-1)/3;i++)
		{
			int l=i-(n-1)/6+1,r=i-(n-1)/6;
			while(!a[l][r])
			{
				a[l][r]=i;
				l--,r++;
				if(l==0) l=(n-1)/3;
				if(r==(n-1)/3+1) r=1;
			}
		}
		for(int i=1;i<=n/3;i++)
		{
			for(int j=i;j<=n/3;j++)
			{
				if(i==j&&i<=n/6)
					res.push_back({id[i][1],id[i][2],id[i][3]});
				else if(i!=j)
				{
					for(int k=1;k<=3;k++)
						res.push_back({id[i][k],id[j][k],id[a[i][j]][(k)%3+1]});
				}
			}
			if(i<=n/6)
			{
				for(int k=1;k<=3;k++)
					res.push_back({p,id[i][k],id[n/6+i][(k-1+3-1)%3+1]});
			}
		}
	}
}

int setup(int m)
{
	if(m%6==2)
	{
		get(m+1);
		for(auto v:res)
			if(v.a!=m+1&&v.b!=m+1&&v.c!=m+1)
				stk[++top]=v;
	}
	else if(m%6==0)
	{
		get(m+1);
		for(auto v:res)
			if(v.a!=m+1&&v.b!=m+1&&v.c!=m+1)
				stk[++top]=v;
	}
	else if(m%6==4)
	{
		get(m-1);
		for(auto v:res)
			stk[++top]=v;
	}
	for(int i=1;i<=m;i++) stk[++top]={i,i,i};
	for(int i=1;i<=top;i++) 
	{
		ans[stk[i].a][stk[i].b]=i;
		ans[stk[i].b][stk[i].a]=i;
		ans[stk[i].a][stk[i].c]=i;
		ans[stk[i].c][stk[i].a]=i;
		ans[stk[i].c][stk[i].b]=i;
		ans[stk[i].b][stk[i].c]=i;
	}
	return top;
}

vector<int> encode(int n)
{
	vector<int> res;
	res.push_back(stk[n].a);
	res.push_back(stk[n].b);
	res.push_back(stk[n].c);
	return res;
}

int decode(int X, int Y)
{
	return ans[X][Y];
}
```
:::
