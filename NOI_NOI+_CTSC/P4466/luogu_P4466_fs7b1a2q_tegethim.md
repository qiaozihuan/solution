
~~**大事祭，一不知名蒟蒻看了半年的莫比乌斯反演，终于，他（有可能）学会了。**~~

## 嘛是莫比乌斯反演？
对于一个函数 $ F(x)$，其内部是根据 $f(x)$ 定义的，而现在我们会知道部分 $F(x)$ 的值，希望求出 $f(x)$ 的值，**首先，这个东西他不是莫比乌斯反演，只是反演的形式化**，而在莫比乌斯反演之前，我们需要知道一种关系，叫做偏序关系。
### 1. 偏序关系
**首先，对于任意两个元素，他们之间满足偏序关系，当且仅当一个小/弱/包含于另一个，或者是不可比。**

**对于一个偏序集，他们内部的关系根据定义，不一定都是严格小于等，也就是说与全序集不同，偏序集的内部关系是一种拓扑序。**

就比如，$D_{12}$ 是一个偏序集，其中的任意两个元素，要么满足 $a \mid b$，要么之间不存在整除关系。

我们以整除为例，一定有 $a \mid a$，这称之为**自反性**；如果说 $a \mid b$，且有 $b \mid a$，则一定 $a = b$，这叫做**反对称性**；如果 $a \mid b$，$b \mid c$，则 $a \mid c$，这是**传递性**。

### 2. 对于一个函数 $f(x)$，满足：

$$\begin{aligned} F(x) = \sum _ {d \mid x} f(d) \end{aligned}$$

那么我们可以列出一些式子：

$$\begin{aligned} F(1) &= f(1) \\ F(2) &= f(1) + f(2) \\ F(3) &= f(1) + f(3) \\ F(4) &= f(1) + f(2) + f(4) \\ F(5) &= f(1) + f(5)  \end{aligned}$$

我们可以对这个作图，我们令 $a$ 可以覆盖 $b$，当且仅当 $b \mid a$。

