## 数位 DP 记忆化搜索

记得这是老师给我讲数位 dp 时的第一道例题。

[题目传送门](https://www.luogu.com.cn/problem/P6669)

### 问题的转化

看到组合数，就想到了一个和组合数相关的定理——卢卡斯定理。


$ C _ {n} ^ {m} \bmod p = C _ {\frac{n}{p}} ^ \frac{m}{p} \times C _ {n \bmod p} ^ {m \bmod p} \bmod p$

可以带数进去算，比如这是 $n=60, m=12, p=5$ 的情况：

$C _ {61} ^{31} \bmod 5 = C _ {12} ^ {6} \times C _ {1} ^ {1} \bmod 5$ 

我们就会发现 $C _ {12} ^ {6}$ 还可以继续拆分，于是式子就变成了这样：

$C _ {61} ^{31} \bmod 5 = C _ {2} ^{1} \times C_{2} ^{1} \times C_{1}^{1} \bmod 5$

现在所有组合数都没法在往下拆分了，于是聪明的你也许会发现在这个时候**所有的数都是小于 $p$ 的**。

所有的数都是小于 $p$ 的，你会想到什么？

对，就是 $p$ 进制！

所以，我们就有了一个大致的思路：要先将 $n$ 和 $m$ 转换成 $p$ 进制。

然后，我们再回头看上面的式子，思考一下，这个式子什么时候它的值是等于 $0$ 的？

对，没错，就是当 $m > n$ 时，式子的值为 $0$，也就是 $C _ {n} ^{m}$ 是 $p$ 的倍数。

于是，问题就变成了：求有多少个 $p$ 进制数 $i$ 和 $j$，满足 $i$ 小于等于 $n$ 且 $j$ 小于等于 $\min(i,m)$。

判断 $i$ 和 $j$ 是否满足题目条件，就只需要看看 $p$ 进制下的 $i$ 的某一数位是否小于 $p$ 进制下的 $j$ 的对应数位。

所以可以用数位 DP 来解决这个问题。

### 解题方法

我们就可以设置 dp 数组的状态了：

$f(pos,bj,fl,l1,l2)$ 表示该状态下合法的组合数对有多少个。

$pos$ 表示当前还剩 $pos$ 位未填，$bj$ 表示当前的 $i$ 是否小于 $j$，$fl$ 表示前面填的 $i$ 和 $j$ 的每一位是否是相同的，$l1$ 表示第一个数是否有最高位限制，$l2$ 表示第二个数是否有最高位限制。

**记得多组数据，要初始化！**

AC 代码：

```cpp
#include<bits/stdc++.h>
using namespace std;
#define int long long
int q,k;
long long n,m;
int a[101],b[101],la,lb;
int f[101][2][2][2][2];
long long mod=1e9+7;
int dfs(int pos,int bj,int fl,int l1,int l2)
{
	if(pos==0)
	{
		return bj;
	}
	
	if(f[pos][bj][l1][l2][fl]!=-1)
		return f[pos][bj][l1][l2][fl];
	
	int up1=k-1,up2=k-1;
	if(l1)up1=a[pos];
	if(l2)up2=b[pos];
	
	int ans=0;
	for(int i=0;i<=up1;i++)
	{
		for(int j=0;j<=up2;j++){
			if(fl==0)
			{
				if(i!=j)//如果i和j的当前位不一样，那么我们就要改变fl的值
					if(i>j)//如果i>j，那么我们就要改变bj的值
					{
						ans+=dfs(pos-1,bj | (i<j),1,l1&&i==up1,l2&&j==up2);
						ans%=mod;
					}	
					else
						continue;
				else{
					ans+=dfs(pos-1,bj | (i<j),0,l1&&i==up1,l2&&j==up2);
					ans%=mod;
				}
					
			}
			else{
				ans+=dfs(pos-1,bj | (i<j),fl,l1&&i==up1,l2&&j==up2);
				ans%=mod;
			}
			ans=(ans+mod)%mod;	
		}
	}
	ans%=mod;
	f[pos][bj][l1][l2][fl]=ans;
	
	return ans;
}
main()
{
	cin>>q>>k;
	while(q--)
	{
		memset(f,-1,sizeof f);
        memset(a,0,sizeof a);
        memset(b,0,sizeof b);
		scanf("%lld%lld",&n,&m);
		la=0,lb=0;
		while(n)
		{
			a[++la]=n%k;
			n/=k;
		}
		while(m)
		{
			b[++lb]=m%k;
			m/=k;
		}
		cout<<dfs(max(la,lb),0,0,1,1)<<endl;
	}
}

```
