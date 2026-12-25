[题目链接](https://www.luogu.com.cn/problem/P5064)

## 目录

### 1.前言

### 2.操作树

### 3.可撤销并查集 + 分块

### 4.具体代码和解释

### 5.易错点

### 6.压时空小技巧


----


### 1.前言

看到这道题的第一眼：这不是并查集吗？这么简单！

不确定再看一眼：？可持久化并查集？不是，可持久化可并堆？不对，可持久化 BST ? 也不是，可持久化平衡树？诶这是什么啊？

注意 $2$ 操作，十分的阴间，要求进行回档操作。

若对于每一个联通块建立可持久化平衡树，空间复杂度将达到可怖的 $O(n^2 \log n)$， 如果采用可持久化可并堆，那查找第 $k$ 小元素的时间复杂度会直接爆炸。

注意到这题没有强制要求在线，所以这时候就需要请出 —— **操作树** ！ ~~（华丽登场的阴乐）~~

### 2.操作树

操作树，顾名思义，就是对于操作建立一棵树，采用   dfs 遍历一遍该树，用以找到合法的操作顺序。

我们以操作 $0$ 作为根节点，它代表着初始状态，也就是完全没有边的状态。

读入操作，对于第 $i$ 个操作，若不是 $2$ 操作，则它肯定是跟前一个操作，也就是第 $i-1$ 个操作操作完，继续操作的，因此，我们对 $i-1$ 向 $i$ 建边，意味着，由 $i - 1$ 操作完的状态将进行第 $i$ 次操作。

如果第 $i$ 个操作是 $2$ 操作，选择回到第 $x_i$ 个状态，那我们该怎么办呢？我们可以选择对 $x_i$ 向 $i$ 建边，意味着，由 $x_i$ 操作完的状态将进行第 $i$ 次操作。这恰好满足题目的要求。

以题目样例为例：

```
1 1 3
1 3 5
1 2 4
1 4 6
1 1 2
3 1 1
2 4
1 1 2
3 1 4
2 7
```

一开始，只有一个操作 $0$：

```
0
```

读入第一个操作，不是 $2$ 操作，则 $0$ 向 $1$ 建边：

```
  0
 /
1
```

如此直到第 $6$ 个操作：

```
            0
           /
          1
         / 
        2
       /
      3
     /
    4
   / 
  5   
 /
6
```

读入第 $7$ 个操作，发现它是回档操作，这时候，对 $x_i$ 向 $i$ 建边：

```
            0
           /
          1
         / 
        2
       /
      3
     /
    4
   / \
  5   7
 /    
6
```

重复上述操作，操作树就建立好了：

```
            0
           /
          1
         / 
        2
       /
      3
     /
    4
   / \
  5   7
 /   / \ 
6   10  8
         \
          9
```

这是建树的具体代码：
```cpp
for (rg int i=1;i<=m;++i){
    q[i].opt = read();
    q[i].x = read();
    if (q[i].opt != 2){
        q[i].y=read();
        add(i-1,i);//操作不为二，正常建树。
    }
    if (q[i].opt == 2)	
        add(q[i].x,i);//操作为二，特殊建树。
}
```
这个是 dfs 的具体代码：

```cpp
void dfs(int u){//u 表示当前状态
    int opt = q[u].opt,x = q[u].x,y = q[u].y;
    if (opt == 1){
	// do something
    }
    if (opt == 3){
        // do something
    }
    for (rg int i=head[u];i;i=tree[i].next)
        dfs(tree[i].v); //枚举所有能到达的状态
    if (opt == 1){
        //回溯操作，保持u的父亲节点的原先状态。
    }
}
```
想一想，如果我们没有进行回溯操作，那相当于我们保持当前操作的状态，进行其他不对该操作进行查询，修改的操作，答案也就会是错的了，你的操作树也白建了。

现在我们知道怎么处理 $2$ 操作了，那对于 $1$, $3$ 操作该怎么办呢？这时候就需要请出 ——    **可撤销并查集 + 分块**！    ~~（闪耀出场的阴乐）~~

### 3.可撤销并查集 + 分块

我们先来说说可撤销并查集，顾名思义，就是可以撤销连边（其实应该是可以回滚回某一历史状态）的并查集。

对于每一次连边，考虑将 $x$ 所在的联通块与 $y$ 所在的联通块合并在一起即可。

* Q.为什么需要可撤销并查集呢？普通的并查集不行吗？

* A.因为我们建立了操作树，对于操作 $1$ 时我们建立了连边，为了 dfs 时回溯保持父亲节点的原先状态，就需要把这条边删去了，也就是回滚回父节点的状态。

* Q.为什么可撤销并查集不能写路径压缩，只能写按秩合并呢？

* A.因为我们要维护这个并查集树的结构，想一想，如果我们进行回滚历史状态操作时，发现有一些父亲为 $x$ 的节点，因为路径压缩，父亲节点变成了 $y$ ，无法维护 $x$ 所在的联通块不变，回滚历史状态操作自然也就错了。

#### 关于按秩合并：

假设有一颗树 $x$，高度为 $3$：

```
   1
  / \
 2   3
      \
       4
```
有一颗树 $y$，高度为 $4$：

```
      5
     / \
    6   7
   /
  8
 /
9
```

那我们是把 $1$ 节点作为根节点，还是 $5$ 节点作为根节点呢？

我们发现，并查集查找祖先的复杂度跟树的高度有关，因此我们要最小化树的高度，也就是把 $y$ 作为祖先，执行 ```f[x] = y ```

~~然而我不会写，所以我采用的是按大小合并，这很容易出问题，不要学我~~

具体参考[并查集及其优化](https://zhuanlan.zhihu.com/p/390185517?utm_id=0)。


#### 分块

现在我们知道怎么处理 $1$ 操作了，可是 $3$ 操作怎么办呢？

我们可以新建一个数组 $bucket_{i,j}$， 表示第 $i$ 个联通块中的数在第 $j$ 个分块中的个数。$i$ 就用这个联通块的总父亲表示。

所以这个分块具体代表着什么呢？

我们可以事先对每个点的点权进行离散化，这样每个点的权值一定是小于 $n$ 的，将 $n$ 分成长度为 $block$ 的 $k$ 个块，第 $i$ 个块的值域为 $[(i-1)\times block +1,i \times block]$ ，注意这里存的是离散化后的值，并不是原值。~~（不然你的分块将直接爆炸）~~

显然，当当前操作为操作 $0$ 时，因为当前联通块只有一个数，所以有 ```bucket[i][(a[i]-1)/block + 1] = 1```

当有并查集合并时（我们假设是 $father_x$ 合并到 $father_y)$，则显然有

```
for (int i=1;i<=k;i++)
    bucket[fathery][i] += bucket[fatherx][i];
```

显然，当并查集回滚时，也有

```
for (int i=1;i<=k;i++)
    bucket[fathery][i] -= bucket[fatherx][i];
```

那么查询的时候该怎么办呢？

假设查询的是第 $father_x$ 中的第 $y$ 个，维护每一个联通块的大小，则显然有：

```
if (y > size[fatherx])
    ans[u] = -1; //当前是操作u,离线存储答案。
```

若有答案，则暴力查询每一个分块：

```
for (int i=1;i<=k;i++){
    if (y <= bucket[fatherx][i]){
        //第 y 小第答案在第 i 个分块中，进行查询。
        //具体查询操作
        for(int j = (i-1) * block + 1;j<=min(i * block,n);j++){
            //暴力枚举当前分块中的每一个数
            //考虑用一个数组num维护第i个点离散化后的并查集点权值,则若该值存在于 fatherx 这个联通块中，则其的祖先一定为 fatherx
            if (find(num[j)) == fatherx)
            {
                y--;
                if (y == 0) // 找到了！
                {
                    ans[u] = b[j];
                    //记录操作u的答案
                    //b[j] 是该点离散化前的权值
                    break;
                }
            }
            
        }
        break;//肯定找到了，自信break
    }
    y -= bucket[fatherx][i];//第 y 小第答案不在前 i 个分块中
    //则其肯定在剩下 n - i 个分块中的第 y - bucket[father][1~i] 个
}
```

试着更深入的了解分块：[OI-WIKI](https://oiwiki.org/ds/decompose/)

### 4.具体代码和解释

```
#include <bits/stdc++.h>
#define rg register
using namespace std;
inline int read(){
	int s = 0,f = 1;char c = getchar();
	while (!isdigit(c)){if (c == '-')f = -1;c = getchar();}
	while (isdigit(c)){s = (s << 3) + (s << 1) + (c ^ 48);c = getchar();}
	return s*f;
}
const int N = 1e5 + 3;
const int block = 3000;
int n,m,k;
int a[N],b[N];
int size[N],f[N],num[N];
short bucket[N][N / block + 2];
int number[N];
struct node{
	int opt,x,y;
}q[N];
int head[N];
struct edge{
	int v,next;
}tree[N];
int ans[N],cnt;
void add(int u,int v){
	tree[++cnt].next = head[u];
	tree[cnt].v = v;
	head[u] = cnt;
}//链式前向星
int find(int x){
	if (f[x] == x)
	    return x;
	return find(f[x]);
}//不要写路径压缩！
void dfs(int u){
	int opt = q[u].opt,x = q[u].x,y = q[u].y;
	int fatherx = 0,fathery = 0;
	if (opt != 2)    fatherx = find(x),fathery = find(y);
	if (opt == 1)//普通的加边操作
		if (fatherx != fathery){
			if (size[fatherx] > size[fathery])    swap(fatherx,fathery);
			f[fatherx] = fathery;    size[fathery] += size[fatherx];
			for (rg int i=1;i<=k;++i)    bucket[fathery][i] += bucket[fatherx][i];
		}
	if (opt == 3){//操作3,注释见上
		if (y > size[fatherx])    ans[u] = -1;
		else {
			for (rg int i=1;i<=k;++i){
				if (y <= bucket[fatherx][i]){
					for (rg int j = (i - 1) * block + 1;j <= i * block;++j)
						if (find(num[j]) == fatherx){
							--y;
							if (y == 0){
								ans[u] = b[j];
								break;
							}
						}
					break;
				}
				y -= bucket[fatherx][i];
			}
		}
	}
	for (rg int i=head[u];i;i=tree[i].next)    dfs(tree[i].v);
    //遍历所有可能操作
	if (opt == 1 && fatherx != fathery){
    //注意，这里是一个易错点
    //为什么要写 fatherx != fathery 呢？
    //如果在建边之前，x和y已经在同一个联通块中，那么这个联通块就不需要被建立
    //同理，由于x和y已经在同一个联通块中，则必然其父节点的状态中，x和y也在同一个联通块中。
    //所以不需要进行回溯
		size[fathery] -= size[fatherx];    f[fatherx] = fatherx;
		for (int i=1;i<=k;++i)    bucket[fathery][i] -= bucket[fatherx][i];
	}
}
int main()
{
    n = read();m = read();
    k = (n-1) / block + 1;
    for (rg int i=1;i<=n;++i){
    	f[i] = i;size[i] = 1; //朴素的初始化
    	b[i] = a[i] = read(); 
	}
	sort(b+1,b+n+1);
	for (rg int i=1;i<=n;++i){
		a[i] = lower_bound(b+1,b+n+1,a[i]) - b;//离散化数组
		a[i] += number[a[i]]++;   //注意，同一个数的离散化值应不一样。
        num[a[i]] = i;
		bucket[i][(a[i] - 1) / block + 1] = 1;
	}
	for (rg int i=1;i<=m;++i){
		q[i].opt = read();q[i].x = read();
		if (q[i].opt != 2)q[i].y = read(),add(i-1,i);
		if (q[i].opt == 2)	add(q[i].x,i);
	}
	dfs(0);
	for (rg int i=1;i<=m;++i)   
	    if (q[i].opt == 3) printf("%d\n",ans[i]);
	return 0;
}
```


[此处借鉴了 Leasier 的代码思路](https://www.luogu.com.cn/blog/Leasier/solution-P5064)

代码的时间复杂度为 $O(n \log n +m(k+\frac{n}{k}))\ge O( n\sqrt{n})$， 空间为 $O(nk) \ge O(n)$ 可以过这道题。

当然，由于这道题压空间和时间，所以我建议你把 $block$ 开的大一点，否则会 MLE 。

### 易错点

* $k$ 没有全局定义。

* 除了 $bucket_i \le block$ 可以用 $short$ 类型定义，其余数组均不可以用 $short$ 定义，会爆炸！

* 在可撤销并查集中进行了路径压缩。

* 最后输出时把所有 $ans$ 都输出了。

* 回溯时出了问题，见上述代码。

### 压时空小技巧

这道题的空间和时间限制都非常严格，如果你用尽所有方法都被卡了的话，可以查看以下小技巧：

* 在时间或空间允许的轻况下调整 $block$ 的大小。

* 手写快读。

* 加上 ```register```

* 把 ```i++``` 改成 ```++i```

* 改用链式~~向前~~前向星。

具体可以参考大佬的博客  [Link](https://blog.csdn.net/qq_35950004/article/details/100893804)
