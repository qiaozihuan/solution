好题！写篇题解纪念一下被 $\mathcal{O}(n^2)$ 做法卡了七个小时……

~~这里吐槽一下官方题解的抽象~~。于是就写一篇推导过程多一点的题解，~~至少让愿意看的人看懂~~。

### 性质
> 假设在无序数列 $a$ 中，任意两数的异或和的最小值应该出现在排序后任意两个相邻的数之间。

~~这里楼上题解证得很详细，此处就不证了~~。

显然考虑对数列排序后 DP：

### $\mathcal{O}(n^3)$ 做法
题面要求相当于把序列 $a$ **恰好**分入两个数列 $b,c$ 使对于任意两个属于相同数列的元素 $u,v$ 和对应数列的 $k$ 有 $u\oplus v \leqslant k$。

记 $f_{i,j}$ 为当序列 $b,c$ 末尾元素分别是 $a_i,a_j$ 时的总答案数，易得转移方程为：

$$f_{i,j}=\sum_{k\in[1,i)}f_{k,j}(a_k \oplus a_i \geqslant k_1)+\sum_{k\in[1,i)}f_{i,k}(a_k \oplus a_j \geqslant k_2)$$

### $\mathcal{O}{(n^2)}$ 做法
对上面的方程稍加优化即可得出，规定 $f_{i,j,0/1}$ 为考虑插入数 $a_i$，此时末尾元素**非** $a_i$ 的序列末尾元素为 $a_j$ 时的总方案数，第三维为 $0$ 代表 $a_i$ 插在了序列 $b$ 后，$1$ 代表插在了 $c$ 后。于是我们得到转移方程（以下是对于插入 $b$ 序列半边的推导，另外半边类似，不过多赘述。）：

$$f_{i,j,0}=f_{i-1,j,0}(j<i-1)(a_{i-1}\oplus a_i\geqslant k_1)$$

特别地，当 $j=i-1$ 时有：

$$f_{i,i-1,0}=\sum_{j\in[1,i-1)}f_{i-1,j,1}(a_i\oplus a_j\geqslant k_1)$$

### $\mathcal{O}(n \log n)$ 做法
题目中的操作都带有异或相关条件，考虑使用 01-Trie 优化，沿上述方程继续推导如下。

注意到对于方程在 $i$ 处的状态只与 $i-1$ 处的状态有关，兼之要采用数据结构优化，瞬间联想到[方伯伯的玉米田](https://www.luogu.com.cn/problem/P3287)，这里处理方法类似，利用滚动压去第一维后，可以发现每次的更新变为了：

$$f_{j,0} \longleftarrow f_{j,0} (0\leqslant j<i-1)(a_{i-1}\oplus a_i \geqslant k_1)$$

$$f_{i-1,0} \longleftarrow \sum_{j\in[1,i-1)}f_{j,1}(a_i\oplus a_j\geqslant k_1)$$

注意到第一个式子中的前一个条件是循环限定条件，后一个条件是独立于 $j$ 的；第二个式子中的条件即在另一数组中求和，所以试直接将整个数组用 01-Trie 维护，直接在 01-Trie 上进行转移。对于第一个方程不成立时直接将根的儿子清空；对于第二个方程写一个特制的查询函数查到了结果后插入在 01-Trie 的 $a_{i-1}$ 位置上即可。

### [AC](https://www.luogu.com.cn/record/148814472) 代码
```cpp
#include <iostream>
#include <cstdio>
#include <cctype>
#include <algorithm>
#define ls tr[now].ch[0]
#define rs tr[now].ch[1]
#define fa tr[now].fat
#define gb(x,p) (((x)>>(p))&1)
#define p 1000000007
using namespace std;
template<class T>
inline void read(T &x)
{
	char c=getchar();x=0;
	while(!isdigit(c)) c=getchar();
	while(isdigit(c)) x=x*10+c-48,c=getchar();
}
struct node
{
	long long sum;
	int ch[2];bool lzy;
}tr[80000005];
int n,top,rut0,rut1;
long long k0,k1,a[200005],tmp0,tmp1;
bool at0,at1;
int mkn(long long val){return tr[++top]=(node){val,0,0},top;}
void upd(int now){tr[now].sum=(tr[ls].sum+tr[rs].sum)%p;}
void ins(int now,long long k,long long val,int d)
{
	if(d<0) return (void)(tr[now].sum=val);
	if(!tr[now].ch[gb(k,d)]) tr[now].ch[gb(k,d)]=mkn(0);
	ins(tr[now].ch[gb(k,d)],k,val,d-1);upd(now);
}
long long qry(int now,long long val,long long k,int d)
{
	if(!now) return 0;if(d<0) return tr[now].sum;
	if(gb(k,d)) return qry(tr[now].ch[gb(val,d)^1/*val^this_bit=1 => this_bit=val^1*/],val,k,d-1);
	else return (qry(tr[now].ch[gb(val,d)],val,k,d-1)+tr[tr[now].ch[!gb(val,d)]].sum)%p;
}
int main()
{
	read(n);read(k0);read(k1);rut0=mkn(0);rut1=mkn(0);
	for(int i=1;i<=n;i++) read(a[i]);sort(a+1,a+n+1);
	ins(rut0,a[1],1,62);ins(rut1,a[1],1,62);at0=(a[1]^a[2])>=k0;at1=(a[1]^a[2])>=k1;
	for(int i=3;i<=n;i++)
	{
		tmp0=qry(rut1,a[i],k0,62)+at1;tmp1=qry(rut0,a[i],k1,62)+at0;
		if((a[i-1]^a[i])<k0) tr[rut0].ch[0]=tr[rut0].ch[1]=0,at0=false;
		if((a[i-1]^a[i])<k1) tr[rut1].ch[0]=tr[rut1].ch[1]=0,at1=false;
		ins(rut0,a[i-1],tmp0,62);ins(rut1,a[i-1],tmp1,62);
//		printf("%d %d\n",tr[rut0].sum,tr[rut1].sum);
	}
	printf("%d",(tr[rut0].sum+tr[rut1].sum)%p);
	return 0;
}
```

这道题 01-Trie 要求的空间真是离谱，开了 $400$ 倍大。（雾）

~~第二次写题解，审核大大辛苦了。~~
