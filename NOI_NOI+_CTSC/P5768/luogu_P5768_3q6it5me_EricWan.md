~~这题题解还没满，呵呵。~~

~~昨天刚学 OI~~，调了两天了，细节较多（对我），开始想拿 `set` 水过，结果问候我的是 WA 和 TLE，只好写 01Trie。

最后竟然一遍过！[优化后版本。](https://www.luogu.com.cn/record/118976734)

## 进入正题

认 ~~tou~~ 真 ~~kan~~ 思 ~~ti~~ 考 ~~jie~~ 后，我们可以知道这题需要维护一个 01Trie，每一个节点需要记录三个值，分别是它的 `0` 儿子、它的 `1` 儿子和它是第几个插入的（有可能第三个元素没有）。

对于查询操作，我们在遍历的同时，需要维护路径上会修改匹配的表项的插入时间，这些表项应该满足掩码递增，时间递增，在掩码相同时，只记录时间早的。我们就想到了单调栈，因为字典树上是顺序查找的，所以我们在单调栈里面维护插入时间就可以了（最后看单调栈内存的所有时间中有几个在 $[a,b]$ 之间），具体操作请看代码：

`to[i][0/1]` 为 01Trie 伪指针；

`mp[i]` 为它的插入时间；

`st` 是维护的单调栈；

`m, c, _a, _b, _c, _d, a, b, k` 为输入数据；

`cnt` 协助 01Trie 的尾伪指针；

`x` 是在字典树上查找用的临时变量；

`I` 记录已经插入的表项数；

`Str` 用来通过 `getline(cin,Str);` 删除行末字符，并开始读下一行；

`t` 给出的数据的 `32` 位表示。

```cpp
#include <string>
#include <iostream>
#include <cstdio>
using namespace std;
unsigned int to[40000005][2], mp[40000005], st[100];
signed main() {
	register unsigned int m;
	register char c;
	register unsigned int _a, _b, _c, _d, a, b, k, cnt = 0, x, I = 0;
	scanf("%d",&m); //读入 m
	register string Str; 
	getline(cin,Str); //删除行末字符
    while (m--) {
    	scanf("%c", &c);
    	if (c ^ 'Q') { //插入（巧用位运算）
        	I++; //已经插入的表项数++
        	scanf("%d.%d.%d.%d/%d", &_a, &_b, &_c, &_d, &k); //输入数据
        	register const unsigned int t = (_a << 24) | (_b << 16) | (_c << 8) | _d; //预处理 t，使用位运算
        	x = 0; //伪指针移动到总根
        	for (register unsigned int i = 1; i <= k; i++) { //循环以插入
            	if (t & (1 << 32 - i)) { //位运算判断是否走 1
                	if (!to[x][1]) { //如果后面没有路了，那就创建新节点（世界上本没有路，有人要走，便成了路）
                    	cnt++;
                    	to[x][1] = cnt;
                    }
                	x = to[x][1]; //伪指针转移至下一个节点
                } else {
                	if (!to[x][0]) { //如果后面没有路了，那就创建新节点
                    	cnt++;
                    	to[x][0] = cnt;
                    }
                	x = to[x][0]; //伪指针转移至下一个节点
                }
            }
        	if (mp[x] == 0) mp[x] = I;
        } else { //询问
        	scanf("%d.%d.%d.%d %d %d", &_a, &_b, &_c, &_d, &a, &b); //输入数据
        	register const unsigned int t = (_a << 24) | (_b << 16) | (_c << 8) | _d; //预处理 t，使用位运
        	x = 0; //伪指针移动到总根
        	st[0] = 0; //单调栈清空，虽然我很喜欢 STL 但认为栈自己写方便，代码少而可随时全便利，栈空时也不会报错
        	for (register unsigned int i = 1; i ^ 33; i++) { //循环以查找（这里巧用位运算 "i ^ 33" = "i <= 32"）
            	if (t & (1 << 32 - i)) { //位运算判断是否走 1
                	if (!to[x][1]) break; //如果后面没有路了，因为是查询操作，继续查找没有意义，直接退出
                	x = to[x][1]; //伪指针转移至下一个节点
                	if (mp[x]) { //如果恰好有合适的掩码
                    	while (st[st[0]] >= mp[x]) st[0]--; //维护单调栈
                    	st[++st[0]] = mp[x]; //插入 
                    }
                } else {
                	if (!to[x][0]) break; //如果后面没有路了，因为是查询操作，继续查找没有意义，直接退出
                	x = to[x][0]; //伪指针转移至下一个节点
                	if (mp[x]) { //如果恰好有合适的掩码
                    	while (st[st[0]] >= mp[x]) st[0]--; //维护单调栈
                    	st[++st[0]] = mp[x]; //插入
                    }
                }
            }
        	register unsigned int count = 0; //定义答案计数器
        	for (register unsigned int i = 1; i <= st[0]; i++) //枚举栈
            	if (st[i] >= a && st[i] <= b) //如果当前元素满足要求，具体什么是要求，看题解解释
                	count++; //答案增加
        	printf("%d\n",count); //输出答案
        }
    	getline(cin,Str); //删除行末字符
    }
	return 0;
}
```

↓ 既然看完了，为什么不点个赞！
