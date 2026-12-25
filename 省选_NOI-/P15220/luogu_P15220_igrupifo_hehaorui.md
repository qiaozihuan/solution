## 思路

根据数据范围很容易就能想到一个状态压缩的 DP。

设 $f_{i,S}$ 表示现在我们转移到了第 $i$ 列而第 $i$ 列的状态为 $S$ 的方案数，由于 $0\le N \le 8$ 所以很容易想到构造一个 $0/1$ 状态 $S$：$0$ 代表这一位是空闲的格子，$1$ 代表这一位是被上一列 "捅" 过来而占领的格子。这时候一个 $O(n \times m)$ 时间复杂度的 DP 状态就做好了，但是转移确实有一点麻烦，这时候运用惊人的注意力发现转移过程中系数只与起始状态 $S$ 和终止状态 $T$ 有关系，那么我们不妨设转移系数为 $A_{S,T}$，那么就可以得出
$$
f_{i+1,T}=f_{i,S} \times A_{S,T}
$$

进一步的

$$
f_{i+k,S}=f_{i,S} \times A_{S,T}^k
$$

而

$$
answer : f_{m,0}=f_{0,0} \times A_{0,0} ^ m
$$

已知 $f_{0,0}=1$ 所以我们只需要知道 $A$ 矩阵就可以推出答案了。

那 $A$ 矩阵怎么求呢？

* 当 $S$ 第 $row$ 位为 $1$ 时，易知 $T$ 的第 $row$ 位一定为 $0$。
* 当 $S$ 第 $row$ 位为 $0$ 时，分三种情况。  
  1.当前位置放一个小块。  
  2.当前位置连同下一列的放一个 $2 \times 1$ 的横长块。  
  3. 当前位置连同这一列的下一个位置放一个 $1 \times 2$ 的竖长块。当然这种情况需要特判一下。

然后 dfs 求出 $A$ 矩阵就可以了。

最后矩阵快速幂就做完了。

## 代码

```cpp
#include<bits/stdc++.h>

#define int long long

using namespace std;

const int mod=1e9;

struct matrix{
	int sz;
	int a[300][300];
	
	matrix()
	{
		memset(a,0,sizeof(a));
	}
}p;

int n,m;

int qs;
void dfs(int x,int now)
{
	if(x>n)
	{
		p.a[qs][now]++;
		return ;
	}
	if(qs&(1<<(x-1)))
		dfs(x+1,now);
	else
	{
		dfs(x+1,now|(1<<(x-1)));
		dfs(x+1,now);
		if(x<=n-1&&(!(qs&(1<<x))))
			dfs(x+2,now);
	}
}

matrix cc(matrix x,matrix y)
{
    matrix cj;
    cj.sz=x.sz; 
    for(int i=0;i<=x.sz;i++)
        for(int k=0;k<=x.sz;k++)
            if(x.a[i][k])
                for(int j=0;j<=x.sz;j++)
                    cj.a[i][j]=(cj.a[i][j]+x.a[i][k]*y.a[k][j])%mod;
    return cj;
}

matrix ksm(matrix a,int b)
{
	matrix mul;
	mul.sz=(1<<n)-1;
	for(int i=0;i<=(1<<n)-1;i++)
		mul.a[i][i]=1;
	while(b)
	{
		if(b&1)
			mul=cc(mul,a);
		a=cc(a,a);
		b>>=1;
	}
	return mul;
}

signed main()
{
	scanf("%lld%lld",&n,&m);
	
	p.sz=(1<<n)-1;
	for(int now=0;now<(1<<n);now++)
	{
		qs=now;
		dfs(1,0);
	}
	
	p=ksm(p,m);
	
	cout<<p.a[0][0]<<"\n";
	
	return 0;
}
```

祝 Ac 。
