## 题意
考虑定义非负整数间的“$ \subseteq $”，如果 $ a \subseteq b $，那么 $ a \land b = a $，其中 $ \land $ 表示二进制下的“与”操作。


考虑现在有一个无限大的空间，现在你在 $ (0, 0, 0) $，有三种位移操作。


一、$(x,y,z)\to(x',y,z)$ if $x\subseteq x'$  
二、$(x,y,z)\to(x,y',z)$ if $y\subseteq y'$  
三、$(x,y,z)\to(x,y,z')$ if $z\subseteq z'$  

由于来自东方的神秘力量，有些点被屏蔽了，也就是不能经过了。现在问你到某个点 $ (n, m, r) $ 的方案数，答案对 $ 998244353 $ 取模。


## 题解


还有点反套路的题。

首先先拼部分分！我会 $o=0$！

因为是高维空间，容易想到方案数似乎只和 $x,y,z$ 的位数有关。

设计 $f_{i,j,k}$ 表示 $x,y,z$ 的位数分别是 $i,j,k$ 的方案数。转移的时候选择一维转移：

$$
f_{i,j,k}=\sum_{x=1}^i f_{i-x,j,k}\binom{i}{x}+\sum_{x=1}^j f_{i,j-x,k}\binom{j}{x}+\sum_{x=1}^k f_{i,j,k-x}\binom{k}{x}
$$

这是容易的。

然后考虑正解！我会[经典 dp 蓝题](https://www.luogu.com.cn/problem/AT_dp_y)！

类比这题，设计 $g_i$ 为到达第 $i$ 个障碍点前没有经过障碍的方案数。

$$
g_i=[0\to i]-\sum_{j \to i} g_j[j\to i]
$$

其中 $[\to]$ 的写法表示从一个点到另一个点不限制的方案数，看得懂就行。这个东西都可以用之前算的东西写出来。

这里还是啰嗦一下这个容斥柿子的意义。考虑减去有限制的路径怎么算：

每一个点碰到一些点有几种方法，但是这些方法都有一个第一次经过的点 $j$，后面无论怎么走都是后面的事情，所以 $0 \to j$ 不能碰到点，$j\to i$ 就可以乱走了。

说的够多了，放代码：

```cpp
#include <bits/stdc++.h>
using namespace std;

const long long mod=998244353;
struct node{
	long long x,y,z;
}p[10007];
bool cmp(node a,node b){
	if(a.x!=b.x) return a.x<b.x;
	if(a.y!=b.y) return a.y<b.y;
	return a.z<b.z;
}
long long a,b,c;
long long n;
int co[65][65];
long long f[65][65][65];
long long g[10007];
int cc[5000007];
int pc(long long x){
	int cnt=0;
	while(x){
		x=x^(x&-x);
		cnt=cnt+1;
	}
	return cnt;
}
signed main(){
	scanf("%lld%lld%lld",&a,&b,&c);
	scanf("%d",&n);
	for(int i=1;i<=n;i++){
		scanf("%lld%lld%lld",&p[i].x,&p[i].y,&p[i].z);
	}
	p[++n]=(node){a,b,c};
	sort(p+1,p+n+1,cmp);
	for(int i=0;i<64;i++){
		co[i][0]=1;
		for(int j=1;j<=i;j++){
			co[i][j]=(co[i-1][j]+co[i-1][j-1])%mod;
		}
	}
	f[0][0][0]=1;
	for(int i=0;i<64;i++){
		for(int j=0;j<64;j++){
			for(int k=0;k<64;k++){
				for(int x=1;x<=i;x++) f[i][j][k]=(f[i][j][k]+f[i-x][j][k]*co[i][x])%mod;
				for(int x=1;x<=j;x++) f[i][j][k]=(f[i][j][k]+f[i][j-x][k]*co[j][x])%mod;
				for(int x=1;x<=k;x++) f[i][j][k]=(f[i][j][k]+f[i][j][k-x]*co[k][x])%mod;
			}
		}
	}
	for(int i=1;i<=n;i++){
		g[i]=f[pc(p[i].x)][pc(p[i].y)][pc(p[i].z)];
		for(int j=1;j<i;j++){
            if((p[j].x&p[i].x)!=p[j].x||(p[j].y&p[i].y)!=p[j].y||(p[j].z&p[i].z)!=p[j].z) continue;
            g[i]=(g[i]+mod-g[j]*f[pc(p[j].x^p[i].x)][pc(p[j].y^p[i].y)][pc(p[j].z^p[i].z)]%mod)%mod;
		}
	}
	printf("%lld\n",g[n]);
	return 0;
}
```
