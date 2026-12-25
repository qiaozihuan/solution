非常有趣的一道题。

感觉难度就是把这道题转化为博弈论的模型，后面的部分就是套个代码的套路了。

但是上面这个最难的部分我是参考 [Error_Eric](https://www.luogu.com.cn/user/217300) 的[题解](https://www.luogu.com.cn/blog/iun/solution-p8382)的，可以说放弃了思考的机会，有点可惜。

想继续思考本题的请及时点出。

--------------------------------------------------------

首先，当你把一个棋子移到 $m-1$ 的位置时，这是一个必败状态，所以这两个人肯定会最后进行这个操作。

如果开始有棋子在 $m-1$ 处，那么先手必胜，特判计算方案即可。下面着重讨论 $\forall i\in [1,n],a_i\le m-2$ 的情况。

按照 [Error_Eric](https://www.luogu.com.cn/user/217300) 的设置 $f$ 的方法，我们可以将 $f_i$ 定义为在 $m-2$（含）左边的第 $i$ 个空格连续棋子的个数。特别地，如果 $m-2$ 有棋子，那么这是在第 $0$ 的空格之后。

比如：`1 0 1 1 1 0 1 1 1 1 0 0`（$0$ 和 $1$ 分别代表没有/有棋子），$m=12$，$m-2$ 格及前面总共有 $2$ 个空格，那么，$f_0=4,f_1=3,f_2=1$。

这样，应该可以理解 $f$ 数组的定义了。

接下来看看博弈的过程。

![](https://cdn.luogu.com.cn/upload/image_hosting/q7lis79r.png)

上图中，$f_i=n$，$f_{i-1}$ 不一定等于 $0$，但图幅原因，图上看 $f_{i-1}=0$，分析的时候认为 $f_{i-1}>0$。

接下来，我们把从右往左数第 $p(1\le p\le n)$ 个进行一次操作。

![](https://cdn.luogu.com.cn/upload/image_hosting/aixib01r.png)

发现，$f_i=n-p,f_{i-1}\leftarrow f_{i-1}+p$。

说明一次操作可以进行这样：

$1\le p\le f_i,f_i\leftarrow f_i-p,f_{i-1}\leftarrow f_{i-1}+p$。

输的条件是不能移动。

一个显然的阶梯博弈问题。

-------------------------------

下面简单讲解一下阶梯博弈。

阶梯问题是有 $k(=m-2)$ 级阶梯，每次可以从阶梯上取任意多的石子，放到下一级阶梯中，其中不能对第 $0$ 层操作。不能操作的人输。

套路的做法是，对奇数层求数量求异或和，即可。【因为 $x$ 个石头，每次取 $1\sim x$ 块石头，不能取得人输】这个游戏 $SG_x=x$，这个在这里就不证明了，如果不会的先学习博弈论的基本知识。

为什么上面的做法是正确的？

如果全在 $0$，显然输。

如果先手移动奇数层到偶数层，相当于丢弃石子；如果从偶数层移动到奇数层，后手可以模仿动作使得奇数层上石子数量不变。

所以上面结论可以理解为正确的。

-----------------------------------------

上面的东西看不懂没关系，就记一个结论好了。

注意这里 $m\le10^9$，如果直接枚举太大了，所以考虑枚举不为 $0$ 的部分就可以了。

维护一个结构体，包含编号（$id$）和 $f_{id}$。显然，只需要维护 $f_{id}\ne 0$ 的部分（我还维护了 $id=0$）。

接下来我们看统计方案总数。

首先，求出了整个游戏的 Nim 和 $sum$，如果 $sum=0$，那么显然先手必败，输出 $0$，下面讨论 $sum>0$ 的情况。

对于奇数层的，必胜策略指可以取出 $p$ 个数使得 $sum=0$。记这一层的 $f_{id}=val$，那么去掉这一层之外异或和就是  $sum\operatorname{xor}val$，为了让 $sum'=0$，需要 $sum\operatorname{xor}val\le val$。

对于偶数层，取出前一个位置的 $f$ 值叫做 $las$，所以，去掉上一个值的 $sum\operatorname{xor}las$ 应该在 $[las,las+val]$ 之间就可以进行必胜策略。

代码如下。

```cpp
#include<bits/stdc++.h>
using namespace std;
const int N = 1e6 + 5;
int n, m, a[N], k, sum, ans, len, nn;
struct node{
	int id, val;
}tmp;
vector<node>f;
int main(){
	scanf("%d%d", &m, &n);
	for(int i = 1; i <= n; i++) scanf("%d", &a[i]);
	if(a[n] == m - 1){
		k = n - 1;
		while(a[k] == a[k + 1] - 1 && k) k--;
		printf("%d\n", n - k);
		return 0;
	}
	if(n == 1){
        puts((m - a[1]) & 1 ? "1" : "0");
        return 0;
	}
	nn = n;
	tmp.id = 0, tmp.val = 0;
	if(a[n] < m - 2){
        f.push_back(tmp);
        tmp.val = 1, tmp.id = m - 2 - a[n];
	}
	else a[++n] = m - 1;
	for(int i = n - 1; i >= 1; i--){
		if(a[i + 1] > a[i] + 1){
			f.push_back(tmp);
			tmp.id = (m - 2 - a[i]) - (nn - i);
			tmp.val = 1;
		}
		else tmp.val++;
	}
	f.push_back(tmp);
	for(auto x : f){
		if(x.id & 1) sum ^= x.val;
	}
//	for(auto x : f) printf("%d %d\n", x.id, x.val);puts("");
	if(!sum){
		puts("0");
		return 0;
	}
//	puts("winner");
	len = f.size();
    for(int i = 1; i < len; i++){
        #define x f[i]
        if(x.id & 1){
            if((sum ^ x.val) <= x.val) ans++;
        }
        else{
            int las;
            if(f[i - 1].id == x.id - 1) las = f[i - 1].val;
            else las = 0;
            sum ^= las;
//            printf("%d in [%d, %d] ?\n", sum, las, las + f[i].val);
            if(sum <= las + x.val && sum >= las) ans++;
            sum ^= las;
        }
//        printf("%d %d\n", i, ans);
        #undef x
    }
    printf("%d\n", ans);
	return 0;
}
```
