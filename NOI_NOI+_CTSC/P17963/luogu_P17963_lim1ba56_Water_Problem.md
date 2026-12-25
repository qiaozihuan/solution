$n\le 10000$ 怎么正解是 $n^2\log n$ 的？下面是 $n^2$ 做法。

设所有右上角的点 $x_1+y_1=x_2+y_2=\dots =x_{h-1}+y_{h-1}=k$ 且 $x_1\lt x_2\lt \dots \lt x_{h-1}$。假设 $x_0=0,y_0=k,x_h=k,y_h=0$。考虑怎么算面积。
设 $g_i=x_i-x_{i-1}$。所以总面积 $S=\sum\limits_{1\le i\lt j\le h}g_ig_j$。自己画个图就能理解了。

因为还有 $a,b$ 的限制。所以我们现在要求满足下面条件的序列个数：

$$\begin{cases}
g_i>0\\
\sum\limits_{i=1}^{h-1}g_i\le a \\
\sum\limits_{i=2}^hg_i\le b \\
\sum\limits_{1\le i\lt j\le h}g_ig_j=n \\
\end{cases}
$$

设 $x=g_1,y=g_h,t=\sum\limits_{i=2}^{h-1}g_i,v=\sum\limits_{2\le i\lt j\le h-1}g_ig_j$。

整个图形的面积为 $xy+(x+y)t+v=n$，土地限制为：$x+t\le a\ \land \ y+t\le b$。

因此枚举 $x,y,t$ 后需要计算：内部序列元素之和为 $t$，两两乘积之和为 $n-xy-(x+y)t$ 的有序正整数序列数量。

定义：$F(t,v)$ 元素和为 $t$，两两乘积之和为 $v$ 的序列数量。

则答案就是：

$$\sum\limits_{x=1}^a\sum_{y=1}^b\sum_{t=0}^{tlim}F(t,n-xy-(x+y)t)$$

其中 $tlim=min(a-x,b-y,\lfloor \dfrac{n-xy}{x+y}\rfloor)$。

---


现在问题变成了如何快速算 $F(t,v)$。

另外再定义 $H(t,v)$ 跟 $F$ 一样满足条件的所有序列的长度之和。

$F,H$ 数组的 dp 过程是简单的：

对于 $F(s,v),H(s,v)$ 枚举 $t$ 表示在原序列末尾新增一个大小为 $t$ 的元素。得到转移：

$$ F(s+t,v+s*t)+=F(s,v) $$

$$ H(s+t,v+s*t)+=F(s,v)+H(s,v) $$

初始时：$F(0,0)=1,H(0,0)=0$。

发现这个 dp 的复杂度过高，下面发现一个重要的事：对于 $t$ 较大的时候一定存在一个很大的数。具体的：

设序列元素为：$p_1,p_2,\dots,p_q$。满足 $\sum p=t$。两两乘积为：

$$v=\sum\limits_{i<j}p_ip_j=\frac{t^2-\sum p_i^2}{2}$$

假设没有元素超过 $\dfrac{t}{2}$ 则有 $p_i^2\le \dfrac{t}{2}p_i$。全部加起来：$\sum p_i^2\le \dfrac{t^2}{2}$。

所以 $v\ge \dfrac{t^2}{4}$，又因为 $v\le n$ 所以只要 $t\gt 2\sqrt n$ 就会恰好存在一个元素 $\gt \dfrac{t}{2}$。这意味着我们可以枚举剩下的元素和。

设唯一的大元素为 $L$，剩下的元素和为 $z$，有 $L+z=t$。可以计算剩下的两两元素乘积和为 $w=v-Lz$。

考虑怎么计算原来的序列个数。若剩余的序列长度为 $k$，那么把大元素差进去的方案有 $k+1$ 种，因此插入的方案数为 $F(z,w)+H(z,w)$。

还需要考虑剩余序列为空的情况，此时原序列只有一个元素 $t$，当且仅当 $v=0$ 时贡献 $1$。

注意到 $L\gt \dfrac{t}{2}\gt \sqrt n$ 以及 $v\le n$ 所以：

$$z\le \dfrac{n}{L}\lt \sqrt n$$

所以求解方案数的复杂度为 $\sqrt n$。

---

于是上面 dp 部分第一维保留 $\le 2\sqrt n$ 即可。先看代码再分析复杂度舒服些：

