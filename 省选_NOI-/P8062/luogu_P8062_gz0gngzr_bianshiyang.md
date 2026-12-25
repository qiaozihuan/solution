[题目传送门](https://www.luogu.com.cn/problem/P8062)

# 分析
看到这题发现有个东西很棘手，就是要求出**给定字典序** $p_i$ 情况下小于等于 $B$ 的个数，这个给我的第一反应是直接按照 $p$ 重排 $B$，然后顺着做一个类似数位 DP 的东西就完了，然后逐渐发现事情开始不对劲。（~~如果真这么简单这也就只能当个绿题~~）

上述做法有一个缺陷就是题目中给定的约束条件，也就是危险数对，因为这个是按照正常字典序给的，所以我们重排之后再 DP 就不知道咋转移了，因为重排后使得之前相邻的两个数分开了，所以这中间的方案数我们算不了（~~当然也可能是因为我太菜了~~）。大家可以画图感受一下总之不是很好转移，如果这里实在感受不出来就算了，~~反正不是重点~~。

接下来进入正题，我们可以试着让问题简单一点，考虑给定的字典序就是正常的字典序的情况（也就是按照顺序依次比那种），那是不是很好 DP。具体地，我们设状态 $f_{i,j}$，其中 $j\in \{1,2,3\}$ 表示前 $i$ 位已经填好且第 $i$ 位填了数字 $j$ 的方案数，那么转移就是：

$f_{i,j}=\sum_{k\in \{1,2,3\}\land ok(k,j)} f_{i-1,k}$

其中 $ok(i,j)$ 表示 $i$ 与 $j$ 不构成危险数对。

在给定字典序是正常字典序时我们顺着扫一遍答案就出来了，这是简单的，接下来考虑一般情况。

我们可以像数位 DP 一样依次考虑在字典序 $p$ 意义下的从高往低位，比如现在考虑到第 $i$ 位，需要保证第 $p_1\sim p_{i-1}$ 位都相等，然后分类讨论。记数 $A$ 为合法的帅气数，如果第 $p_i$ 位有 $A_{p_i}<B_{p_i}$，那么第 $p_i$ 位的状态只能填更小的数，相当于舍弃了所有 $j\geq B_{p_i}$ 的数；而如果第 $i$ 位有 $A_{p_i}=B_{p_i}$，我们要强制第 $i$ 位为 $B_{p_i}$，然后按照同样的思考方式考虑第 $i+1$ 位即可（不难看出这个子问题与原问题的描述一致）。朴素的想法就是每次修改完再用一次 $O(N)$ 的时间求出此时的所有方案数，然后累加到答案里去，但这样子复杂度就是 $O(N^2)$ 了，得考虑优化。

观察上述过程，我们的 DP 转移方程没有变，只是有些决策被我们省去了，比如说第 $p_i$ 位的决策可能省略了大于等于 $B_{p_i}$ 的决策，也可能需要强制等于 $B_{p_i}$，就是相当于舍去了不等于 $B_{p_i}$ 的所有决策。像这样只是决策发生改变而 DP 总体状态和转移不变的 DP 可以使用动态 DP 的方法进行更新（~~这个定义不太严谨是笔者口胡的~~），也就是说我们没有必要每次修改都重新进行一次 DP，而是动态使用数据结构等快速维护受影响的 DP 值。动态 DP 最常用的就是数据结构维护矩阵的方式，这题也适用，观察发现这题数字的值域非常小只有 $1,2,3$ 这三种值，所以可以用一个 $3\times 3$ 的矩阵保存每一步的决策，用矩阵乘法代替转移就可以高效的进行 DP 了（乘一次就相当于转移一次）。考虑每次修改操作和查询操作，发现需要一个支持动态修改某个矩阵和区间查询矩阵乘积的数据结构，线段树就很合适了，可以让线段树的每个节点维护一个矩阵。时间复杂度 $O(n^3N\log N)$，$N$ 同题目描述，$n$ 为矩阵大小，这里 $n=3$。

如果之前没有做过动态 DP 的可以试试这个[模板题](https://www.luogu.com.cn/problem/SP1716)，是动态维护区间最大字段和的好题（挺板子的），好像就[这一位老哥](https://www.luogu.com.cn/article/6j2rn2e8)用线段树维护矩阵的方法做，其他传统线段树维护的方法已经烂大街了（不过刚学线段树的也可以拿这题练手）。

# 代码实现
具体地一些修改矩阵的细节希望读者能先自己完成，实在遇到困难再来看代码，否则代码细节处理不好会非常吃亏（亲身感受）！

```cpp
#include<bits/stdc++.h>
using namespace std;
const int N=4e5+10;
const int mo=1e9+7;
int n,m,p[N],x,ans;
char b[N];

struct Matrix{
	int a[4][4],r,c;
	void init(int x,int y){r=x,c=y;memset(a,0,sizeof(a));}
	friend Matrix operator*(Matrix x,Matrix y)
	{
		Matrix z;z.init(x.r,y.c);
		for(int i=1;i<=z.r;i++)
			for(int j=1;j<=z.c;j++)
				for(int k=1;k<=z.c;k++) z.a[i][j]=(z.a[i][j]+1ll*x.a[i][k]*y.a[k][j]%mo)%mo;
		return z;
	}
}tr[N<<2],A,a[N];//tr就是线段树，A是初始状态矩阵，ai表示第i个状态矩阵

void pushup(int k)
{
	tr[k]=tr[k<<1]*tr[(k<<1)|1];
}

void build(int k,int l,int r)
{
	if(l==r)
	{
		tr[k]=a[l];
		return;
	}
	int mid=(l+r)>>1;
	build(k<<1,l,mid);build((k<<1)|1,mid+1,r);
	pushup(k);
}

void update(int k,int l,int r,int a,Matrix b)
{
	if(l==r)
	{
		tr[k]=b;
		return;
	}
	int mid=(l+r)>>1;
	if(a<=mid) update(k<<1,l,mid,a,b);
	else update((k<<1)|1,mid+1,r,a,b);
	pushup(k);
}

int main()
{
	scanf("%d",&n);
	for(int i=1;i<=n;i++) scanf("%d",&p[i]);
	A.init(1,3);//a1我们初始化成一个行向量表示dp[1][1]，dp[1][2]，dp[1][3]
	for(int i=1;i<=3;i++) A.a[1][i]=1;
	a[1]=A;
	A.init(3,3);
	for(int i=1;i<=3;i++) for(int j=1;j<=3;j++) A.a[i][j]=1;
	scanf("%d",&m);
	while(m--)
	{
		scanf("%d",&x);
		int aa=x/10,bb=x%10;
		A.a[aa][bb]=0;//把所有危险数对决策都去掉，由于是有序数对所以不用存成双向的
	}
	for(int i=2;i<=n;i++) a[i]=A;//初始决策都是A
	build(1,1,n);
	scanf("%s",b+1);
	for(int i=1;i<=n;i++)
	{
		if(i>1)//这一步表示强制让p[i-1]的位置为B[p[i-1]]
		{
			Matrix B=a[p[i-1]];//这里要用a[p[i-1]]来继续删除决策，而不是A，否则1位置就会出现点问题，下文同理
			for(int j=1;j<=B.c;j++)
				if(j!=b[p[i-1]]-'0')
					for(int k=1;k<=B.r;k++) B.a[k][j]=0;
			update(1,1,n,p[i-1],B);
		}
        //这一步表示第p[i]位只能选比B[p[i]]小的数
		Matrix B=a[p[i]];
		for(int j=1;j<=B.c;j++)
			if(j>=b[p[i]]-'0')
				for(int k=1;k<=B.r;k++) B.a[k][j]=0;
		update(1,1,n,p[i],B);
		for(int j=1;j<=3;j++) ans=(ans+tr[1].a[1][j])%mo;//查询dp[n][1]+dp[n][2]+dp[n][3]
	}
	ans=(ans+1)%mo;//由于B本身算不到因为最后的矩阵全是0，所以要加上B本身
	printf("%d\n",ans);
	return 0;
}
```
