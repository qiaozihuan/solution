题目传送门：[P3235 [HNOI2014] 江南乐](https://www.luogu.com.cn/problem/P3235)

> 繁华弄影，陌上残霞，梦里醉江南。
>
> 拈棋戏子，漫度青春，梦醒乐江南。

这是一道博弈论的问题，划的再细些，是一个公平组合游戏。

公平组合游戏就是像 Nim 游戏两名玩家交替执行操作，并且两人可以执行的操作相同，直到无法执行就判输。对于这样的问题，我们有一个很大的帮手：SG 定理。

### 前置知识：SG 定理

在这之前，我们先讲一下“有向图游戏”。

有向图游戏顾名思义，就是在一个**有向无环图**中有一个棋子最初在起点上（这个起点唯一且确定），两个玩家轮流沿着有向边推动棋子，不能走的玩家判负。

看出来了吧，它跟公平组合游戏很像，正因如此，大部分的公平组合游戏都可以转换为有向图游戏。

有向图游戏无法后退，只能一往直前。所以对于一个状态 $i$，它的下一步就可以有 $a_i$ 种可能，这就是它的 $a_i$ 个**后继状态**。

函数 $\operatorname{mex}$ 为不属于一个集合中的最小非负整数，则状态 $i$ 的 SG 函数 $\operatorname{SG}(i)=\operatorname{mex}(\operatorname{SG}(f_1),\operatorname{SG}(f_2),…,\operatorname{SG}(f_{a_i}))$，$f$ 数组为状态 $i$ 的所有后继状态。

江南乐这个游戏与很多游戏一样，可以被拆成 $n$ 个不同起点的有向图游戏，那么我们就可以用 SG 定理来求解它：**当这 $n$ 个起点的 SG 函数的异或和不为 $0$ 时，先手必胜。**

设这个游戏的 $n$ 个起点分别为 $a_1$ 到 $a_n$，只有 $\operatorname{SG}(a_1)\oplus\operatorname{SG}(a_2)\oplus…\operatorname{SG}(a_n)\neq0$ 时，游戏的先手是必胜的。同时这个组合游戏的 SG 值也就求出来了，我们还可以用它进一步的求解。

（怎么样，想到分治或者递推了吗？）

### 题目分析

就如同所有的递推和分治一样，这个游戏也有一个边界。题目说了， _当每一堆石子的数量都严格小于 F 时，他就输掉_ ，所以当一堆石子的数量——一个状态的值小于 $F$ 时，它没有后继状态——无法操作就判负。所以所有小于 $F$ 的状态 SG 值都是 $0$。

由于 $F$ 在多组数据中给定且不变，又因为 $F$ 和石子数量都 $<10^5$，所以我们肯定可以先预处理出来从 $1$ 到 $10^5$ 的所有状态的 SG 值，然后再回答每次询问。

我们可以看出来，每个状态的后继状态就是被尽量平均分成的 $M$ 种状况，那我们就将这 $M$ 种状况的 SG 值分别异或起来就好了。那我们真的要一个一个去异或吗？

我们再从题目中找信息， _满足这 M 堆石子中石子数最多的一堆至多比石子数最少的一堆多 1。_ 尽量平均，即第 $i$ 堆石子顶多只有两种不同的后继状态：$\lfloor \dfrac{i}{m} \rfloor$ 和 $\lceil \dfrac{i}{m} \rceil$，这两种状态的数量分别是 $i\bmod m$ 和 $m-i\bmod m$。当两种情况的值相等时，后一种情况数量是 $0$，其它时候两者都相差 $1$，所以第二种情况又可以写为 $\lfloor \dfrac{i}{m} \rfloor+1$。

我们知道异或的基本性质：

- 两个相同的数异或，结果为 $0$

- 一个数与 $0$ 异或结果是它本身

推出：

- 偶数个相同的数相异或，两两抵消，结果为 $0$

- 奇数个相同的数相异或，两两抵消还剩一个，结果为它本身

所以只有 $\lfloor \dfrac{i}{m} \rfloor$ 或者 $\lfloor \dfrac{i}{m} \rfloor+1$ 为奇数个的时候我们才需要计算，而且只计算一遍就行。

当然这样预处理的时间复杂度是 $\mathcal O(5\times10^9)$，妥妥的 TLE。这时我们再考虑分块。

分块时因为 $\dfrac{i}{m}$ 在同一个整数区间内的结果都只有奇偶性的两种变化，所以用 $\lfloor \dfrac{i}{\lfloor \dfrac{i}{m} \rfloor} \rfloor$ 来整除分块再好不过了。

### 代码编写

预处理：

```cpp
for(int i=f;i<100000;i++){
int q1,q2,c,ans,r;
  for(int m=2;m<=i;m=i/q1+1){//整除分块
    q1=i/m,q2=i/m+1;
    int flag=((m==i/q1)?1:2);//本来写了一堆
    while(flag--){//然后一直 30 分，
      c=i%m,ans=0;//迫不得已看来下题解的处理方法
      if(c&1)ans^=SG[q2];//结果发现原来这么简单
      if((m-c)&1)ans^=SG[q1];
      k[ans]=i;
      m++;
    }
  }
}
```

这里 $i$ 的遍历从 $F$ 开始，因为 $F$ 之前的状态属于边界，数组默认设为 $0$。

$\operatorname{mex}$ 操作：

```cpp
int j;
for(j=0;j<100;j++){
  if(k[j]!=i) { 
    SG[i]=j;
    break;
  }
}
```

这里的 $j$ 就是最小的不属于 $i$ 后继集合里的非负整数。注意：不要像我一样脑抽用的 `while(j++)`。。。

主函数部分：

```cpp
cin>>t>>f;
while(t--) {
  cin>>n; 
  int ans=0;
  while(n--){
    int i;
    cin>>i;
    ans^=SG[i];
  }
  cout<<((ans)?1:0)<<' ';
}
return 0;
```

#### 完整代码

```cpp
#include<iomanip>
using namespace std;
int t,f,n,SG[100000],k[100];
int main(){
	ios::sync_with_stdio(0),cin.tie(0),cout.tie(0);
    cin>>t>>f;
    for(int i=f;i<100000;i++){
    	int q1,q2,c,ans,r;
        for(int m=2;m<=i;m=i/q1+1){
        	q1=i/m,q2=i/m+1;
            int flag=((m==i/q1)?1:2);
            while(flag--){
            	c=i%m,ans=0;
                if(c&1)ans^=SG[q2];
                if((m-c)&1)ans^=SG[q1];
                k[ans]=i;
                m++;
            }
		}
        int j;
		for(j=0;j<100;j++){
			if(k[j]!=i) { 
                SG[i]=j;
				break;
            }
		}
    }
    while(t--) {
        cin>>n; 
		int ans=0;
		while(n--){
			int i;
			cin>>i;
			ans^=SG[i];
        }
        cout<<((ans)?1:0)<<' ';
    }
    return 0;
}
```

[AC 记录](https://www.luogu.com.cn/record/172050078)（谢幕）（鞠躬）
