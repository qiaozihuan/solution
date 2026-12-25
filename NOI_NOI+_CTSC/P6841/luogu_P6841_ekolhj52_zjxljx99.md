## 题目大意
给出「单词的值」这个概念：单词中相邻字母的距离和。
**字母距离**：相同字母为 $1$，未给出字母默认也是 $1$。

还会给出你 $m$ 对特殊距离，范围：$1 \sim 5$。
要求统计所有非空单词中，值不超过 $n$ 的单词数量，对 $10^9+7$ 取模。

## 观察

我们可以发现，如果边权直接为 $1 \sim 5$，处理起来可能比较棘手。

这里我们就可以用到**拆点**（点即为字母）。

> **拆点**：就是把一个点按状态或容量限制拆成多个点，并用边连接以限制流量或表示状态转移，从而将点上的约束转化为边上的约束。

因为距离比较小，最多只会到 $5$。所以我们就可以把一个点拆成

$$a_1 \to a_2 \to a_3 \to a_4 \to a_5$$

每条边权都是 $1$，这样子一下就简单很多了。

举例：$a \to b$ 是 $3$，我们就把图变成

$$a_1 \to a_2 \to a_3 \to b_1$$

$b$ 的同理：

$$b_1 \to b_2 \to b_3 \to a_1$$
这时候，我们就该思考如何让它的长度绝对 $\leq n$。

我们就可以建立一个**虚点**为起点。

> **虚点**：在几何或图形中，为辅助计算、定位或构型而假设存在的点。

我们可以让这个虚点具有以下性质：

- 可以在原地停留（自环）。

- 可以走向所有字母（向每一个字母的第一个点连边）。
从虚点开始走 $n-1$ 步就可以找出全部长度 $\leq n$ 的单词。


~~通过观察本题有矩阵乘法标签，所以想到矩阵。~~
> [矩阵乘法板子](https://www.luogu.com.cn/problem/B2105)

好吧，认真地说。我们先举个例子：

从 $a \to c$ 要 $2$ 步的方案（假设只有 $a \to b$ 这一条边权为 $1$ 的边）。

$$
\begin{aligned}
hh^2[a][c]
&= hh[a][a] \times hh[a][c] + hh[a][b] \times hh[b][c] + hh[a][c] \times hh[c][c] \\
&= 0 \times 0 + 1 \times 1 + 0 \times 0 \\
&= 1
\end{aligned}
$$

刚好对应走两步的方案。

**Why？**

矩阵乘法的本质是在枚举中间点。

比如 $hh[a][a] \times hh[a][c]$ 就是 $a \to a$ 然后再 $a \to c$ 的方案数。

因为是 $n+1$ 步，也就是 $n-1$ 次方。$n \leq 10^9$，就需要快速幂。

矩阵的快速幂和普通的差不多。

> [快速幂模板](https://www.luogu.com.cn/problem/P1226) [矩阵快速幂模板](https://www.luogu.com.cn/problem/P3390)

然后为什么是 $n+1$ 呢，以为从虚点出来要耗费 $1$，所以至少都是 $1$。

为什么 $n+1$ 足以包含 $\leq n$ 的所有情况，请回看虚点的性质 1，它会自环所以就会消耗一些步数。

## 代码
```cpp
#include<bits/stdc++.h>
using namespace std;
#define ll long long
const int N=132;
const ll mo=1e9+7;
ll n;
int m;
struct hh{
	ll h[N][N];
};
/*矩阵乘法*/
hh cf(hh &a,hh& b){
	hh c;
	memset(c.h,0,sizeof c.h);
	for(int i=1;i<N;i++){
		for(int k=1;k<N;k++){
			if(a.h[i][k]==0)continue;
			for(int j=1;j<N;j++){
				c.h[i][j]=(c.h[i][j]+a.h[i][k]*b.h[k][j])%mo;
			}
		}
	}
	return c;
}
/*矩阵快速幂*/
hh ksm(hh a,ll b){
	hh dn;
	memset(dn.h,0,sizeof dn.h);
	for(int i=1;i<N;i++)dn.h[i][i]=1;
	while(b){
		if(b&1)dn=cf(dn,a);
		a=cf(a,a);
		b>>=1;
	}
	return dn;
}
int main(){
	ios::sync_with_stdio(0);
	cin.tie(0);
	cin>>n>>m;
	hh o_o;
	/*拆点*/
	memset(o_o.h,0,sizeof o_o.h);
	for(int i=1;i<=26;i++){
		o_o.h[i][i+26]=1;
		o_o.h[i+26][i+52]=1;
		o_o.h[i+52][i+78]=1;
		o_o.h[i+78][i+104]=1;
	}
	/*默认值*/
	for(int i=1;i<=26;i++){
		for(int j=1;j<=26;j++){
			o_o.h[i][j]=o_o.h[j][i]=1;
		}
	}
	for(int i=1;i<=m;i++){
		char c_1,c_2;
		int cd;
		cin>>c_1>>c_2>>cd;
		/*连边*/
		int u=c_1-'a'+1,v=c_2-'a'+1;
		o_o.h[u][v]=o_o.h[v][u]=0;
		int qd_u=u+26*(cd-1),qd_v=v+26*(cd-1);
		o_o.h[qd_u][v]=o_o.h[qd_v][u]=1;
	}
	/*建立虚点*/
	int xd=131;
	for(int i=1;i<=26;i++){
		o_o.h[xd][i]=1;
	}
	o_o.h[xd][xd]=1;
	/*计算答案*/
	hh dn=ksm(o_o,n+1);
	ll dnn=0;
	for(int i=1;i<=26;i++){
		dnn=(dnn+dn.h[xd][i])%mo;
	}
	cout<<dnn;
	return 0;
}
```