![](https://cdn.luogu.com.cn/upload/image_hosting/fdlha92k.png)

这是我们对 $F(4)$ 建图的结果，可以得到
$$\begin{aligned} F(4) = f(1) + f(2) + f(4) \end{aligned}$$
$$\begin{aligned} f(4) = F(4) - F(2) \end{aligned}$$
对 $F(12)$ 建图：

![](https://cdn.luogu.com.cn/upload/image_hosting/u69kgi7k.png)

很明显，结果就是：

$$\begin{aligned} F(12) = f(1) + f(2) + f(3) + f(4) + f(6) + f(12) \end{aligned}$$
$$\begin{aligned} f(12) = F(6) + F(4) - F(2) \end{aligned}$$

仅通过这两个例子，我们就能看出，求 $F$ 函数的递推式其实是容斥原理的应用，而最一开始也说过了，我们是在求定义另一个函数的函数，也就是说我们在求解 $f(x)$。
莫比乌斯函数 $μ$ 在莫比乌斯反演中的应用是：

$$\begin{aligned} f(x) = \sum _ {d \mid x} F(d) μ(d) \end{aligned}$$

那到这里，我们就已经可以推出整个题目莫比乌斯反演的流程了。
## 如何实现 $P4466$？
1. 我们之所以会看出这道题是在求莫比乌斯反演，是因为~~不会写看了眼标签~~在题干给出的两个要求当中，其中的一个条件就是整除，这种很明显的偏序关系，基本上就是莫比乌斯反演了(吧)，因此我们需要探究一下 $a$ 与 $b$ 的性质了，这也是根据~~标签~~题意看出来的，既然是整除，那么就要保证 $gcd$ 值的特殊性了。
### 令 $g = \operatorname{gcd}(a,b)$，则假设，如果 $g = 1$。

$$\begin{aligned} \gcd(a,b) &= \gcd(a + b,b) \\ &= \gcd(a,a + b) \\ &= \gcd(a+b,ab) \\ &= 1\end{aligned}$$

这里是因为如果 $a + b$ 与 $a$，$b$ 互质的话，那么 $a + b$ 与 $a$，$b$ 之间就没有公因子，那 $a + b$ 与 $ab$ 自然也没有公因子，也就是互质。

简单一讲，就是说 $a + b$ 与 $a$，$b$ 两数均互质，则不可能成为他们乘积的因数
那么 $a$ 与 $b$ 就一定不互质了，那么就可以写成 $a = gi$，$b = gj$ 那也就有：

$$\begin{aligned} a + b &\mid ab  \\ gi + gj &\mid g ^ 2 ij \\ i + j &\mid gij \end{aligned}$$

现在 $i$ 与 $j$ 互质，那么就有：

$$\begin{aligned}\gcd(i + j,ij) = 1 \end{aligned}$$

因此 $i + j$ 与 $ij$ 互质，就有：

$$\begin{aligned} i + j \mid g \end{aligned}$$

那么现在就成了求解：有多少组 $i,j,g$ 满足：

$$i + j \mid d,id,jd \le n$$

则我们可以列出下面的式子：

$$\begin{aligned} \sum _ {i = 1} ^ n \sum _ {j = 1} ^ {i - 1} \lfloor \frac{\lfloor \frac{n}{i} \rfloor}{i + j}\rfloor[gcd(i,j) = 1] &= \sum _ {i = 1} ^ {n} \sum _ {j = 1} ^ {i - 1} \lfloor \frac{n}{i(i + j)}\rfloor[\gcd(i,j) = 1]  \end{aligned}$$

但是现在 $O(n ^ 2)$ 的复杂度，对于最大值 $2 ^ {31} - 1$ 的复杂度，肯定就炸了，连 $O(n)$ 都满足不了，所以我们要对这个式子优化。

也不难看出来，其实我们在枚举 $i$ 的过程中，当 $i = \sqrt{n}$ 时，$i(i + j)$ 的结果就已经超过 $n$ 的值了，也就是说这时候 $\lfloor \frac{n}{i(i + j)} \rfloor$ 的值为 $0$ 那也就是说，只需要枚举到 $\sqrt{n}$ 之前就可以了。

$$\begin{aligned} \sum _ {i = 1} ^ {n} \sum _ {j = 1} ^ {i - 1}\lfloor \frac{n}{i(i + j)}\rfloor[\gcd(i,j) = 1] &= \sum _ {i = 1} ^ {\sqrt{n}} \sum _ {j = 1} ^ {i - 1} \lfloor \frac{n}{i(i + j)}[\gcd(i,j) = 1] \rfloor\end{aligned}$$

这时候对艾弗森括号里的内容进行莫比乌斯反演，就可以得到：

$$\begin{aligned} \sum _ {i = 1} ^ {\sqrt{n}} \sum _ {j = 1} ^ {i - 1}\lfloor \frac{n}{i(i + j)} \rfloor \sum _ {d | \gcd(i,j)} μ(d)\end{aligned}$$

那我们就没有必要枚举一大堆没有计算价值的东西了，我们只需要计算运算使莫比乌斯函数有价值的东西，或者说是去掉那些重复计算的内容，用莫比乌斯函数优化从而进行反演，那最终就可以写成下面的式子。

$$\begin{aligned} \sum _ {d} ^ {\sqrt{n}} μ(d) \sum _ {i = 1} ^ {\frac{\sqrt{n}}{d}} \sum _ {j = 1} ^ {i - 1}\lfloor \frac{\lfloor\frac{n}{id ^ 2}\rfloor}{i(i + j)  } \rfloor\end{aligned}$$

记得这个题要用数论分块，到这个式子已经能大概的看出来了。

## 代码
```cpp
#include<bits/stdc++.h>
#define int long long
using namespace std;
int n,m,cnt,ans;
bool flag[10000007];
int prime[1000006],mu[1000006];
void Define(int n){
	mu[1]=1;//初始打标记 
	for(int i=2;i<=n;i++){
		if(!flag[i]) prime[++cnt]=i,mu[i]=-1;
		for(int j=1;j<=cnt&&i*prime[j]<=n;j++){//这里类似于线性筛，是求莫比乌斯函数用的 
			flag[i*prime[j]]=true;//给合数打上标记 
			if(i%prime[j]==0) break;//线性筛O(n)优化的地方，当然，这里是O(sqrt(n)) 
			mu[i*prime[j]]=-mu[i];//反标记，说简单一点就是莫比乌斯函数更新值 
		}
	}
}
int miu(int start,int x){
	int res=0;
	int end=start<<1;
	if(!x) return 0;
	for(int i=start+1,j;i<end;i=j+1){
	    if(x/i==0) return res;
		j=min(x/(x/i),end-1);
		res+=1ll*(j-i+1)*(x/i);
	}
	return res;
}
signed main(){
	cin >> n;
	m=sqrt(n);
	Define(m);//预处理出所有需要用到的莫比乌斯函数值                                                                                                                                                                                                                                                                                                                 
	for(int i=1;i<=m;i++){
		if(!mu[i])	continue;
		for(int j=1;j*i<=m;j++)
			ans+=mu[i]*miu(j,n/(i*i*j));//这里就是刚才推的式子 
	}
	cout << o(^_^)o;
	return 0;
}
/*
pikaへ　　 　　　／|
　　/＼7　　　 ∠＿/
　 /　│　　 ／　／
　│　 Z＿,＜　／　　 /`ヽ
　│　　　　　ヽ　　 /　　〉
　 Y　　　　　`　 /　　/
　?●　?　●　　??〈　　/
　()　 へ　　　　|　＼〈
　　>? ?_　 ィ　 │ ／／
　 / へ　　 /　?＜| ＼＼
　 ヽ_?　　(_／　 │／／
　　7　　　　　　　|／
　　＞―r￣￣`?―＿
*/
```
