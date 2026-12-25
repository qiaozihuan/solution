很有意思的题目，就是我代码能力太差，写了很久。

> 看本题解之前，请先看懂以下的操作：
> 
> **约束** $A$ 和 $B$：进行一些操作，使当 $A$ 的值确认时，可以确认 $B$ 的值；同样地，当 $B$ 的值确认时，可以确认 $A$ 的值。
> 
> 这需要 $4$ 步，具体实现可以看代码中的 Combine 函数。

拿到手，认为给定三个序列一定有什么深意，发现如果完全相同非常好处理：

我们认为他是独立的，单独处理，具体方法如下：

假设三个序列中该项全部为 $1$，只需规定该项为 $0$ 时一定为 $1$，就可以制造矛盾，从而使该项全部为 $1$。

反之亦然，不做赘述。

否则，会出现三个数字分别为 $1, 1, 0$ 或者 $1, 0, 0$（排序不分前后）的情况。无论哪种情况，我们发现，都会有一个序列中的一项是独一无二的，我们称其为该序列的特征项，并且所有特征项组成一个该序列的特征序列。

$B$，$C$ 中与 $A$ 的特征项对应的项组成的序列一定与 $A$ 的特征序列处处相反，所以，三个序列中，对于所有 $A$ 的特征项，只有两种可能，$A$ 或反 $A$。

形象化地，假如 $A$ 的特征项组成的序列为：


```
1 1 0 0 1
```

那么，$B$ 和 $C$ 对应项一定是：

```
0 0 1 1 0
```

约束以上的第一项和其余所有项。

 _以上的约束操作本质是建立一个 SCC，使任意一项确定时其余所有项都确认，为了偷懒采用建立菊花，另一种可行的方案是建立一个环，边数会少一半。_ 

 现在我们来考虑无解，就是说，会有一个数字没有办法被约束。

 先抛一个非常简单的无解例子，建议大家手玩后看讲解：

 
```
1 0 0
0 1 0
0 0 1
```

以下这个数列无论如何都不会被限制到：

```
0 0 0
```

为什么呢？

因为假设这个位置的值为 $0$，他就不会被用来限制任何一个位置。

换而言之，无论你的做法是什么，对于以上的例子，你输出的第一项都不会带感叹号。

而本质的原因，就是三个序列都有特征值，以上的例子其实是一个元，对于其中一列全部取反，或者交换两列，这么操作若干次后，得到的都是元。

原理是，这本质是一个数独，每行每列都有一个特征值。对于一列，只有特征值可以用来限制其他值，假设这个值不是特征值，我们抽掉特征值的一行，那么对于另一列，这一行上如果是特征值，另一行就不是；如果这行不是，另一行就是，出现了：非特征值+特征值和非特征值+非特征值，无论约束哪两个都会矛盾。

所以不能三行都有特征值。此时是否一定有解呢?

不妨分类：

没有特征值，所有的项都独立处理即可。

只有一行有特征值，设特征序列 $A$，则只有 $A$ 和 $!A$，不做赘述。

两行有特征值，设特征序列 $A$、$B$，其相反序列（所有位置全部取反）为 $!A$，$!B$，则共有四种。

$A+B$，$A+!B$，$!A+B$，$!A+!B$

有特征的序列分别是 $A+!B$ 和 $!A+B$，看一下剩下的一个序列是 $A+B$ 还是 $!A+!B$ 即可，排除掉另一个。

排除的过程是半个约束，具体实现见代码。


```cpp
#include<bits/stdc++.h>
using namespace std;

int a[505][5];
int n, ans;
vector<int> ft[4];
void Combine(int Nod1, int id1, int Nod2, int id2)
{
	int v1 = a[id1][Nod1], v2 = a[id2][Nod2];
	if(v1 ^ v2 == 0)
	{
		printf("x%d -> x%d\n", id1, id2);
		printf("x%d -> x%d\n", id2, id1);
		printf("!x%d -> !x%d\n", id1, id2);
		printf("!x%d -> !x%d\n", id2, id1);
	}
	if(v1 ^ v2)
	{
		printf("x%d -> !x%d\n", id1, id2);
		printf("!x%d -> x%d\n", id2, id1);
		printf("x%d -> !x%d\n", id2, id1);
		printf("!x%d -> x%d\n", id1, id2);
	}
}

// 独立处理的部分
void DealInd()
{
	for(int i = 1; i <= n; i++)
	{
		int TYPE = a[i][1] + a[i][2] + a[i][3];
		if(TYPE == 0)
			printf("x%d -> !x%d\n", i, i);
		else if(TYPE == 3)
			printf("!x%d -> x%d\n", i, i);
	}
}

int main()
{
	cin >> n;
	for(int op = 1; op <= 3; op++)
		for(int i = 1; i <= n; i++)
			cin >> a[i][op];
	for(int i = 1; i <= n; i++)
	{
		int TYPE = a[i][1] + a[i][2] + a[i][3];
		if(TYPE == 1 || TYPE == 2)
		{
			int Feature;
			for(int j = 1; j <= 3; j++)
				if(a[i][j] == -TYPE + 2) // 这行是一点小技巧，如果有两个 1 那么就是找 0，反之亦然
					Feature = j;
			ft[Feature].emplace_back(i);
		}
		else
			ans++;
	}
	int EmpNum = ft[1].empty() + ft[2].empty() + ft[3].empty();
	if(EmpNum == 0)
	{
		cout << -1 << endl;
		return 0;
	}
	
	if(EmpNum == 3)
	{
		cout << ans << endl;
		DealInd();
		return 0;
	}

	if(EmpNum == 2)
	{
		int Em;
		for(int i = 1; i <= 3; i++)
			if(!ft[i].empty())
				Em = i;
		cout << ans + 4 * (ft[Em].size() - 1) << endl; // 独立处理的数量加菊花的边数
		DealInd();
		for(int i = 1; i < ft[Em].size(); i++)
			Combine(Em, ft[Em][0], Em, ft[Em][i]);
		return 0;
	}
	int Em, H1, H2;
	for(int i = 1; i <= 3; i++)
		if(ft[i].empty())
			Em = i, H1 = i % 3 + 1, H2 = (i % 3 + 1) % 3 + 1;
	cout << ans + 4 * (ft[H1].size() - 1) + 4 * (ft[H2].size() - 1) + 1 << endl; // 两朵菊花
	DealInd();
	for(int i = 1; i < ft[H1].size(); i++)
		Combine(H1, ft[H1][0], H1, ft[H1][i]);
	for(int i = 1; i < ft[H2].size(); i++)
		Combine(H2, ft[H2][0], H2, ft[H2][i]);
	int st1 = ft[H1][0], st2 = ft[H2][0];
// 下面就是所谓的半个约束，建议手玩，不好理解
	if(a[st1][Em] && a[st2][H2])
		printf("!x%d -> !x%d\n", st1, st2);
	if(a[st1][Em] && !a[st2][H2])
		printf("!x%d -> x%d\n", st1, st2);
	if(!a[st1][Em] && a[st2][H2])
		printf("x%d -> !x%d\n", st1, st2);
	if(!a[st1][Em] && !a[st2][H2])
		printf("x%d -> x%d\n", st1, st2);
	return 0;
}

```

最后提一嘴，题目样例有点水了，给一组精炼的样例，很适合手玩：

```
4
0 1 0 1
1 0 1 0
1 1 1 1
```
