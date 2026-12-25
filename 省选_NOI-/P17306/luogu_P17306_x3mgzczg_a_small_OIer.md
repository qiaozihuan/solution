Hard Version：[P17306 [ICPC 2026 Xi'an I] Yesterday Once More (Hard Version)](https://www.luogu.com.cn/problem/P17306)

Easy Version：[P17305 [ICPC 2026 Xi'an I] Yesterday Once More (Easy Version)](https://www.luogu.com.cn/problem/P17305)

怎么又想不出来 Ad-hoc。

## 题意 / Hard Version

有一个 $(n+1)\times n$ 的网格，其中有 $n-1$ 个障碍，分布在第 $2\sim n$ 行且每行恰好有一个障碍，每列至多一个障碍。

可爱的 Yuki 起初位于起点 $(0,0)$。Yuki 每次指定上下左右一个方向移动一格，若目标格子是棋盘外或障碍，则本次移动不生效。

求一个合法的不超过 $10n$ 的移动方案，使得 Yuki 在移动过程中曾经到达过第 $n+1$ 行。

## 思路

构造题，观察性质。

我们发现对于 $n-1$ 个障碍，一定存在一列是没有障碍，一马平川的。考虑如何发现和找到这样的列似乎是困难的，但是退而求此次，我们发现对于某一列，如果我们通过某些方式绕过了这列的障碍，那么后续就是一马平川了。

再然后就是注意到 Yuki 不可能被困在一个 $\texttt{U}$ 字形的结构，最多被是 $\texttt{L}$ 或是 $\texttt{L}$ 的镜像挡住去路，只要绕过这个 $\texttt{L}$ 或 $\texttt{L}$ 的镜像，那么就可以继续前进。

为了避免判断到底是 $\texttt{L}$ 还是 $\texttt{L}$ 的镜像，我们选择在第一列被阻挡，这样的话就一定是 $\texttt{L}$ 的镜像了。

接下来就是手玩了。

## 构造 / 解释

合法的构造是（下文 $\times$ 表示字符串重复，$+$ 表示字符串拼接）：

$$
(\texttt{RDLD})\times n + (\texttt{URRD})\times (n-1) + \texttt{L}\times n + \texttt{DL} + \texttt{D}\times n.
$$

解释一下，就是先左右横摆找到第一行的障碍，被其拦住，然后考虑最坏是右侧全是形如 $\texttt{L}$ 的镜像的障碍构成了一组楼梯的形状，然后从楼梯上绕过去，然后兜一圈回来，接着一路向下即可。

看不懂可以看下图一个 $n=14$ 的例子帮助理解（powered by GPT）：

![](https://cdn.luogu.com.cn/upload/image_hosting/jd95xwom.webp)

然后这么做构造的长度是 $4n+4(n-1)+n+2+n=10n-2\le 10n$ 的。

## 实现

```cpp
#include<bits/stdc++.h>
using namespace std;
typedef long long LL;
//十年OI一场空，不开long long见祖宗
int n;
int main(){
	scanf("%d" , &n);
    printf("%d\n" , 10 * n - 2);
    for(int i = 1 ; i <= n ; ++i)
        printf("RDLD");
    for(int i = 1 ; i < n ; ++i)
        printf("URRD");
    for(int i = 1 ; i <= n ; ++i)
        printf("L");
    printf("DL");
    for(int i = 1 ; i <= n ; ++i)
        printf("D");
    return 0;
}
```

---

AI 使用声明：文中图片为 AI 二次加工，已在文中著明 AI 贡献，保证人类贡献严格大于 AI。
