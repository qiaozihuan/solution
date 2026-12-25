[题目传送门](https://www.luogu.com.cn/problem/P9837)

构造出第二关即可。

**思路历程**

基本上是一直靠突发奇想过的。

如果把相邻的点之间连一条边，题目要求通过 $n$ 条长度为 $1\cdots n$ 的边组成的链构造出一个完全图。

最开始对着样例画图想找到这些链有没有什么折叠的规律。

而后发现，如果给每个构造好的图的点的编号进行同加同减的操作是不影响答案正确性的。换句话说：**构造方式和单点的编号无关，只可能和编号间的相对关系有关**。

然后就开始猜构造方式，脑子太笨猜不着。回看刚才的结论，相对关系很大可能就是差值。给完全图的每条边赋权，规定连接 $u$,$v$ 的边的边权为 $|u-v|$，把所有边单独列出来排好，以 $n=5$ 为例子：

![](https://cdn.luogu.com.cn/upload/image_hosting/a4eh5h21.png)


排出来：

```cpp
1  1  1  1
2  2  2
3  3
4
```
经过本人突发奇想决定把这些边斜侧 45° 来看

```cpp
　　　   1
      2     1
   3     2     1
4     3     2     1
```
每一行从右往左看把边连起来，边所连接的点也要连续，形成 $n-1$ 条链和一个单点。经过本人多次试验似乎**总存在至少一种连接方法**可以构造出完全图。

按该图中，用上述方法表示出一种点连接到点的方案，构造的时候从最后一行向上连边（这样手动构造时比较好找）。
```cpp
3 -> 2 -> 4 -> 1 -> 5
 (1)  (2)  (3)  (4)
4 -> 3 -> 5 -> 2
 (1)  (2)  (3)
2 -> 1 -> 3
 (1)  (2)
5 -> 4
 (1)
1
```

我们**有意地让每条链的最后一个点不同**，之后把方案中心对称一下

```cpp
1
4 5
3 1 2
2 5 3 4
5 1 4 2 3
```
好像...就对了？

由于得到答案的方式过于玄学我又试了几种情况，没有找到反例。事实上最后提交上去也没问题。

**于是考虑实现**

我们回看刚才的构造方法发现，如果把这些点按照大小排出位置高低画到本子上那么：

![](https://cdn.luogu.com.cn/upload/image_hosting/en79qxws.png)

发现这些链就像波，一下一上，一上一下...

而且无论 $n$ 的奇偶，都可以把波的顺序处理成先下，再上，再下...的形式。

点 $n$ 与 $n-2k,k\in Z$ 开头的波向下，剩下的向上，可以正好使得波的末尾不重复，反着输出即可。
```cpp
#include<bits/stdc++.h>
#define MAXN 20001
using namespace std;
int n,k,tmp=1;
int zf[2]={1,-1};//开一个正负数组，每次对i取模得到对应下标，我觉得很方便。
struct node{
	int v,w;
};
vector<node>edge[MAXN];
vector<int>ans[MAXN];//由于我们也不清楚每个点引导的波有多长，用vector处理。
int main(){
	scanf("%d%d",&n,&k);
	if(n==1){
		printf("%d",n);
		return 0;
	}
	for(int i=n,cnt=0;i>=1;i--,cnt++,tmp++){
		if(cnt%2==0){//先下的波
			int last=i;
			ans[tmp].push_back(i);
			for(int j=i-1,c2=1;j>=1;j--,c2++){//处理每次的上下
				ans[tmp].push_back(last+j*zf[c2%2]);
				last+=j*zf[c2%2];
			}
		}
	}
	for(int i=2;i<=n;i+=2,tmp++){//先上的波
		int last=i;
		ans[tmp].push_back(i);
		for(int j=n-i,c2=0;j>=1;j--,c2++){
			ans[tmp].push_back(last+j*zf[c2%2]);
			last+=j*zf[c2%2];
		}
	}
	for(int i=1;i<=n;i++){
		for(int j=1;j<=tmp;j++){
			if(ans[j].size()==i){//i行把长为i的链打出来
				for(int k=ans[j].size()-1;k>=0;k--)printf("%d ",ans[j][k]);
				printf("\n");
				break;
			}
		}
	}
	return 0;
}
```

是本人第一道完全不借助题解切掉的紫。
