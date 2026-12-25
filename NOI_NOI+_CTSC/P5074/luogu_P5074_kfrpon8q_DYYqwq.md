本篇文章前半部分为对【模板】插头 dp 这一题的详细分析，力求明晰易懂，整体（包括图片）利用了模板题第一篇题解的框架，但个人认为更加清晰。熟悉本算法的同学可以直接跳跃到最后面的本题题解。

### 何为插头 dp

插头 dp 是一种基于连通性进行状态压缩的动态规划问题。

### 基本思路

一般设 $dp_{i,j,s}$ 表示 $(i,j)$ 位置，状态为 $s$ 的答案（如方案数、代价等）。其中 $s$ 为轮廓线（已决策格子和未决策格子的分界线）的状态压缩。

一个格子中有上下左右四个插头，一个插头存在，即代表在它的方向上能与相邻的格子联通。我们应当根据轮廓线上的插头状态来确定转移。显然回路问题中，若一个格子存在插头，则其必然存在恰好两个，一进一出。

如何记录状态呢？

- 最小表示法

  记障碍格子编号为 $0$，接着找第一个未被标记的格子以及所有与它同处于同一连通分量的格子标记为 $1$，重复这个过程（标记为 $2$），如此循环。

- 括号表示法

  - 一个显然的结论是，若轮廓线上有 $4$ 个从左到右的插头 $a,b,c,d$，若 $a,c$ 联通，且二者不与 $b$ 联通，则 $b$ 不与 $d$ 联通。如下图所示。
    ![](https://cdn.luogu.com.cn/upload/pic/46349.png)

  - 联想到**括号匹配**。考虑设一个联通分量左侧插在轮廓线上的插头为 $1$，右侧的为 $2$，没有插头就算 $0$。

    有图有真相：

    ![](https://cdn.luogu.com.cn/upload/pic/46350.png)

    图中同种颜色的为同一连通分量。于是上面三幅图分别是 $1122012$，$1120212$，$1120002$。

如何将状态编码？

对于**最小表示法**，显然应该编成一个 $m+1$ 位的 $p$ 进制数，其中 $p$ 应为最大的连通块编号 $+1$，当然为了方便常将其置为大于它的最小的 $2$ 的整数次幂。大范围修改需要 $O(n)$ 解码至数组，修改后重新 $O(n)$ 编码；单点修改直接类似位运算修改即可。

对于**括号表示法**，题解并没有写出，笔者猜测应当是纯粹的三进制编码 $012$，分别表示 `()#`，完全依照上文运算即可。

upd：发现三进制难以位移，于是考虑直接转成四进制，当然永远用不到 $3$ 这个数。其中 $1$ 表示 `(`，$2$ 表示 `)`，$0$ 表示 `#`。

如何进行状态转移？

首先转移是逐个格子进行的。考虑忽略无用状态，即维护一个线性数据结构（如 `vector` ）来存储状态，每次解码上一格的所有合法合法状态扩展，这样就省去了直接枚举状态的宝贵时间。

而具体的转移因题而异。

#### [P5056 【模板】插头 DP](https://www.luogu.com.cn/problem/P5056)

![](https://cdn.luogu.com.cn/upload/pic/46352.png) ![](https://cdn.luogu.com.cn/upload/pic/46353.png) ![](https://cdn.luogu.com.cn/upload/pic/46354.png)

|            | Condition Ⅰ (new)                            | Condition Ⅱ (merge)                                      | Condition Ⅲ (keep)                                           |
| ---------- | -------------------------------------------- | -------------------------------------------------------- | ------------------------------------------------------------ |
| Analysis   | 原轮廓线无左、上插头。于该格新建右、下插头。 | 原轮廓线有右、下插头。于该格新建左、上插头，与其联通。   | 原轮廓线仅有右或下插头中的一种。于该格新建上或左插头与之对接，另一插头随意方向。 |
| 最小表示法 | 解两位码，重编。                             | 解两位码，重编。                                         | 继承原先的记号。                                             |
| 括号表示法 | 新建两位紧贴的 `()`。                        | 删除一对 `()`。                                          | 继承原先的记号或移动括号。                                   |
| Attention  |                                              | $iff$ 在最后一个非障碍格中，右插和下插可能联通$^{[1]}$。 | $10212 \to 10212 \ ^{[2]}$                                   |

（这里应当仅仅分析了当前格子上轮廓线的变化。）

特殊的，当轮廓线处理完一行后，会特殊进行处理，会在代码中展示。

$[1]$ 题解中说的较模糊，笔者猜测应为如图所示，即“在一行的最后一个非障碍格中”。

![](https://cdn.luogu.com.cn/upload/image_hosting/n6yx5cdu.png)

upd：看过题解代码发现，这里仅仅指**全图**中最后一个非障碍格。但笔者仍旧不明白为何画的状态不合法。

upd2：笔者似乎明白了，上图还是相当于两个联通分量 merge（因为我们应当假装自己只能看到轮廓线上方的部分）；而若将第二行看做最后一行，则需 $(2,2)$ 号格子的插头向左与 $(2,1)$ 连接，于是最后一个的两个插头同属一个连通分量，因此不算做 merge，需分类讨论。

$[2]$ 这似乎是正确的？但是前后的编码一样很奇怪诶。

upd：这自然正确。

通常来讲，编码的低位对应行的前半部分，这是符合逻辑的。

转移时经常会出现两个不同状态转移出同一个状态，我们应当尽量规避重复计算状态，所以使用 hash 优化。普遍的 hash 方法是挂表法。如图所示。

![](https://cdn.luogu.com.cn/upload/pic/46355.png)

具体实现是这样的：

```c++
void hash(int s , int val)
{
	int pos = s % 590027; // 有 590027 个链。 
	for(int id = head[pos] ; id != 0 ; id = idx[id].pre) // 顺着该链一步一步向后找 
	{
		if(state[now][idx[id].to] == s) // 如果遇到了这个状态 
		{
			dp[now][idx[id].to] += val; // 对应的 dp 值加上即可 
			return; // 无需继续寻找 
		}
	}
	// 在原链中找不到，说明这是一个新开的链 
	tot[now] ++; // 该层有东西的链数 ++ 
	state[now][tot[now]] = s; // 设置新的 state 
	dp[now][tot[now]] = val; // 同样更新 dp 
	num ++; // 总状态数 ++ 
	idx[num].pre = head[pos]; // 挂链 
	idx[num].to = tot[now];
	head[pos] = num; // 记录头部 
}
```

本题代码：

```c++
#include<bits/stdc++.h>
using namespace std;
struct hash_table {int pre , to;}idx[600000];
int n , m , now , pre , head[600000] , num , tot[2] , endx , endy , state[2][600000] , bit4[30];
char mp[13][13];
long long ans , dp[2][600000];
void Hash(int s , long long val) // Hash 解码，同时进行 dp 转移。
{
	int pos = s % 590027; // 有 590027 个链。 
	for(int id = head[pos] ; id != 0 ; id = idx[id].pre) // 顺着该链一步一步向后找 
	{
		if(state[now][idx[id].to] == s) // 如果遇到了这个状态 
		{
			dp[now][idx[id].to] += val; // 对应的 dp 值加上即可 
			return; // 无需继续寻找 
		}
	}
	// 在原链中找不到，说明这是一个新开的链 
	tot[now] ++; // 该层有东西的链数 ++ 
	state[now][tot[now]] = s; // 设置新的 state 
	dp[now][tot[now]] = val; // 同样更新 dp 
	num ++; // 总状态数 ++ 
	idx[num].pre = head[pos]; // 挂链 
	idx[num].to = tot[now];
	head[pos] = num; // 记录头部 
}

int main()
{
    scanf("%d%d" , &n , &m);
    for(int i = 1 ; i <= n ; i ++) for(int j = 1 ; j <= m ; j ++) cin >> mp[i][j];
    for(int i = n ; i >= 1 ; i --)
    {
        for(int j = m ; j >= 1 ; j --)
        {
            if(mp[i][j] == '.')
            {
                endx = i , endy = j;
                goto egg; // 玩梗qwq
            }
        }
    }
    egg:
    for(int i = 1 ; i <= 25 ; i ++) bit4[i] = (i << 1); // 这样便于计算四进制的位移，可以 <</>>。
    
    pre = 1 , now = 0;
    tot[0] = 1 , dp[0][1] = 1 , state[0][1] = 0; // 初始化第 0 行， 
    for(int i = 1 ; i <= n ; i ++)
    {
        for(int j = 1 ; j <= tot[now] ; j ++) state[now][j] <<= 2;
        
        for(int j = 1 ; j <= m ; j ++)
        {
        	num = 0; memset(head , 0 , sizeof(head));
//            now = j & 1 , pre = now ^ 1;
			swap(now , pre);
            tot[now] = 0;
            
            for(int k = 1 ; k <= tot[pre] ; k ++) // 枚举上层状态 
            {
            	int presta = state[pre][k];
				long long preans = dp[pre][k]; // 记录下上个轮廓线状态和 dp 值 
            	int up = (presta >> bit4[j]) % 4 , left = (presta >> bit4[j - 1]) % 4; // 分别表示这个格子在上个轮廓线的时候插了什么样的上、左插头 0 -> #, 1 -> (, 2 -> ) 
                // Case 1
            	if(mp[i][j] == '*') // 出现障碍 
            	{
            		if(up == 0 && left == 0) Hash(presta , preans); // 只有不插插头才是可以的 
				}
                // Case 2
				else if(up == 0 && left == 0) // Condition Ⅰ中的 
				{
					if(mp[i + 1][j] == '.' && mp[i][j + 1] == '.') // 要求能有空格子承接插头（下面所有判断 == '.' 都是一个道理） 
					{
						int nowsta = presta + (1 << bit4[j - 1]) + 2 * (1 << bit4[j]);
						Hash(nowsta , preans);
					}
				}
                // Case 3
				else if(up == 0 && left != 0)
				{
					if(mp[i + 1][j] == '.') Hash(presta , preans);
					if(mp[i][j + 1] == '.')
					{
						int nowsta = presta - left * (1 << bit4[j - 1]) + left * (1 << bit4[j]);
						Hash(nowsta , preans);
					}
				}
                // Case 4
				else if(up != 0 && left == 0)
				{
					if(mp[i + 1][j] == '.')
					{
						int nowsta = presta - up * (1 << bit4[j]) + up * (1 << bit4[j - 1]);
						Hash(nowsta , preans); 
					}
					if(mp[i][j + 1] == '.') Hash(presta , preans);
				}
                // Case 5
				else if(up == 1 && left == 1)
				{
					int qwq = 1;
					for(int t = j + 1 ; t <= m ; t ++)
					{
						int val = (presta >> bit4[t]) % 4;
						if(val == 1) qwq ++;
						if(val == 2) qwq --;
						if(qwq == 0)
						{
							int nowsta = presta - (1 << bit4[t]) - (1 << bit4[j]) - (1 << bit4[j - 1]);
							Hash(nowsta , preans);
							break;
						}
					}
				}
                // Case 6
				else if(up == 2 && left == 2)
				{
					int qwq = -1;
					for(int t = j - 2 ; t >= 0 ; t --)
					{
						int val = (presta >> bit4[t]) % 4;
						if(val == 1) qwq ++;
						if(val == 2) qwq --;
						if(qwq == 0)
						{
							int nowsta = presta + (1 << bit4[t]) - up * (1 << bit4[j]) - left * (1 << bit4[j - 1]);
							Hash(nowsta , preans);
							break;
						}
					}
				}
                // Case 7
				else if(up == 1 && left == 2)
				{
					int nowsta = presta - left * (1 << bit4[j - 1]) - (1 << bit4[j]);
					Hash(nowsta , preans);
				}
                // Case 8
				else if(up == 2 && left == 1)
				{
					if(i == endx && j == endy) ans += preans;
				}
			}
        }
    }
    printf("%lld" , ans);
    return 0;
}
```

- Case 1：存在障碍。解释位于代码中。
- Case 2：![](https://cdn.luogu.com.cn/upload/pic/46356.png)如图所示，相当于于原轮廓线不存在括号的两个地方分别加上 `(` 和 `)`。
- Case 3：![](https://cdn.luogu.com.cn/upload/pic/46357.png)如图所示，本种情况有两种状态。
  - 连通分量向下延续，则相当于轮廓线上的括号序列没有改变。
  - 连通分量向右延续，则相当于将原轮廓线上的值向右移动一位。
- Case 4：![](https://cdn.luogu.com.cn/upload/pic/46358.png)如图所示，类似的，本种情况亦有两种状态。
  - 连通分量向下延续，则相当于将原轮廓线上的值向左移动一位。
  - 连通分量向右延续，则相当于轮廓线上的括号序列没有改变。
- Case 5：![](https://cdn.luogu.com.cn/upload/pic/46359.png)如图所示，本种情况为上、左插头均为 `(` 的情况。考虑这样的情况：`((...))`，前两位 `((` 表示我们找到的那两个插头，那么它们消失后，自然需要后面的两位 `))` 做出改变，因此倒数第二位将变为 `(`，这一点看图即得。因此我们**应当从 $j+1$ 开始枚举**，直到匹配到第一个多余的 `)` 为止，它自然在原轮廓线中匹配着后面的 `(`，那自然在后来的轮廓线中，它将被改为 `(`。
- Case 6：![](https://cdn.luogu.com.cn/upload/pic/46360.png)如图所示，本种情况为上、左插头均为 `)` 的情况。我们需要找到靠右的 `(` 将其改变为 `)`。原理是同样的，不再赘述。因此我们**应当从 $j-2$ 开始枚举**，直到匹配到第一个多余的 `(` 为止，将其变化即可。当然，Case 5 和 Case 6 需要将第 $j$ 和 $j-1$ 位都置为 $0$。

- Case 7：![](https://cdn.luogu.com.cn/upload/pic/46361.png)如图所示，本种情况为上插头为 `)`，左插头为 `(` 的情况。这样子直接插在一起就可以，相当于删除掉这样的 `)(`。
- Case 8：这里就是最终格，也是笔者在前文曾经不理解的地方。形成了回路，也到了终点，因此要记录一下答案。

特殊的，为了~~显示前文的意义~~，我们分析一下这些 Case 分别对应哪些 Condition。

- Condition Ⅰ：Case 1；
- Condition Ⅱ：Case 5，Case 6，Case 7，Case 8；
- Condition Ⅲ：Case 2，Case 3，Case 4。

#### [P5074 Eat the Trees](https://www.luogu.com.cn/problem/P5074)

这是一道更加简单的题，被我秒了，和上一题不同是，它要求可以有多个闭合回路。

然后这东西转移很简单，不需要用到任何表示法，只需要在状态里每一位打入 $0/1$ 表示有无插头即可。

这下没有图抄了只能自己画了。

![img](https://cdn.luogu.com.cn/upload/image_hosting/vckpqac8.png?x-oss-process=image/resize,m_lfit,h_340,w_450)

显然就这三个 Condition 啊。

- Condition 1：原轮廓线上这个格子一个插头都没有，那么为了保证连通性，我们务必增加一个右插一个下插。
- Condition 2.1：原轮廓线上这个格子只有一个插头，那么可以选择延续这个方向或者换个方向。
- Condition 2.2：这里只画了左插，显然上插是情况也差不多的。
- Condition 3：原轮廓线上这个格子有两个插头，那么它自己就联通了，我们这一轮就不用管它。

```cpp
#include<bits/stdc++.h>
#define int long long
using namespace std;
int dp[2][1 << 14];
void solve()
{
	memset(dp , 0 , sizeof(dp));
	int n , m; scanf("%lld%lld" , &n , &m);
	int now = 1 , pre = 0;
	dp[now][0] = 1;
	for(int i = 1 ; i <= n ; i ++)
	{
		swap(now , pre);
		memset(dp[now] , 0 , sizeof(dp[now]));
		for(int s = 0 ; s < (1 << m) ; s ++) dp[now][s << 1] = dp[pre][s];
		for(int j = 1 ; j <= m ; j ++)
		{
			swap(now , pre);
			memset(dp[now] , 0 , sizeof(dp[now]));
			int x; scanf("%lld" , &x);
			for(int s = 0 ; s < (1 << (m + 1)) ; s ++)
			{
				int left = bool(s & (1 << (j - 1))) , up = bool(s & (1 << j));
				if(x) {dp[now][s ^ (1 << (j - 1)) ^ (1 << j)] += dp[pre][s]; if(up != left) dp[now][s] += dp[pre][s];}
				else {if(left == 0 && up == 0) dp[now][s] += dp[pre][s];}
			}
		}
	}
	printf("%lld\n" , dp[now][0]);
}

signed main()
{
	int T; scanf("%lld" , &T);
	while(T --) solve(); 
	return 0;
}
```