```cpp
#include<bits/stdc++.h>
using namespace std;
#define endl '\n'
//#define int long long
void Init(){
}
#define mod (1000000007)
int n,S,T,a,b,ans,f[205][10005],h[205][10005],mx[205];
void add(int &x,int y){
	x+=y;
	if(x>=mod) x-=mod;
}
int getf(int t,int v){
	if(t<=T) return f[t][v];
	int res=(v==0);
	for(int z=1,zlim=min(S,(t-1)/2);z<=zlim;z++){
		int need=v-z*(t-z);
		if(need<0) break;
		if(need<=mx[z]){
			add(res,f[z][need]);
			add(res,h[z][need]);
		}
	}
	return res;
}
void Solve(){
	cin>>n>>a>>b;
	S=sqrt(n);
	while((S+1)*(S+1)<=n) S++;
	while(S*S>n) S--;
	T=2*sqrt(n);
	while((T+1)*(T+1)<=4*n) T++;
	while(T*T>4*n) T--;
	for(int i=0;i<=T;i++) mx[i]=min(n,i*(i-1)/2);
	f[0][0]=1;
	for(int t=1;t<=T;t++){
		for(int s=0;s<t;s++){
			int ad=s*(t-s),lim=min(mx[s],n-ad);
			for(int v=0;v<=lim;v++){
				int ways=f[s][v],sum=h[s][v];
				if(!ways&&!sum) continue;
				int &F=f[t][v+ad],&H=h[t][v+ad];
				add(F,ways);
				add(H,ways);
				add(H,sum);
			}
		}
	}
	for(int x=1,xlim=min(a,n);x<=xlim;x++)
		for(int y=1,ylim=min(b,n/x);y<=ylim;y++)
			for(int t=0,xy=x*y,sum=x+y,tlim=min({a-x,b-y,(n-xy)/sum});t<=tlim;t++)
				add(ans,getf(t,n-xy-sum*t));
	cout<<ans<<endl;
}
signed main(){
//	freopen(".in","r",stdin);
//	freopen(".out","w",stdout);
	ios::sync_with_stdio(0);cin.tie(0);cout.tie(0);
	int T=1;Init();
//	cin>>T;
	while(T--) Solve();
	return 0;
}
```

令 $T=\lfloor 2\sqrt n\rfloor$。预处理 dp 的时间复杂度是 $O(T^2n)=O(n^2)$，空间复杂度 $O(Tn)=O(n\sqrt n)$。

计算答案时，枚举 $x,y,t$ 的复杂度为 $O(n^{\frac{3}{2}})$。加上内层 $getf$ 函数枚举不会超过 $\sqrt n$ 于是这部分的复杂度也是 $O(n^2)$。

::::info[对枚举 $x,y,t$ 的复杂度证明]

由于需要满足 $xy\le n$，并且对于每组 $x,y$，$t$ 的枚举次数不超过

$$
\frac{n}{x+y}+1\le \frac{n}{\max(x,y)}+1
$$

令 $m=\max(x,y)$，按照 $m$ 分类讨论。

**当 $m\le \sqrt n$ 时：**

由于 $x,y\le m$，满足条件的 $(x,y)$ 最多有 $2m$ 组。

每组 $(x,y)$ 对应的 $t$ 枚举次数为 $O(\frac nm+1)$，因此固定 $m$ 的总贡献为：

$$
O\left(m\left(\frac nm+1\right)\right)=O(n)
$$

这样的 $m$ 一共有 $O(\sqrt n)$ 个，所以这一部分的复杂度为：

$$
O(n\sqrt n)
$$

**当 $m>\sqrt n$ 时：**

由 $xy\le n$，不妨设 $x=m$ 或 $y=m$，则另一个数最多有 $\lfloor\frac nm\rfloor$ 种取值。

所以满足条件的 $(x,y)$ 最多有 $2\lfloor\frac nm\rfloor$ 组。

每组 $(x,y)$ 对应的 $t$ 枚举次数为 $O(\frac nm+1)$，因此这一部分的总复杂度为：

$$
\begin{aligned}
&\sum_{m>\sqrt n}^{n}
O\left(\frac nm\left(\frac nm+1\right)\right)\\
=&\ O\left(
n^2\sum_{m>\sqrt n}\frac{1}{m^2}
+n\sum_{m>\sqrt n}\frac1m
\right)\\
=&\ O(n^{3/2}+n\log n)\\
=&\ O(n^{3/2})
\end{aligned}
$$

综上，三重循环的总迭代次数为：

$$O(n^{\frac{3}{2}})$$
::::

综上：时间复杂度为 $O(n^2)$，空间复杂度为 $O(n\sqrt n)$。
