# [P13791 「CZOI-R6」抽奖](https://www.luogu.com.cn/problem/P13791)题解

关于正解的证明，前人之述备矣。这里来一发全思维链条的题解。

所需的数学知识：[均值定理](https://baike.baidu.com/item/%E5%9D%87%E5%80%BC%E5%AE%9A%E7%90%86/5941381)和[概率与期望](https://baike.baidu.com/item/%E6%95%B0%E5%AD%A6%E6%9C%9F%E6%9C%9B/5362790)。

~~可能~~需要的OI知识：[斜率优化](https://oi-wiki.org/dp/opt/slope/)。

然后开始吧。

---

拿到一道期望题，我们得要先将其的期望表示出来。由题意列出在第 $i$ 天抽奖所获收益的期望表达式：

$$
\frac{i-j}{n} \times w \ - \frac{n}{n-i+1}
$$

其中 $j$ 是上一次抽奖所位于的天数，若 $j=0$ ，则尚未抽过奖。

题目称抽奖机在接下来的 $n$ 天的某一天晚上会撤走。抽奖机最终在每天晚上撤走的概率都相等。即每一天撤走的概率为 $\frac{1}{n}$ 。假设我们在第 $i$ 天的最大期望收益为 $E_i$ 。则题目所求的答案就是：

$$
\frac{1}{n} \ \sum_{i=1}^{n}E_i
$$

假设我们在 $n$ 天里有 $k$ 天抽了奖，记为 $a_1 , a_2 , a_3 \ ... \ a_k$，为方便，我们记 $a_0 = 0$，那我们在第 $i$ 天的期望即为：

$$
\sum_{j=1}^{a_j \leq i} \frac{a_j-a_{j-1}}{n} \times w \ - \frac{n}{n-a_j+1}
$$

考虑上题目要求乘的 $n^2$，答案即为：

$$
\sum_{i=1}^{n} \sum_{j=1}^{a_j \leq i} (a_j-a_{j-1}) \times w \ - \frac{n^2}{n-a_j+1}
$$

此时 subtask1 已经可做了。

### subtask1 (15pts)

$n \leq 20$，范围很小，爆搜枚举在每一天是否抽奖，计算出所有情况的期望，得出最大答案。

时间复杂度：$O(T\cdot 2^n)$

---

继续观察，发现如果在第 $a_i$ 天抽奖，所获得的期望会对第 $a_i \backsim n$ 天都产生贡献。于是我们就可以将总期望从每天的期望之和变成抽奖时所能产生的总期望和。即答案为：

$$
n^2 \times \frac{1}{n} \sum_{j=1}^{k} (n-a_i+1) \times (\frac{a_j-a_{j-1}}{n} \times w \ - \frac{n}{n-a_j+1})
$$

$$
= \sum_{i=1}^{k} (n-a_i+1)(a_i-a_{i-1})w \ - n^2
$$

明显可以 dp。

### subtask2 (30pts)

令 $dp_i$ 表示在第 $i$ 天抽奖时所能获得的**最大期望和**，枚举上一次抽奖的位置，有转移式：

$$
dp_i=\max \{dp_j + (n-i+1)(i-j)w \ - n^2\}
$$

最后取最大的 $dp_i$ 即可。

时间复杂度：$O(Tn^2)$

眼尖的大佬可能已经看出上式可以表达为可被斜率优化的形式了。

---

### subtask2.5 (30~60pts)

将转移式表达成形如 $b=y-kx$ 的形式：

$$
dp_i -(ni -i^2+i)w+n^2=dp_j-(n-i+1)wj \\
b=dp_i -(ni -i^2+i)w+n^2 \\
x=j \\
y=dp_j \\
k=(n-i+1)w
$$

然后利用单调队列+二分跑斜率优化。

时间复杂度：$O(Tn\log n)$

然而我们发现 subtask3 的数据范围下该时间复杂度需计算大约 $4 \times 10^8$ 次，再发现题目时限 800ms ，如果常数不好可能会被卡，于是考虑继续优化。

### subtask3 (60pts)

发现上式中的 $k=(n-i+1)w$ 随着 $i$ 的增大而减小，也就是说所有斜率大于 $k$ 的决策点以后都用不上了，于是直接暴力遍历单调队列中的决策点，遍历过的直接丢掉，这样最多遍历 $n$ 个决策点。

时间复杂度： $O(Tn)$

---

看看 subtask4 。哎呦，已经不是线性所能解决的了 QAQ ，看来正解不用 dp ，~~这提醒我们观察数据范围的重要性，~~ 考虑数学方法。

再看回上面的式子：


$$
\sum_{i=1}^{k} (n-a_i+1)(a_i-a_{i-1})w \ - n^2 \\
= \ -n^2k \ + w\sum_{i=1}^{k}(n-a_i+1)(a_i-a_{i-1})
$$

我们把求和符号里面的东西拆开：

$$
(n-a_1+1)a_1-(n-a_1+1)a_0 \\
+(n-a_2+1)a_2-(n-a_2+1)a_1 \\
+ \ ......\\
+(n-a_{k}+1)a_{k}-(n-a_{k-1}+1)a_{k-1}
$$

发现居然可以约分！这里直接给出约分之后的形式：

$$
(a_2-a_1)a_1+(a_3-a_2)a_2+... \\ +(a_k-a_{k-1})a_{k-1}+(n-a_k+1)a_k
$$

为方便处理，我们定义$a_{k+1}=n+1$ ，即 $(n-a_k+1)a_k=(a_{k+1}-a_k)a_k$ 。

接下来我们如何处理上面这个式子呢？我们定义 $a_{i+1}-a_i = b_i$ ，则上式变成：

$$
b_1b_0+b_2(b_0+b_1)+...\ + b_k(b_0+b_1+ ... \ b_{k-1}) \\
= \sum_{i=1}^{k}\sum_{1\leq j\leq k}^{i \ne j}b_ib_j
$$

并且有 $b_0+b_1+b_2+...\ +b_k=n+1$ 。现在我们希望上式最大。

这时候熟悉高中数学题目的各位朋友们可能已经喜笑颜开了。这不就是一个不等式的数学题吗！将其转换成可以运用基本不等式的形式：

$$
\sum_{i=1}^{k}\sum_{1\leq j\leq k}^{i \ne j}b_ib_j \\
=\frac{(\sum_{i=1}^{k}b_i)^2-\sum_{i=1}^{k}b_i^2} {2}\\
=\frac{(n+1)^2-\sum_{i=1}^{k}b_i^2} {2}
$$

我们希望 $\sum_{i=1}^{k}b_i^2$ 最小。当且仅当 $\forall i,j,b_i=b_j$ 时最小。考虑到 $b_i$ 为整数，我们需要让 $b_i$ 两两之间极差最小。此时上式取到最小值，该值可以 $O(1)$ 计算出来。我们将 $k$ 一定时的最小值记为 $min_k$ 。答案变为：

$$
-n^2k \ + w \frac{(n+1)^2-min_k}{2}
$$

这时的思路就非常清晰了。我们需要求出使答案最大的 $k$，也就是使 $n^2k+\frac{w}{2}min_k=p$ 最小的 $k$。如果直接枚举 $k$，复杂度是 $O(n)$ 的，仍然无法通过。于是考虑寻找性质。

---

注意到当 $k$ 增加一时，$p$ 增加 $n^2$，减少 $min_k-min_{k+1}$，可以粗略的证明 $min_k-min_{k+1}$ 是递减的 ~~，但严谨证明我不会。~~

::::info[粗略的证明]

考虑 $b_i$ 允许为实数时，所有 $b_i=\frac{n+1}{k}$ 时取到 $min_k$。此时：

$$
min_k=k \sqrt[k]{(\frac{n+1}{k})^{2k}}=k \cdot (\frac{n+1}{k})^2=\frac{(n+1)^2}{k}
$$

上式的导数在 $k>0$ 时显然是常为负但是递增的。但如果将范围从实数缩小到整数我就不会了 (T_T)。

**如果有严谨的证明，或者我的证明假了，记得 @我**

::::

可以二分了。

### subtask4 (100pts)

考虑二分 $k$ 的值，当 $n^2 \geq \frac{w}{2}(min_k-min_{k+1})$ 时，减少的速度赶不上增加的速度，于是往左边跳，否则往右边跳。

求出 $k$ 的值后按照答案要求运算和取模即可。

时间复杂度：$O(T \log n)$

可以通过此题。

##### 谨慎参考，切勿抄袭：

```cpp
#include <bits/stdc++.h>
using namespace std;

#define LL long long
#define pb emplace_back
#define fr first
#define sc second
typedef const int Int;
typedef pair<int,int> pii;

Int M=1e9+7;

int T;

LL n,w;

inline const LL calc(Int &k){//计算mink 
	const LL d=(n+1)/k,rem=(n+1)%k;
	return d*d*(k-rem)+(d+1)*(d+1)*rem;
}

int ef(int l,int r){
	while(l<r){
		int mid=l+r+1>>1;
		if((calc(mid)-calc(mid+1))*w<=n*n*2)r=mid-1;
		else l=mid;
	}
	return l;
}

void solve(){
	scanf("%lld%lld",&n,&w);
	int x=ef(0,n);//注意左端点从0开始 
	printf("%lld\n",((((n+1)*(n+1)-calc(x+1))>>1)*w%M-n*n*x%M+M)%M);
}

int main(){
	scanf("%d",&T);
	while(T--)solve();
	return 0;
}
```

优化一下就来到 [18ms](https://www.luogu.com.cn/record/234408121) 了 ~~，建议加强数据。~~
