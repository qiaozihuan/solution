本文旨在从几何的角度出发，阐明单纯形法的原理与核心流程。

### Chapter 0 ~ 基本前置知识

读者请确保已经学习了半平面交和高中的平面解析几何。  
下文将补充高维解析几何的基本内容，已经知道的读者可以跳过。

我们已经知道，在二维空间中，直线的一般方程为

$$
Ax+By+C=0\quad(A^2+B^2\not =0)
$$

将其改写成以下形式

$$
{A\brack B}\cdot {x\brack y}=-C\quad(A^2+B^2\not =0)
$$

于是可以得到二维空间中直线一般方程的几何意义如下图所示

![](https://cdn.luogu.com.cn/upload/image_hosting/dqy474ea.png)

即，对直线 $l$ 上任意点 $P$，$\overrightarrow{OP}$ 与非零定向量 $\displaystyle{A\brack B}$ 的内积为定值 $-C$。  
也就是说，$\displaystyle{A\brack B}$ 是一个与直线 $l$ 垂直的非零向量，称为直线 $l$ 的 **法向量**。

这一几何意义显然可以在高维空间中作进一步的推广。例如，三维空间中平面的一般方程为

$$
Ax+By+Cz+D=0\quad(A^2+B^2+C^2\not=0)
$$

其中 $\begin{bmatrix}A\\ B\\ C\end{bmatrix}$ 是平面的一个法向量。

更进一步地，在 $n$ 维空间中，我们称方程

$$
a_1x_1+a_2x_2+\cdots+a_nx_n=C
$$

确定的几何体为 **超平面**，$\vec{a}=\begin{bmatrix}a_1\\a_2\\\vdots\\a_n\end{bmatrix}$ 即超平面的法向量。

显然，超平面就是线性方程组的一行。当我们联立多个超平面的方程时


$$ 
\begin{cases} 
a_{1, 1} x_1 + a_{1, 2} x_2 + \cdots + a_{1, n} x_n = b_1 \\ 
a_{2, 1} x_1 + a_{2, 2} x_2 + \cdots + a_{2, n} x_n = b_2 \\ 
\cdots \\ 
a_{m,1} x_1 + a_{m, 2} x_2 + \cdots + a_{m, n} x_n = b_n \end{cases}
$$



$$
A\vec{x}=\vec{b}
$$

求得的就是这些超平面的交，称为 **线性流形**，它就是我们熟知的点、直线、平面等平直的几何对象。

### Chapter 1 ~ 单纯形法的核心原理

接下来开始正式讲解单纯形法，首先让我们梳理一下线性规划问题所蕴含的几何结构。

我们已经知道，二元一次不等式组，即半平面交

$$
\begin{cases}
	a_1x+b_1y\le c_1\\
	a_2x+b_2y\le c_2\\
	\cdots\\
	a_mx+b_mx\le c_m
\end{cases}
$$

求得的点集是一个二维凸包，相应地，$n$ 元一次不等式组

$$ 
\begin{cases} 
a_{1, 1} x_1 + a_{1, 2} x_2 + \cdots + a_{1, n} x_n \le b_1 \\ 
a_{2, 1} x_1 + a_{2, 2} x_2 + \cdots + a_{2, n} x_n \le b_2 \\ 
\cdots \\ 
a_{m,1} x_1 + a_{m, 2} x_2 + \cdots + a_{m, n} x_n \le b_n \end{cases}
$$

$$
A\vec{x}\le\vec{b}
$$

求得的就是一个 $n$ 维凸包。所谓线性规划，就是在 $n$ 元一次不等式组的约束下，最大化

$$
c_1x_1+c_2x_2+\cdots+c_nx_n=\vec{c}\cdot\vec{x}
$$

的值。根据内积的几何意义，这就是说，我们需要求解原凸包在向量 $\vec{c}$ 方向下的   
“最高点”，如下图所示

![](https://cdn.luogu.com.cn/upload/image_hosting/aqhpytzs.png)

在三维空间中，想象一个垂直于向量 $\vec{c}$ 的平面，朝着与向量 $\vec{c}$ 相反的方向靠近凸包。那么，  
凸包上最先与该平面贴合的可能是凸包的一个顶点，也可能是凸包的某条棱或某个面。这都说明，  
**目标函数的最大值一定能在凸包的某个顶点处取**。

![](https://cdn.luogu.com.cn/upload/image_hosting/27tenuib.png)

----------------------------------------------

至此便可以开始阐述单纯形法的原理了。单纯形法的基本思想是 **爬山算法**。具体地，  
单纯形法就是从凸包的任意一个顶点（可行解）出发，朝着 $\vec{c}$ 的方向，  
不断沿着棱爬到下一个顶点，直至爬到 “山顶”。

![](https://cdn.luogu.com.cn/upload/image_hosting/tbn8r0w5.png)

既然使用了爬山算法，那么自然需要证明山顶是唯一的。不难发现，凸包的凸性自然地保证了这一点：  
假如存在两个最高点 $P,Q$，那么在 $P,Q$ 之间必定存在一个凹陷，这就破坏了凸包的凸性。

![](https://cdn.luogu.com.cn/upload/image_hosting/0jwk37w0.png)

### Chapter 2 ~ 从几何到代数

从几何角度理解了单纯形法后，我们接下来就要将这一切落实到代数推导上。

第一个问题是，那么多可行解，究竟哪些解是凸包的顶点？不难发现，对于线性规划的每一条约束

$$
a_{i,1}x_1+a_{i,2}x_2+\cdots+a_{i,n}x_n\le b_i
$$

若将其强制取等号，得到的超平面就是凸包的一个面

$$
a_{i,1}x_1+a_{i,2}x_2+\cdots+a_{i,n}x_n=b_i
$$

在此基础上，如果联立 $n$ 维凸包任意 $n$ 个面的方程

$$
\begin{cases}
	a_{p_1,1}x_1+a_{p_1,2}x_2+\cdots+a_{p_1,n}x_n=b_{p_1}\\
	a_{p_2,1}x_1+a_{p_2,2}x_2+\cdots+a_{p_2,n}x_n=b_{p_2}\\
	\cdots\\
	a_{p_n,1}x_1+a_{p_n,2}x_2+\cdots+a_{p_n,n}x_n=b_{p_n}
\end{cases}\quad(1\le p_1<p_2<\cdots<p_n\le m)
$$

所求得的解如果是唯一的，要么在凸包之外（不可行），要么是凸包的一个顶点。  
也就是说，凸包的顶点就是 **从所有不等式约束中任选 $n$ 条强制取等号，所求得的唯一可行解**。

知道了代数上如何求得凸包的顶点，我们便明白了代数上如何实现  
“沿着凸包的棱爬到下一个顶点”了——我们只需要从 $n$ 条强制取等号的不等式中，  
选出一条替换为其他约束即可。这一操作便称为 **转轴（pivot）** 操作。

$$
\begin{matrix}
a_{i,1}x_1+a_{i,2}x_2+\cdots+a_{i,n}x_n=b_i\\
a_{j,1}x_1+a_{j,2}x_2+\cdots+a_{j,n}x_n\le b_j
\end{matrix}\Rightarrow\begin{matrix}
a_{i,1}x_1+a_{i,2}x_2+\cdots+a_{i,n}x_n\le b_i\\
a_{j,1}x_1+a_{j,2}x_2+\cdots+a_{j,n}x_n=b_j
\end{matrix}
$$

转轴前后，我们需要验证所到达的是否真的是凸包的顶点（解是否唯一且可行），  
且目标函数的值是否增加。如果只是朴素地解出顶点验证这些，需要 $\Theta(n^3)$ 的高斯消元。

下文将指出，通过合适的代数表示，我们可以将转轴操作的复杂度压缩到 $\Theta(nm)$。

### Chapter 3 ~ 标准型和松弛型

>注：不同教材（《算法导论》、《最优化方法》）中对线性规划标准型和松弛型的定义有所不同，此处不采用 OI wiki 的定义，而是采用 2016 年国家集训队论文《浅谈线性规划与对偶问题》与《浅谈线性规划在信息学竞赛中的应用》的定义。其与 OI wiki 定义的对应关系如下：
> |2016 集训队论文|OI wiki|
> |:----:|:-----:|
> |标准型|不等式形式|
> |松弛型|松弛形式（标准形式的一种特殊情形）|

对于一个一般形式的线性规划

$$
\max\{\vec{c}\cdot\vec{x}|A\vec{x}\le \vec{b}\}
$$

通过将每个变量拆成两个非负变量之差，即可将其转化为线性规划的 **标准型**

$$
\max\{\vec{c}\cdot\vec{x}|A\vec{x}\le \vec{b},\vec{x}\ge 0\}
$$

与一般形式相比，标准型线性规划的区别在于其要求 $\vec{x}\ge 0$，即所有变量的取值非负，    
这意味着，如果 $\vec{b}\ge 0$，则原点 $\vec{0}$ 就是凸包 

$$
\{\vec{x}\in\R^n|A\vec{x}\le \vec{b},\vec{x}\ge 0\}
$$

的一个顶点。

原点对于标准型具有特殊地位。单纯形法的迭代过程中，我们总是假定当前所处的顶点就是原点。  

现在我们希望从原点，沿着凸包的棱走到与原点相邻的顶点。根据上一章的讨论，这就是说，    
本来所有变量 $x_1,x_2,\cdots,x_n$ 都强制取零，现在我们取消某个变量 $x_i$ 强制取零的限制，  
转而让 $A\vec{x}\le\vec{b}$ 中某条不等式约束强制取等号

$$
\begin{matrix}
	x_i=0\\
	a_{j,1}x_1+a_{j,2}x_2+\cdots+a_{j,n}x_n\le b_j
\end{matrix}\Rightarrow \begin{matrix}
	x_i\ge 0\\
	a_{j,1}x_1+a_{j,2}x_2+\cdots+a_{j,n}x_n=b_j
\end{matrix}\qquad(1)
$$

接下来便是单纯形法实现转轴操作的关键，设

$$
x_{n+j}=b_j-a_{j,1}x_1-a_{j,2}x_2-\cdots-a_{j,n}x_n\qquad(2)
$$

（新变量记为 $x_{n+j}$ 的原因将在下文给出），则 $(1)$ 式就变成了

$$
\begin{matrix}
	x_i=0\\
	x_{n+j}\ge 0
\end{matrix}\Rightarrow \begin{matrix}
	x_i\ge 0\\
	x_{n+j}=0
\end{matrix}
$$

也就是说，我们只需要做一次变量代换，用 $x_{n+j}$ 替代 $x_i$，即可将原标准型转换为一个新的标准型。  
且 **新标准型的原点就是原标准型中我们希望前往的，与原点相邻的顶点**。


变量代换前后，我们需要相应地修改目标函数 $\vec{c}\cdot\vec{x}$ 和不等式约束 $A\vec{x}\le \vec{b}$ 的形式。  
$(2)$ 式中将 $x_i$ 用其他变量表示，得

$$
x_i=\dfrac{1}{a_{j,i}}(b_j-a_{j,1}x_1-a_{j,2}x_2-\cdots-a_{j,i-1}a_{i-1}-x_{n+j}-a_{j,i+1}a_{i+1}-\cdots-a_{j,n}x_n)
$$

于是显然，修改目标函数和不等式约束形式的复杂度为 $\Theta(nm)$。  
并且，我们很容易验证我们前进的方向是否是正确的——由于 $b_j\ge 0$，  
$x_1,x_2,\cdots,x_{i-1},x_{n+j},x_{i+1},\cdots,x_n$ 强制取零时 $x_i=\dfrac{b_j}{a_{j,i}}$，为了满足 $x_i\ge 0$ 的约束，  
变量代换成立的前提便是

$$
a_{j,i}>0
$$

并且我们很容易算出变量代换后，原点处目标函数的取值增加了 $\dfrac{c_ib_j}{a_{j,i}}$。也就是说，   
$c_j>0$ 便是目标函数值增加的条件。

如此一来，我们便使用 $\Theta(nm)$ 的复杂度完成了转轴操作。

----------------------------------------

除了确定目标函数的最大值，我们还需要求解目标函数取最大值时 $x_1,x_2,\cdots,x_n$ 的取值。  
幸运的是，虽然转轴操作前后标准型的形式发生了变化，我们依然可以实时跟踪初始变量的取值。  

通过 $(2)$ 式，我们可以给每条不等式约束都定义一个同样的变量。  
这样添加完变量 $x_{n+1},x_{n+2},\cdots,x_{n+m}$ 后，即可将标准型转换为如下形式

$$
\max\{\vec{c}\cdot\vec{x}|[A|I]\vec{x}=\vec{b},\vec{x}\ge 0\}
$$

这一形式称为线性规划的 **松弛型**。显然，任选 $x_1,x_2,\cdots,x_{n+m}$ 中的 $m$ 个变量作为主元，  
我们都能通过高斯消元，将主元用其余 $n$ 个自由元表示出来

$$
\begin{cases}
	x_{p_1}=b_{1}'-a_{1,1}'x_{q_1}-a_{1,2}'x_{q_2}-\cdots-a_{1,n}'x_{q_n}\\
	x_{p_2}=b_{2}'-a_{2,1}'x_{q_1}-a_{2,2}'x_{q_2}-\cdots-a_{2,n}'x_{q_n}\\
	\cdots\\
	x_{p_m}=b_{m}'-a_{m,1}'x_{q_1}-a_{m,2}'x_{q_2}-\cdots-a_{m,n}'x_{q_n}
\end{cases}
$$

从而将松弛型转换成以 $x_{q_1},x_{q_2},\cdots,x_{q_n}$ 为变量的标准型。这就是将设的新变量记为 $x_{n+j}$ 的原因。  
因此，我们称以上操作中作为主元的变量为 **基变量**，作为自由元的变量为 **非基变量**。  
于是从松弛型的角度看，标准型的转轴操作即可表述为 **选定一个非基变量，将它和一个基变量互换**。   

并且，由于非基变量强制取 $\vec{0}$ 时，基变量的取值固定为 $\vec{b}$，  
我们总是可以实时跟踪所有变量的取值，这样不论初始变量   
$x_1,x_2,\cdots,x_n$ 是作为基变量还是非基变量，我们都能直接在 $\vec{b}$ 中查到其取值。

综上，转轴操作的代码实现如下：

```cpp
typedef long double ld;
ld a[256][256],b[256],c[256];
//松弛型的参数（Ax=b，最大化 c⋅x），且矩阵 A 右侧为单位矩阵（即左边的列为非基变量，右边为基变量）
ld ans; 	//对应标准型在原点的目标函数取值
int id[256],pos[256];//第 i 列的变量编号，编号为 i 的变量所在列
ld pivot(int u,int v){
	//u 为入基变量（非基变量（自由元）->基变量（主元）），为列 1<=u<=n
	//v 为出基变量（基变量（主元）->非基变量（自由元）），为行 1<=v<=m
	std::swap(id[u],id[n+v]);//交换基变量和非基变量
	pos[id[u]]=id[u],pos[id[n+v]]=id[n+v];
	const ld get=a[v][u];
	a[v][u]=1;
	for(int i=1;i<=m;++i) if(i!=v){ //变量代换，修改标准型除第 v 行的约束形式
		a[i][u]/=-get;
		for(int j=0;j<=n;++j) if(j!=u)
			a[i][j]+=a[i][u]*a[v][j];
		b[i]+=a[i][u]*b[v];
	}
	const ld cu=c[u];
	b[v]/=get,c[u]=0;
	for(int j=0;j<=n;++j) //修改标准型第 v 行约束和目标函数的形式
		a[v][j]/=get,c[j]-=cu*a[v][j];
	return ans+=cu*b[v],get; //计算目标函数增量
}
```

### Chapter 4 ~ 单纯形法的具体流程与实现细节

完成了转轴操作的具体实现后，我们终于可以着眼于单纯形法整体流程的实现了。  
有了之前的铺垫，单纯形法的大致流程如下：

1. 找到凸包的一个顶点（可行解）作为迭代起点，即通过转轴操作使得 $\vec{b}\ge 0$。
2. 不断地选择一个 $c_i>0$ 的变量 $x_i$ 作为入基变量（朝着目标函数增加的方向前进），  
   再选择一个 $a_{j,i}>0$ 的变量 $x_{n+j}$ 作为出基变量（走到的点仍是凸包的顶点），执行转轴操作。
3. 判断当前顶点（原点）是最优解或无界（原问题的答案是无穷大）。

我们首先解决 3. ，即如何判定当前顶点是最优解或无界。显然有

- 若每个非基变量 $x_i$ 均有 $c_i\le 0$，意味着不论哪个非基变量增大均不会增加目标函数的值，  
  则我们已经到达了山顶，当前解是最优解。
- 若存在 $c_i>0$，但是对于每个非基变量 $x_j$，均有 $a_{j,i}\le 0$，意味着非基变量 $x_i$ 可以无限增大，  
  使得目标函数值无限增长，原问题的答案是无穷大。

-----------------------------------------

接下来解决 2.，其关键在于满足要求 $c_i>0,a_{j,i}>0$ 的变量 $x_{i},x_{n+j}$ 有多个时，  
选取哪个入基变量和出基变量更合适。  

虽然选取时我们已经对 $c_i$ 和 $a_{j,i}$ 作出了限制，但执行转轴操作后，$x_i$ 在原点处的取值为

$$
\dfrac{b_j}{a_{j,i}}
$$

这意味着 $b_j=0$ 时，转轴前后 $x_i$ 的取值没有改变。从几何的角度看，  
这意味着出现了 $n+1$ 个超平面共一点（如三维空间中四面共点）的局面，  
转轴操作没有改变当前顶点的位置，只是改变了决定当前顶点位置的超平面。  
这被称为线性规划的 **退化**。

下图说明这样的转轴操作有时甚至是必需的：

![](https://cdn.luogu.com.cn/upload/image_hosting/s55pi5wx.png)

（如上图所示，红色的面即当前标准型选取的非基变量。此时由于四面共点，  
要到达 $\vec{c}$ 方向的最高点，必须执行一次不改变目标函数值的转轴）

不过，退化实际上并不影响我们对最优解的判定，只是增加了转轴的次数。  
我们只需要防止算法一直在同一个点上打转，避免出现循环即可。

我们可以通过 **字典序规则** 来避免退化时出现循环。设当前矩阵中，编号（即在初始矩阵中的列号）  
为 $i$ 的变量在第 $p_i$ 列。在确定了入基变量为第 $i$ 列时，我们总是选取满足 $a_{j,i}>0$ 且
$$
\begin{pmatrix}
	\dfrac{b_j}{a_{j,i}}&\dfrac{a_{j,p_1}}{a_{j,i}}&\dfrac{a_{j,p_2}}{a_{j,i}}&\cdots
	&\dfrac{a_{j,p_{n+m}}}{a_{j,i}}
\end{pmatrix}
$$
的字典序最小的行 $j$ 作为出基变量。  
可以证明，字典序规则相当于对线性规划问题中的参数进行微扰，从而避免了退化的情况出现。

字典序规则并没有规定入基变量的选择，后者决定了算法的执行效率。常见的规则如下：

- 选择最先找到的，$c_i>0$ 的入基变量。
- 选择编号（在初始矩阵中的列号）最小的，$c_i>0$ 的入基变量。
- 选择 $c_i$ 最大的入基变量。
- 在确定每个 $c_i>0$ 的入基变量对应的出基变量后，  
  选择转轴之后目标函数增量 $\dfrac{c_ib_j}{a_{j,i}}$ 最大的入基变量。（Dantzig 规则）
- 在确定每个 $c_i>0$ 的入基变量对应的出基变量后，选择其中对应着最陡的棱，  
  即 $\dfrac{c_i}{a_{j,i}}$ 最大的入基变量。（最陡边规则）
- 随机选择一个 $c_i>0$ 的入基变量。

对于目前所有已知的转轴规则，都存在特殊构造的例子，能够将转轴次数卡到指数级。  
也就是说，单纯形法的理论最坏复杂度是指数级的。  
但是，通过选取适当的转轴规则，可以在大致 $2m$ 次转轴内得到大多数问题的最优解。

以下便是单纯形法主流程的一个示例代码，其中入基变量的选择采用 Dantzig 规则：

```cpp
typedef long double ld;
const ld eps=1e-18;
ld a[256][256],b[256],c[256];
//松弛型的参数（Ax=b，最大化 c⋅x），且矩阵 A 右侧为单位矩阵（即左边的列为非基变量，右边为基变量）
ld ans; 	//对应标准型在原点的目标函数取值
int id[256],pos[256];//第 i 列的变量编号，编号为 i 的变量所在列
bool simplex(){
	while(1){
		bool best=1;
		for(int u=0;u<=n;++u) if(eps<=c[u]){ //判定最优解或无界
			best=0;
			bool unbounded=1;
			for(int v=1;v<=m;++v) 
				if(eps<=a[v][u]) unbounded=0;
			if(unbounded) return 1;//无界（x_u 可以无限增大）
		}
		if(best) return 0; //达到最优解
		int nextu=-1,nextv=-1;
		for(int u=0;u<=n;++u) if(eps<=c[u]){ 
			int v_=-1;
			for(int v=1;v<=m;++v) if(eps<=a[v][u]){ //出基变量选取采用字典序法则
				if(v_==-1) v_=v;
				else if(b[v]/a[v][u]+eps<=b[v_]/a[v_][u]) v_=v;
				else if(abs(b[v]/a[v][u]-b[v_]/a[v_][u])<=eps) 
					for(int i=0;i<=n+m;++i){
						if(a[v][pos[i]]/a[v][u]+eps<=a[v_][pos[i]]/a[v_][u]) v_=v;
							else if(abs(a[v][pos[i]]/a[v][u]-a[v_][pos[i]]/a[v_][u])<=eps) 
								continue;
							break;
						}
			}
			if(v_!=-1){ //入基变量选取采用 Dantzig 规则
				if(nextu==-1) nextu=u,nextv=v_;
				else if(c[nextu]*b[nextv]*a[v_][u]<=c[u]*b[v_]*a[nextv][nextu])   
					nextu=u,nextv=v_;
			}
		}
		pivot(nextu,nextv);
	}
}
```

--------------------

最后我们来解决 3.，即存在 $b_j<0$ 时，如何找到原凸包的一个顶点作为单纯形法的迭代起点。  

设 $w=\min\{b_k|k\in[1,n]\cap\N\}$ 是所有 $b_k$ 的最小值。  
增设一个人工变量 $x_0$，将原标准型中的每条不等式约束

$$
a_{j,1}x_1+a_{j,2}x_2+\cdots+a_{j,n}x_n\le b_j
$$

改写为

$$
x_0+a_{j,1}x_1+a_{j,2}x_2+\cdots+a_{j,n}x_n\le b_j-w
$$

再增加一条不等式约束

$$
x_0\le -w\qquad(3)
$$

我们便得到了一个辅助线性规划，其目标为最大化 $x_0$ 的值

$$
\max\left\{x_0|x_0I+\begin{bmatrix}
	A\\\hline\vec{0}^T
\end{bmatrix}\vec{x}\le \begin{bmatrix}
	\vec{b}\\\hline\vec{0}^T
\end{bmatrix}-\begin{bmatrix}
	w\\w\\\vdots\\w
\end{bmatrix}\right\}
$$

显然，原点是这个标准型线性规划的可行解。通过求解辅助线性规划的最优解是否为 $-w$，  
即可判定原线性规划是否存在可行解。  

设 $(3)$ 式对应的基变量为 $x_{n+m+1}$。  
若原线性规划存在可行解，则在求解完辅助线性规划后，$x_0$ 将变成基变量，  
而 $x_{n+m+1}$ 将变成非基变量。只需要将 $x_{n+m+1}$ 对应的列和 $x_0$ 对应的行抹去，  
即可得到原线性规划的一个顶点。

需要注意的一点是，在求解辅助线性规划时，我们需要同步更新原线性规划的目标函数形式。

### Code

```cpp
//this code is made by warzone
//2026.3.20 23:07
#include<string.h>
#include<iostream>
#include<iomanip>
#include<algorithm>
typedef long double ld;
inline ld abs(ld x){
	return x>0? x:-x;
}
int n,m;//非基变量（自由元）和基变量（主元）个数
const ld eps=1e-14L;
struct LP{//单纯形表
	ld a[256][256],b[256],c[256],ans;
	int id[256],pos[256];
	virtual ld pivot(int u,int v){//转轴操作
		std::swap(id[u],id[n+v]);
		pos[id[u]]=id[u],pos[id[n+v]]=id[n+v];
		const ld get=a[v][u];
		a[v][u]=1;
		for(int i=1;i<=m;++i) if(i!=v){
			a[i][u]/=-get;
			for(int j=0;j<=n;++j) if(j!=u)
				a[i][j]+=a[i][u]*a[v][j];
			b[i]+=a[i][u]*b[v];
		}
		const ld cu=c[u];
		b[v]/=get,c[u]=0;
		for(int j=0;j<=n;++j)
			a[v][j]/=get,c[j]-=cu*a[v][j];
		return ans+=cu*b[v],get;
	}
	bool simplex(){//单纯形法主流程
		while(1){
			bool best=1;
			for(int u=0;u<=n;++u) if(eps<=c[u]){
				best=0;
				bool unbounded=1;
				for(int v=1;v<=m;++v) 
					if(eps<=a[v][u]) unbounded=0;
				if(unbounded) return 1;
			}
			if(best) return 0;
			int nextu=-1,nextv=-1;
			for(int u=0;u<=n;++u) if(eps<=c[u]){ 
				int v_=-1;
				for(int v=1;v<=m;++v) if(eps<=a[v][u]){
					if(v_==-1) v_=v;
					else if(b[v]/a[v][u]+eps<=b[v_]/a[v_][u]) v_=v;
					else if(abs(b[v]/a[v][u]-b[v_]/a[v_][u])<=eps) 
						for(int i=0;i<=n+m;++i){
							if(a[v][pos[i]]/a[v][u]+eps<=a[v_][pos[i]]/a[v_][u]) v_=v;
								else if(abs(a[v][pos[i]]/a[v][u]-a[v_][pos[i]]/a[v_][u])<=eps) 
									continue;
								break;
							}
				}
				if(v_!=-1){
					if(nextu==-1) nextu=u,nextv=v_;
					else if(c[nextu]*b[nextv]*a[v_][u]<=c[u]*b[v_]*a[nextv][nextu])   
						nextu=u,nextv=v_;
				}
			}
			pivot(nextu,nextv);
		}
	}
};
struct auxLP: public LP{//辅助线性规划
	ld c[256],ans;//对原始线性规划目标函数的备份
	ld pivot(int u,int v) override{ //辅助线性规划转轴时，同步原线性规划的目标函数
		const ld get=LP::pivot(u,v),cu=c[u];
		c[u]=0;
		for(int j=0;j<=n;++j) c[j]-=cu*a[v][j];
		return ans+=cu*b[v],get;
	}
	inline void copy(){
		memcpy(LP::c,c,sizeof(c));
		LP::ans=ans;
	}
	inline void operator()(){ //将辅助线性规划的最优解恢复为原线性规划的顶点
		[&](){
			for(int i=1;i<=m;++i) if(id[n+i]==n+m)
				for(int j=0;j<=n;++j) if(a[i][j]>eps)
					return void(pivot(j,i));
		}();
		for(int i=1;i<=n;++i) if(id[i]==n+m){
			std::swap(id[0],id[i]);
			pos[id[0]]=id[0],pos[id[i]]=id[i];
			std::swap(c[0],c[i]);
			for(int j=1;j<=m;++j) std::swap(a[j][0],a[j][i]);
			break;
		}
		for(int i=1;i<m;++i) if(id[n+i]==0){
			std::swap(id[n+i],id[n+m]);
			pos[id[n+i]]=n+i,pos[id[n+m]]=n+m;
			std::swap(b[i],b[m]);
			for(int j=0;j<=n;++j) std::swap(a[i][j],a[m][j]);
			break;
		}
		c[0]=0;
		for(int i=1;i<=m;++i) a[i][0]=0;
		--m;
		copy();
	}
}lp;
using std::cin;
int main(){
	std::ios::sync_with_stdio(false);
	cin>>n>>m;
	for(int i=1;i<=n;++i) cin>>lp.c[i];
	int min=1;
	for(int i=1;i<=m;++i){
		for(int j=1;j<=n;++j)
			cin>>lp.a[i][j];
		cin>>lp.b[i];
		if(lp.b[min]>lp.b[i]) min=i;
		lp.a[i][n+i]=1;
	}
	lp.a[m+1][n+m+1]=1;
	for(int i=1;i<=n+m+1;++i) lp.id[i]=lp.pos[i]=i;
	if(lp.b[min]<0){ //需要辅助线性规划找可行解
		const ld get=-lp.b[min];
		for(int i=1;i<=m;++i) if(lp.b[i]<0)
			lp.b[i]+=get,lp.a[i][0]=1;
		++m,lp.a[m][0]=1,lp.b[m]=get;
		for(int i=1;i<=n;++i) ((LP&)(lp)).c[i]=0;
		((LP&)(lp)).c[0]=1;
		if(lp.simplex()) return -1;//辅助线性规划不存在无界的情况
		if((LP(lp)).ans+eps<get) return puts("Infeasible"),0;
		for(int i=0;i<=n;++i) 
			if(lp.id[i]==0) return puts("Infeasible"),0;
		lp();
	}else lp.copy();
	if(lp.simplex()) return puts("Unbounded"),0;
	std::cout<<std::fixed<<std::setprecision(10)<<lp.ans<<'\n';
	ld ans[256];
	for(int i=1;i<=n;++i) ans[lp.id[i]]=0;
	for(int i=1;i<=m;++i)
		ans[lp.id[n+i]]=lp.b[i];//直接从单纯形表中提取变量的取值
	for(int i=1;i<=n;++i)
		std::cout<<std::fixed<<std::setprecision(10)<<ans[i]<<' ';
	return 0;
}
```
